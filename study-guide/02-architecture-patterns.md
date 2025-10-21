# Architecture Patterns

## Overview

This section covers the architectural patterns and strategies for composing micro frontends, as detailed in Florian Rappl's "The Art of Microfrontends."

## Composition Patterns

### 1. Client-Side Composition

**Description**: Micro frontends are loaded and composed in the browser at runtime.

```
Browser
  ↓ Load Shell
  ↓ Shell determines needed MFEs
  ↓ Load MFE bundles dynamically
  ↓ Mount MFEs to DOM
```

**Techniques**:
- JavaScript dynamic imports
- Web Components
- iframes
- Module Federation

**Pros**:
- True independence
- Flexible routing
- Rich interactivity
- Independent deployments

**Cons**:
- Initial load performance
- SEO challenges
- Complex state management
- Bundle duplication risk

### 2. Server-Side Composition

**Description**: Server assembles HTML from multiple micro frontend services.

```
Browser Request
  ↓
Server (e.g., Node.js)
  ↓ Fetch /header HTML
  ↓ Fetch /content HTML  
  ↓ Fetch /footer HTML
  ↓ Compose into single response
  ↓
Browser receives complete HTML
```

**Techniques**:
- Server-Side Includes (SSI)
- Edge-Side Includes (ESI)
- Tailor.js
- Podium

**Pros**:
- Fast first paint
- SEO friendly
- Works without JS
- Cacheable fragments

**Cons**:
- Backend complexity
- Limited client interactivity
- Server coupling
- Slower time-to-interactive

### 3. Build-Time Composition

**Description**: Micro frontends are composed during the build process.

```javascript
// Package dependencies
{
  "dependencies": {
    "@team-a/header": "^1.2.0",
    "@team-b/products": "^2.1.0"
  }
}

// Import and use
import Header from '@team-a/header';
import Products from '@team-b/products';
```

**Pros**:
- Simple to implement
- Optimized bundles
- Type safety
- No runtime overhead

**Cons**:
- Not truly independent
- Coordinated releases
- Version conflicts
- Lock-step deployments

### 4. Edge-Side Composition

**Description**: CDN/Edge workers compose responses from multiple origins.

```
Browser Request → CDN
  ↓
CDN Worker logic:
  - Fetch from Origin A (header)
  - Fetch from Origin B (content)
  - Compose response
  ↓
Return to browser
```

**Pros**:
- Global performance
- Scalability
- Offload composition logic

**Cons**:
- CDN lock-in
- Limited logic capability
- Complex debugging
- Cost considerations

### 5. Islands Architecture (Modern Pattern)

**Description**: A modern approach where interactive components ("islands") are hydrated individually within a static HTML page. Popular with frameworks like Astro, Fresh, and Qwik.

```
Static HTML Document (Server-rendered)
┌─────────────────────────────────────┐
│  Static Header                      │
├─────────────────────────────────────┤
│  🏝️ Island 1: Interactive Widget   │
│  (React - hydrated on client)      │
├─────────────────────────────────────┤
│  Static Content                     │
├─────────────────────────────────────┤
│  🏝️ Island 2: Product Filter       │
│  (Vue - hydrated on interaction)   │
├─────────────────────────────────────┤
│  Static Footer                      │
└─────────────────────────────────────┘
```

**Core Concept**: 
- Server renders entire page as static HTML
- Only interactive components ("islands") ship JavaScript
- Islands hydrate independently and lazily
- Reduces JavaScript payload dramatically

**Implementation Example**:

```jsx
// Astro page (islands-demo.astro)
---
import Header from '../components/Header.astro'; // Static
import ProductFilter from '../components/ProductFilter.vue'; // Island
import ProductGrid from '../components/ProductGrid.react'; // Island
import Footer from '../components/Footer.astro'; // Static
---

<html>
  <body>
    <!-- Static, no JS -->
    <Header />
    
    <!-- Island: Vue component, hydrates on load -->
    <ProductFilter client:load />
    
    <!-- Island: React component, hydrates on visibility -->
    <ProductGrid client:visible />
    
    <!-- Static, no JS -->
    <Footer />
  </body>
</html>
```

**Hydration Strategies**:

```jsx
// Load immediately
<Component client:load />

// Load when visible (Intersection Observer)
<Component client:visible />

// Load when browser idle
<Component client:idle />

// Load on media query
<Component client:media="(max-width: 768px)" />

// Never hydrate (static only)
<Component />
```

**Micro Frontend Application**:

```javascript
// Shell as Islands Architecture
// index.astro
---
import StaticNav from './StaticNav.astro';
import ProductsMFE from './mfe/ProductsMFE.react'; // React island
import CheckoutMFE from './mfe/CheckoutMFE.vue';   // Vue island
import AccountMFE from './mfe/AccountMFE.svelte';  // Svelte island
---

<html>
  <body>
    <StaticNav />
    
    <!-- Each MFE is an independent island -->
    <main>
      {Astro.url.pathname.startsWith('/products') && 
        <ProductsMFE client:load />
      }
      
      {Astro.url.pathname.startsWith('/checkout') && 
        <CheckoutMFE client:visible />
      }
      
      {Astro.url.pathname.startsWith('/account') && 
        <AccountMFE client:idle />
      }
    </main>
    
    <footer>Static footer content</footer>
  </body>
</html>
```

**Communication Between Islands**:

```javascript
// Using Nano Stores (framework-agnostic state)
// stores/cart.js
import { atom } from 'nanostores';

export const cartStore = atom({ items: [], total: 0 });

// React Island
import { useStore } from '@nanostores/react';
import { cartStore } from '../stores/cart';

function ProductCard() {
  const cart = useStore(cartStore);
  
  const addToCart = (item) => {
    cartStore.set({
      items: [...cart.items, item],
      total: cart.total + item.price
    });
  };
  
  return <button onClick={() => addToCart(product)}>Add to Cart</button>;
}

// Vue Island
import { useStore } from '@nanostores/vue';
import { cartStore } from '../stores/cart';

export default {
  setup() {
    const cart = useStore(cartStore);
    return { cart };
  }
};
```

**Pros**:
- **Minimal JavaScript**: Only ship JS for interactive parts
- **Fast Initial Load**: Server-rendered HTML loads instantly
- **Better Performance**: Smaller bundles, faster TTI (Time to Interactive)
- **SEO Friendly**: Full HTML content available immediately
- **Progressive Enhancement**: Works without JavaScript
- **Framework Flexibility**: Mix React, Vue, Svelte islands on same page
- **Reduced Complexity**: No need for complex hydration strategies
- **Lower Costs**: Less compute, less bandwidth

**Cons**:
- **Limited Interactivity**: Not suitable for highly interactive apps (SPAs)
- **State Management**: Complex shared state between islands
- **Learning Curve**: New mental model, different from SPA
- **Routing Limitations**: Traditional routing, not SPA routing
- **Tooling Maturity**: Newer approach, less mature ecosystem
- **Not for Everything**: Dashboard/admin panels still better as SPAs
- **Build Complexity**: Multiple framework compilers needed

**When to Use Islands Architecture**:

✅ **Good For**:
- Content-heavy sites (blogs, documentation, marketing)
- E-commerce product pages
- News and media sites
- Mostly static with sprinkles of interactivity
- Performance-critical applications
- SEO-dependent sites

❌ **Not Good For**:
- Highly interactive dashboards
- Real-time collaboration tools
- Single-page applications (Gmail, Figma)
- Apps with complex state management
- Frequent user interactions across entire page

**Comparison with Traditional Micro Frontends**:

| Aspect | Islands Architecture | Traditional MFE |
|--------|---------------------|-----------------|
| JavaScript Payload | Minimal (only islands) | All MFEs loaded |
| Initial Load | Very Fast | Slower |
| Interactivity | Limited to islands | Entire app interactive |
| SEO | Excellent | Challenging |
| State Management | Per-island | Shared across MFEs |
| Best For | Content sites | Web applications |
| Complexity | Lower | Higher |

**Popular Frameworks**:
1. **Astro** - Most popular, multi-framework support
2. **Fresh** - Deno-based, uses Preact
3. **Qwik** - Resumability instead of hydration
4. **Eleventy + is-land** - Flexible, build-tool agnostic
5. **Marko** - eBay's framework with islands support

**Real-World Example - Hybrid Approach**:

```javascript
// Use Islands for marketing/content pages
// marketing-site/index.astro
<Layout>
  <Hero />  <!-- Static -->
  <ProductShowcase client:visible />  <!-- Island -->
  <Testimonials />  <!-- Static -->
  <CTAButton client:idle />  <!-- Island -->
</Layout>

// Use Traditional MFE for application pages
// app/shell.vue
<template>
  <div id="app">
    <nav>...</nav>
    <!-- Full React MFE for dashboard -->
    <MicroFrontendContainer mfeName="dashboard" />
  </div>
</template>
```

**Best Practices**:
1. Use islands for specific interactive components only
2. Keep islands small and focused
3. Minimize shared state between islands
4. Use framework-agnostic state management (Nano Stores, Zustand)
5. Measure performance impact of each island
6. Consider hydration timing carefully
7. Document which parts are static vs interactive

**2024 Trend**: Many organizations adopting hybrid approach - Islands Architecture for marketing/content, Traditional MFEs for applications.

## Integration Approaches

### A. iframes

**The Classic Approach**

```html
<iframe src="https://team-a.com/header" />
<iframe src="https://team-b.com/products" />
<iframe src="https://team-c.com/footer" />
```

**Pros**:
- Complete isolation (styles, scripts, globals)
- Simple to implement
- Framework agnostic
- Built-in sandboxing

**Cons**:
- Performance overhead
- Difficult to size dynamically
- Poor accessibility
- Complex communication (postMessage)
- SEO limitations
- Not responsive-friendly

**When to Use**: Maximum isolation needed, legacy integration

### B. JavaScript Orchestration

**Modern Dynamic Loading**

```javascript
// Shell loads micro frontends as JS modules
const loadMicroFrontend = async (name, url) => {
  const module = await import(url);
  const app = module.default;
  app.mount(`#${name}-container`);
};

// Usage
await loadMicroFrontend('header', 'https://cdn.com/header.js');
await loadMicroFrontend('products', 'https://cdn.com/products.js');
```

**Pros**:
- Flexible and powerful
- Shared DOM access
- Good performance
- Framework interop possible

**Cons**:
- Potential conflicts (globals, styles)
- Complex error handling
- Manual lifecycle management
- Requires discipline

### C. Web Components

**Standards-Based Integration**

```html
<!-- Define custom elements from different teams -->
<team-a-header></team-a-header>
<team-b-products category="electronics"></team-b-products>
<team-c-footer></team-c-footer>
```

```javascript
// Team A defines their component
class HeaderElement extends HTMLElement {
  connectedCallback() {
    this.innerHTML = '<header>My Header</header>';
  }
}
customElements.define('team-a-header', HeaderElement);
```

**Pros**:
- Web standard
- Framework agnostic
- Encapsulation (Shadow DOM)
- Simple API

**Cons**:
- Browser support considerations
- Learning curve
- SEO challenges
- Limited framework integration

**When to Use**: Need maximum compatibility, simple components

### D. Module Federation (Webpack 5+)

**Shared Dependency Management**

```javascript
// Shell webpack config
module.exports = {
  plugins: [
    new ModuleFederationPlugin({
      name: 'shell',
      remotes: {
        header: 'header@https://cdn.com/header.js',
        products: 'products@https://cdn.com/products.js'
      },
      shared: {
        vue: { singleton: true },
        react: { singleton: true }
      }
    })
  ]
};

// Use remote module
import Header from 'header/Header';
import Products from 'products/ProductList';
```

**Pros**:
- Intelligent dependency sharing
- Dynamic loading
- Version management
- Production-ready

**Cons**:
- Webpack-specific
- Complex configuration
- Build-tool coupling
- Learning curve

**When to Use**: Modern builds, need shared dependencies

## Routing Strategies

### 1. Shell-Based Routing

**Shell owns all routes**

```javascript
// Vue Router in shell
const routes = [
  { path: '/', component: () => loadMFE('home') },
  { path: '/products', component: () => loadMFE('products') },
  { path: '/checkout', component: () => loadMFE('checkout') }
];
```

**Pros**: Centralized control, simple
**Cons**: Shell must know all routes

### 2. Delegated Routing

**Each MFE registers its routes**

```javascript
// Products MFE registers routes with shell
window.shellAPI.registerRoutes([
  { path: '/products', handler: mountProducts },
  { path: '/products/:id', handler: mountProductDetail }
]);
```

**Pros**: Decentralized, MFE autonomy
**Cons**: Route conflicts possible, complex coordination

### 3. Hybrid Routing

**Shell handles top-level, MFEs handle sub-routes**

```javascript
// Shell route
{ path: '/products/*', component: ProductsContainer }

// Products MFE has internal router
const productsRoutes = [
  { path: '/', component: ProductList },
  { path: '/:id', component: ProductDetail },
  { path: '/:id/reviews', component: Reviews }
];
```

**Pros**: Balance of control and autonomy
**Cons**: Need coordination on route structure

## Application Orchestration Patterns

### Registry Pattern

**Central registry of available micro frontends**

```javascript
class MicroFrontendRegistry {
  registry = new Map();
  
  register(name, config) {
    this.registry.set(name, {
      url: config.url,
      routes: config.routes,
      mount: config.mount,
      unmount: config.unmount
    });
  }
  
  get(name) {
    return this.registry.get(name);
  }
  
  getAllForRoute(path) {
    return Array.from(this.registry.values())
      .filter(mfe => mfe.routes.includes(path));
  }
}
```

### Discovery Pattern

**Micro frontends announce themselves**

```javascript
// Feed service returns available MFEs
fetch('/api/micro-frontends')
  .then(res => res.json())
  .then(mfes => {
    mfes.forEach(mfe => {
      loadMicroFrontend(mfe.name, mfe.url);
    });
  });

// Feed response
[
  { name: 'header', url: 'https://cdn.com/header.js', version: '1.2.0' },
  { name: 'products', url: 'https://cdn.com/products.js', version: '2.1.0' }
]
```

### Sidecar Pattern

**Shell provides utilities to MFEs**

```javascript
// Shell exposes API
window.shellAPI = {
  navigate: (path) => router.push(path),
  getUser: () => authService.getCurrentUser(),
  emit: (event, data) => eventBus.emit(event, data),
  subscribe: (event, handler) => eventBus.on(event, handler)
};

// MFE uses shell API
const user = window.shellAPI.getUser();
window.shellAPI.navigate('/profile');
```

## Deployment Architectures

### Independent Deployment

```
Team A deploys Header → CDN A
Team B deploys Products → CDN B
Team C deploys Checkout → CDN C
Shell references all URLs
```

**Pros**: True autonomy, fast iterations
**Cons**: Version coordination, integration testing

### Coordinated Deployment

```
All teams build → Integration testing → Deploy together
```

**Pros**: Tested together, safe
**Cons**: Coordination overhead, slower

### Staged Rollout

```
Deploy to subset of users → Monitor → Gradually increase
```

**Pros**: Risk mitigation, A/B testing
**Cons**: Complex infrastructure

## Versioning Strategies

### 1. Latest Always

```javascript
// Always load latest version
remotes: {
  products: 'products@https://cdn.com/products/latest.js'
}
```

**Pros**: Always up-to-date
**Cons**: Breaking changes risk

### 2. Semantic Versioning

```javascript
// Pin to major version
remotes: {
  products: 'products@https://cdn.com/products/v2/latest.js'
}
```

**Pros**: Breaking change protection
**Cons**: Manual upgrades needed

### 3. Hash-Based

```javascript
// Content-based hash
remotes: {
  products: 'products@https://cdn.com/products.a4b3c2d1.js'
}
```

**Pros**: Immutable, cacheable
**Cons**: Shell must update

## Decision Matrix

| Pattern | Independence | Performance | Complexity | SEO |
|---------|-------------|-------------|------------|-----|
| Client-Side | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐ |
| Server-Side | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| Build-Time | ⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐⭐⭐ |
| Edge-Side | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ |
| iframes | ⭐⭐⭐⭐⭐ | ⭐⭐ | ⭐⭐ | ⭐⭐ |
| Web Components | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ |
| Module Federation | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ |

---

**Next**: [03-vue-shell-implementation.md](./03-vue-shell-implementation.md) - Learn how to implement Vue as the shell application.

