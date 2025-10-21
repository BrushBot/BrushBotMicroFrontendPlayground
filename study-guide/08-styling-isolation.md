# Styling and Isolation

## Overview

One of the biggest challenges in micro frontends is preventing CSS from one application from affecting another. This section covers strategies for style isolation, theming, and maintaining visual consistency.

## The CSS Problem

### Why CSS is Challenging in Micro Frontends

```html
<!-- Products MFE -->
<style>
  .button { background: red; }
</style>

<!-- Checkout MFE -->
<style>
  .button { background: blue; }
</style>

<!-- Result: Last loaded wins, unpredictable styling -->
<button class="button">Submit</button>
```

**Issues**:
- Global namespace pollution
- Selector conflicts
- Specificity wars
- Cascade unpredictability
- Third-party CSS conflicts

## Isolation Strategies

### 1. CSS Modules

**Scoped Class Names at Build Time**

```javascript
// webpack.config.js
module: {
  rules: [
    {
      test: /\.module\.css$/,
      use: [
        'style-loader',
        {
          loader: 'css-loader',
          options: {
            modules: {
              localIdentName: '[name]__[local]--[hash:base64:5]'
            }
          }
        }
      ]
    }
  ]
}
```

```css
/* ProductCard.module.css */
.card {
  border: 1px solid #ccc;
  padding: 16px;
}

.title {
  font-size: 18px;
  font-weight: bold;
}
```

```jsx
// ProductCard.jsx
import styles from './ProductCard.module.css';

function ProductCard() {
  return (
    <div className={styles.card}>
      <h2 className={styles.title}>Product Name</h2>
    </div>
  );
}

// Rendered HTML:
// <div class="ProductCard__card--2x3hJ">
//   <h2 class="ProductCard__title--kL8m2">Product Name</h2>
// </div>
```

**Pros**:
- Build-time solution
- No runtime overhead
- Works with any framework
- Type-safe with TypeScript

**Cons**:
- Requires build setup
- Global styles still need care
- Can't share classes easily

**Best For**: Component-level styling

### 2. CSS-in-JS

**Runtime Style Generation**

```jsx
// Using styled-components (React)
import styled from 'styled-components';

const Card = styled.div`
  border: 1px solid #ccc;
  padding: 16px;
`;

const Title = styled.h2`
  font-size: 18px;
  font-weight: bold;
`;

function ProductCard() {
  return (
    <Card>
      <Title>Product Name</Title>
    </Card>
  );
}

// Rendered HTML:
// <div class="sc-bdVaJa kqLWxM">
//   <h2 class="sc-bwzfXH dDOLmx">Product Name</h2>
// </div>
```

```javascript
// Using Emotion (React)
import { css } from '@emotion/react';

const cardStyle = css`
  border: 1px solid #ccc;
  padding: 16px;
`;

function ProductCard() {
  return (
    <div css={cardStyle}>
      <h2>Product Name</h2>
    </div>
  );
}
```

**Pros**:
- Complete isolation
- Dynamic styling
- Automatic critical CSS
- Theme support built-in

**Cons**:
- Runtime overhead
- Bundle size increase
- Framework-specific
- Learning curve

**Best For**: React applications, dynamic theming

### 3. BEM Naming Convention

**Structured Class Names**

```css
/* Products MFE uses 'products-' prefix */
.products-card { }
.products-card__title { }
.products-card__image { }
.products-card--featured { }

/* Checkout MFE uses 'checkout-' prefix */
.checkout-form { }
.checkout-form__field { }
.checkout-form__submit { }
```

```html
<div class="products-card products-card--featured">
  <h2 class="products-card__title">Product Name</h2>
  <img class="products-card__image" src="..." />
</div>
```

**Pros**:
- Simple, no tooling required
- Clear ownership
- Readable class names

**Cons**:
- Manual discipline required
- Verbose class names
- No enforcement

**Best For**: Teams with strong conventions

### 4. Shadow DOM

**Browser-Native Encapsulation**

```javascript
class ProductCard extends HTMLElement {
  constructor() {
    super();
    
    // Create shadow root
    const shadow = this.attachShadow({ mode: 'open' });
    
    // Styles are scoped to shadow DOM
    shadow.innerHTML = `
      <style>
        /* These styles ONLY apply inside shadow DOM */
        .card {
          border: 1px solid #ccc;
          padding: 16px;
        }
        .title {
          font-size: 18px;
          font-weight: bold;
        }
      </style>
      <div class="card">
        <h2 class="title">Product Name</h2>
      </div>
    `;
  }
}

customElements.define('product-card', ProductCard);
```

```html
<!-- Usage -->
<product-card></product-card>

<!-- Rendered (simplified view) -->
<product-card>
  #shadow-root
    <style>...</style>
    <div class="card">...</div>
</product-card>
```

**Pros**:
- True encapsulation
- Web standard
- No build step
- Works across frameworks

**Cons**:
- Limited global style inheritance
- Accessibility challenges
- Harder debugging
- Form elements complexity

**Best For**: Web Components, maximum isolation

### 5. CSS Namespacing

**Automatic Prefixing**

```javascript
// PostCSS plugin configuration
// postcss.config.js
module.exports = {
  plugins: [
    require('postcss-prefixwrap')('.products-mfe')
  ]
};
```

```css
/* Input CSS */
.button {
  background: blue;
}

/* Output CSS */
.products-mfe .button {
  background: blue;
}
```

```html
<!-- MFE container has namespace class -->
<div id="products-container" class="products-mfe">
  <button class="button">Click Me</button>
</div>
```

**Pros**:
- Automatic scoping
- Works with existing CSS
- Low overhead

**Cons**:
- Still in global scope
- Higher specificity
- Requires container element

**Best For**: Legacy code migration, quick wins

### 6. Vue Scoped Styles

**Framework Built-in Solution**

```vue
<template>
  <div class="card">
    <h2 class="title">Product Name</h2>
  </div>
</template>

<style scoped>
/* Styles only apply to this component */
.card {
  border: 1px solid #ccc;
  padding: 16px;
}

.title {
  font-size: 18px;
}
</style>

<!-- Rendered HTML -->
<!-- <div class="card" data-v-2x3hJ>
  <h2 class="title" data-v-2x3hJ>Product Name</h2>
</div> -->

<!-- Generated CSS -->
<!-- .card[data-v-2x3hJ] { border: 1px solid #ccc; } -->
```

**Pros**:
- Built into Vue
- Simple to use
- Good isolation

**Cons**:
- Vue-specific
- Requires build step
- Can be bypassed with ::v-deep

**Best For**: Vue applications

### 7. Angular View Encapsulation

```typescript
@Component({
  selector: 'app-product-card',
  template: `
    <div class="card">
      <h2 class="title">Product Name</h2>
    </div>
  `,
  styles: [`
    .card {
      border: 1px solid #ccc;
      padding: 16px;
    }
    .title {
      font-size: 18px;
    }
  `],
  // Encapsulation mode
  encapsulation: ViewEncapsulation.Emulated // Default
  // ViewEncapsulation.None - No encapsulation
  // ViewEncapsulation.ShadowDom - Native shadow DOM
})
export class ProductCardComponent {}
```

**Pros**:
- Built into Angular
- Multiple modes
- Default isolation

**Cons**:
- Angular-specific

**Best For**: Angular applications

## Global Styles and Theming

### Problem: Shared Design System

Teams want consistency but need isolation:
- Common colors
- Typography
- Spacing
- Component styles

### Solution 1: CSS Custom Properties (Variables)

```css
/* Shell defines global theme */
:root {
  --color-primary: #007bff;
  --color-secondary: #6c757d;
  --color-success: #28a745;
  --color-danger: #dc3545;
  
  --font-family: 'Inter', sans-serif;
  --font-size-base: 16px;
  --font-size-lg: 18px;
  
  --spacing-xs: 4px;
  --spacing-sm: 8px;
  --spacing-md: 16px;
  --spacing-lg: 24px;
  
  --border-radius: 4px;
  --box-shadow: 0 2px 4px rgba(0,0,0,0.1);
}

/* Dark mode theme */
[data-theme="dark"] {
  --color-primary: #0d6efd;
  --color-background: #1a1a1a;
  --color-text: #ffffff;
}
```

```css
/* MFEs use CSS variables */
.button {
  background: var(--color-primary);
  color: white;
  padding: var(--spacing-sm) var(--spacing-md);
  border-radius: var(--border-radius);
  font-family: var(--font-family);
}
```

**Pros**:
- Native CSS
- Dynamic (can change at runtime)
- Cascades naturally
- Works with all frameworks

**Cons**:
- Limited browser support (old IE)
- No complex logic
- Only simple values

### Solution 2: Shared Design Tokens

```javascript
// design-tokens/tokens.json
{
  "color": {
    "primary": "#007bff",
    "secondary": "#6c757d"
  },
  "spacing": {
    "sm": "8px",
    "md": "16px",
    "lg": "24px"
  },
  "typography": {
    "fontFamily": "'Inter', sans-serif",
    "fontSize": {
      "base": "16px",
      "lg": "18px"
    }
  }
}
```

```javascript
// Generate CSS from tokens
// build-tokens.js
const tokens = require('./tokens.json');
const fs = require('fs');

let css = ':root {\n';
Object.entries(tokens.color).forEach(([key, value]) => {
  css += `  --color-${key}: ${value};\n`;
});
Object.entries(tokens.spacing).forEach(([key, value]) => {
  css += `  --spacing-${key}: ${value};\n`;
});
css += '}';

fs.writeFileSync('dist/tokens.css', css);
```

```javascript
// Or use in JS
import tokens from './tokens.json';

const Button = styled.button`
  background: ${tokens.color.primary};
  padding: ${tokens.spacing.sm} ${tokens.spacing.md};
`;
```

### Solution 3: Shared Component Library

```javascript
// @company/ui-library
export { Button } from './Button';
export { Input } from './Input';
export { Modal } from './Modal';

// Each MFE imports shared components
// React MFE
import { Button } from '@company/ui-library';

function ProductCard() {
  return <Button>Add to Cart</Button>;
}

// Vue MFE
import { Button } from '@company/ui-library/vue';

export default {
  components: { Button },
  template: '<Button>Add to Cart</Button>'
};
```

**Challenges**:
- Version synchronization
- Bundle duplication
- Breaking changes

**Solution**: Module Federation for sharing

```javascript
// Shell shares UI library
new ModuleFederationPlugin({
  name: 'shell',
  exposes: {
    './Button': './src/components/Button.vue',
    './Input': './src/components/Input.vue'
  },
  shared: {
    vue: { singleton: true }
  }
});

// MFEs consume shared components
import Button from 'shell/Button';
```

## Loading Styles

### Strategy 1: Bundle with JS

```javascript
// Import CSS in JS
import './styles.css';

// Webpack injects styles as <style> tags
```

**Pros**: Simple, works out of box
**Cons**: Blocks JS parsing, no caching

### Strategy 2: Separate CSS File

```html
<!-- Shell loads MFE CSS -->
<link rel="stylesheet" href="http://localhost:3001/products.css">
<script src="http://localhost:3001/products.js"></script>
```

**Pros**: Parallel loading, cacheable
**Cons**: Extra request, coordination needed

### Strategy 3: Critical CSS

```javascript
// Inline critical CSS
const criticalCSS = `
  .loading { display: flex; justify-content: center; }
`;

const style = document.createElement('style');
style.textContent = criticalCSS;
document.head.appendChild(style);

// Load full CSS async
const link = document.createElement('link');
link.rel = 'stylesheet';
link.href = 'http://localhost:3001/products.css';
document.head.appendChild(link);
```

## Handling Third-Party CSS

### Problem: Libraries with Global Styles

```javascript
// MFE imports Bootstrap
import 'bootstrap/dist/css/bootstrap.css';

// Now all MFEs affected by Bootstrap styles
```

### Solutions

#### 1. Scope Third-Party CSS

```css
/* Wrap Bootstrap in namespace */
.products-mfe {
  @import 'bootstrap/dist/css/bootstrap.css';
}
```

#### 2. Use CSS Modules Version

```javascript
// Some libraries offer CSS modules
import styles from 'library/dist/styles.module.css';
```

#### 3. Shadow DOM Isolation

```javascript
// Load third-party CSS only in shadow DOM
const shadow = element.attachShadow({ mode: 'open' });
const style = document.createElement('style');
style.textContent = '@import "bootstrap.css"';
shadow.appendChild(style);
```

## Performance Considerations

### Avoiding CSS Duplication

```javascript
// BAD: Each MFE bundles full CSS framework
// Products MFE: 200KB CSS (includes Bootstrap)
// Checkout MFE: 200KB CSS (includes Bootstrap)
// Total: 400KB duplicate CSS

// GOOD: Shell loads shared CSS once
<link rel="stylesheet" href="/shared/bootstrap.css">
// Products MFE: 20KB (only unique styles)
// Checkout MFE: 15KB (only unique styles)
// Total: 35KB + 200KB shared = 235KB
```

### CSS Code Splitting

```javascript
// Lazy load CSS for routes
const ProductsPage = lazy(() => {
  import('./products.css'); // CSS loads with component
  return import('./ProductsPage');
});
```

## Testing Styles

### Visual Regression Testing

```javascript
// Using Percy, Chromatic, or similar
it('renders product card correctly', async () => {
  render(<ProductCard />);
  await percySnapshot('ProductCard');
});
```

### Style Isolation Tests

```javascript
// Test that MFE styles don't leak
it('does not affect global styles', () => {
  const before = getComputedStyle(document.body).color;
  
  render(<ProductsMFE />);
  
  const after = getComputedStyle(document.body).color;
  expect(after).toBe(before);
});
```

## Best Practices

1. **Choose One Strategy**: Consistency across all MFEs
2. **Namespace Everything**: Prefixes prevent conflicts
3. **Use CSS Variables for Theming**: Easy runtime changes
4. **Share Design Tokens**: Single source of truth
5. **Avoid Global Selectors**: Never style `body`, `*`, etc.
6. **Document Shared Styles**: Clear what's global vs local
7. **Test Visual Consistency**: Automated screenshot testing
8. **Monitor CSS Size**: Watch for duplication
9. **Use Content Security Policy**: Prevent inline style attacks
10. **Consider Performance**: Lazy load non-critical CSS

## Comparison Matrix

| Strategy | Isolation | Performance | DX | Framework Support |
|----------|-----------|-------------|----|--------------------|
| CSS Modules | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| CSS-in-JS | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ |
| BEM | ⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐⭐⭐ |
| Shadow DOM | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐ |
| Namespacing | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ |

---

**Next**: [09-state-management.md](./09-state-management.md) - Learn how to manage shared state across micro frontends.

