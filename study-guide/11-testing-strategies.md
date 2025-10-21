# Testing Strategies

## Overview

Testing micro frontends requires a multi-layered approach: unit tests for individual components, integration tests for MFE interactions, and end-to-end tests for the complete application. This section covers testing strategies at all levels.

## Testing Pyramid for Micro Frontends

```
        /\
       /E2E\         Few (Slow, Expensive)
      /------\
     /  Integ \      Some (Medium Speed)
    /----------\
   /    Unit    \    Many (Fast, Cheap)
  /--------------\
```

## Unit Testing

### Testing Individual Components

**React MFE Component Test**

```javascript
// ProductCard.test.jsx
import { render, screen, fireEvent } from '@testing-library/react';
import ProductCard from './ProductCard';

describe('ProductCard', () => {
  const mockProduct = {
    id: 1,
    name: 'Test Product',
    price: 29.99,
    image: 'test.jpg'
  };

  it('renders product information', () => {
    render(<ProductCard product={mockProduct} />);
    
    expect(screen.getByText('Test Product')).toBeInTheDocument();
    expect(screen.getByText('$29.99')).toBeInTheDocument();
  });

  it('calls onAddToCart when button clicked', () => {
    const handleAddToCart = jest.fn();
    render(
      <ProductCard 
        product={mockProduct} 
        onAddToCart={handleAddToCart} 
      />
    );
    
    fireEvent.click(screen.getByText('Add to Cart'));
    
    expect(handleAddToCart).toHaveBeenCalledWith(mockProduct);
  });
});
```

**Vue MFE Component Test**

```javascript
// ProductCard.spec.js
import { mount } from '@vue/test-utils';
import ProductCard from './ProductCard.vue';

describe('ProductCard', () => {
  const mockProduct = {
    id: 1,
    name: 'Test Product',
    price: 29.99
  };

  it('renders product information', () => {
    const wrapper = mount(ProductCard, {
      props: { product: mockProduct }
    });
    
    expect(wrapper.text()).toContain('Test Product');
    expect(wrapper.text()).toContain('$29.99');
  });

  it('emits add-to-cart event when button clicked', async () => {
    const wrapper = mount(ProductCard, {
      props: { product: mockProduct }
    });
    
    await wrapper.find('button').trigger('click');
    
    expect(wrapper.emitted('add-to-cart')).toBeTruthy();
    expect(wrapper.emitted('add-to-cart')[0]).toEqual([mockProduct]);
  });
});
```

**Angular MFE Component Test**

```typescript
// product-card.component.spec.ts
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { ProductCardComponent } from './product-card.component';

describe('ProductCardComponent', () => {
  let component: ProductCardComponent;
  let fixture: ComponentFixture<ProductCardComponent>;

  beforeEach(() => {
    TestBed.configureTestingModule({
      declarations: [ProductCardComponent]
    });
    
    fixture = TestBed.createComponent(ProductCardComponent);
    component = fixture.componentInstance;
  });

  it('should render product information', () => {
    component.product = {
      id: 1,
      name: 'Test Product',
      price: 29.99
    };
    
    fixture.detectChanges();
    
    const compiled = fixture.nativeElement;
    expect(compiled.textContent).toContain('Test Product');
    expect(compiled.textContent).toContain('$29.99');
  });

  it('should emit addToCart event', () => {
    spyOn(component.addToCart, 'emit');
    
    component.handleAddToCart();
    
    expect(component.addToCart.emit).toHaveBeenCalledWith(component.product);
  });
});
```

### Testing Mount/Unmount Lifecycle

```javascript
// bootstrap.test.js
import { mount, unmount } from './bootstrap';

describe('Products MFE Lifecycle', () => {
  let container;

  beforeEach(() => {
    container = document.createElement('div');
    container.id = 'test-container';
    document.body.appendChild(container);
  });

  afterEach(() => {
    document.body.removeChild(container);
  });

  it('mounts correctly', async () => {
    await mount('test-container', {
      user: { id: 1, name: 'Test User' }
    });
    
    expect(container.innerHTML).not.toBe('');
    expect(container.querySelector('.products-app')).toBeTruthy();
  });

  it('unmounts correctly', async () => {
    await mount('test-container', { user: null });
    await unmount('test-container');
    
    expect(container.innerHTML).toBe('');
  });

  it('receives props correctly', async () => {
    const user = { id: 1, name: 'John Doe' };
    await mount('test-container', { user });
    
    expect(container.textContent).toContain('John Doe');
  });
});
```

## Integration Testing

### Testing MFE Integration with Shell

**Test Shell Loading MFE**

```javascript
// shell.integration.test.js
import { mount } from '@vue/test-utils';
import { createRouter, createMemoryHistory } from 'vue-router';
import App from './App.vue';
import routes from './router';

describe('Shell Integration', () => {
  let router;

  beforeEach(() => {
    router = createRouter({
      history: createMemoryHistory(),
      routes
    });
  });

  it('loads Products MFE on /products route', async () => {
    const wrapper = mount(App, {
      global: {
        plugins: [router]
      }
    });
    
    await router.push('/products');
    await wrapper.vm.$nextTick();
    
    // Verify MFE container is rendered
    expect(wrapper.find('#mfe-products-container').exists()).toBe(true);
  });

  it('passes props to MFE', async () => {
    const wrapper = mount(App, {
      global: {
        plugins: [router],
        provide: {
          user: { id: 1, name: 'Test User' }
        }
      }
    });
    
    await router.push('/products');
    await wrapper.vm.$nextTick();
    
    // Verify props are passed
    const mfeContainer = wrapper.findComponent({ name: 'MicroFrontendContainer' });
    expect(mfeContainer.props('user')).toEqual({ id: 1, name: 'Test User' });
  });
});
```

### Testing Cross-MFE Communication

**Test Event Bus Communication**

```javascript
// event-bus.test.js
import { eventBus } from './services/event-bus';

describe('Event Bus', () => {
  afterEach(() => {
    eventBus.clear();
  });

  it('emits and receives events', () => {
    const handler = jest.fn();
    
    eventBus.on('test:event', handler);
    eventBus.emit('test:event', { data: 'test' });
    
    expect(handler).toHaveBeenCalledWith({ data: 'test' });
  });

  it('unsubscribes correctly', () => {
    const handler = jest.fn();
    
    const unsubscribe = eventBus.on('test:event', handler);
    unsubscribe();
    eventBus.emit('test:event', {});
    
    expect(handler).not.toHaveBeenCalled();
  });

  it('handles multiple subscribers', () => {
    const handler1 = jest.fn();
    const handler2 = jest.fn();
    
    eventBus.on('test:event', handler1);
    eventBus.on('test:event', handler2);
    eventBus.emit('test:event', {});
    
    expect(handler1).toHaveBeenCalled();
    expect(handler2).toHaveBeenCalled();
  });

  it('isolates different events', () => {
    const handler1 = jest.fn();
    const handler2 = jest.fn();
    
    eventBus.on('event1', handler1);
    eventBus.on('event2', handler2);
    eventBus.emit('event1', {});
    
    expect(handler1).toHaveBeenCalled();
    expect(handler2).not.toHaveBeenCalled();
  });
});
```

**Test Shared State**

```javascript
// cart-store.test.js
import { cartStore } from './services/cart-store';

describe('Cart Store', () => {
  beforeEach(() => {
    cartStore.clear();
  });

  it('adds item to cart', () => {
    const product = { id: 1, name: 'Test', price: 10 };
    
    cartStore.addItem(product);
    
    const state = cartStore.getState();
    expect(state.items).toHaveLength(1);
    expect(state.items[0]).toMatchObject(product);
    expect(state.total).toBe(10);
  });

  it('notifies subscribers on state change', () => {
    const subscriber = jest.fn();
    
    cartStore.subscribe(subscriber);
    cartStore.addItem({ id: 1, price: 10 });
    
    expect(subscriber).toHaveBeenCalled();
    expect(subscriber).toHaveBeenCalledWith(
      expect.objectContaining({
        items: expect.any(Array),
        total: 10
      })
    );
  });

  it('persists to localStorage', () => {
    const product = { id: 1, name: 'Test', price: 10 };
    
    cartStore.addItem(product);
    
    const saved = localStorage.getItem('cart');
    expect(saved).toBeTruthy();
    expect(JSON.parse(saved)).toMatchObject({
      items: [expect.objectContaining(product)],
      total: 10
    });
  });
});
```

### Testing Module Federation

**Mock Remote Modules**

```javascript
// __mocks__/products-app.js
export const mount = jest.fn().mockResolvedValue(undefined);
export const unmount = jest.fn().mockResolvedValue(undefined);

// test file
jest.mock('products/App', () => require('./__mocks__/products-app'));

describe('MFE Loader', () => {
  it('loads remote module', async () => {
    const { mount } = await import('products/App');
    
    await mount('container', { user: null });
    
    expect(mount).toHaveBeenCalledWith('container', { user: null });
  });
});
```

## Contract Testing

**Define and Test MFE Contracts**

```typescript
// mfe-contract.ts
export interface MFEContract {
  mount: (containerId: string, props: MFEProps) => Promise<void>;
  unmount: (containerId: string) => Promise<void>;
}

export interface MFEProps {
  user: User | null;
  token: string | null;
  basePath: string;
  onNavigate: (path: string) => void;
  eventBus: EventBus;
}

// Test that MFE conforms to contract
// products-contract.test.ts
import * as ProductsApp from 'products/App';

describe('Products MFE Contract', () => {
  it('exports mount function', () => {
    expect(typeof ProductsApp.mount).toBe('function');
  });

  it('exports unmount function', () => {
    expect(typeof ProductsApp.unmount).toBe('function');
  });

  it('mount accepts correct props', async () => {
    const container = document.createElement('div');
    container.id = 'test';
    document.body.appendChild(container);

    const props: MFEProps = {
      user: null,
      token: null,
      basePath: '/products',
      onNavigate: jest.fn(),
      eventBus: mockEventBus
    };

    await expect(
      ProductsApp.mount('test', props)
    ).resolves.not.toThrow();
  });
});
```

## End-to-End Testing

### Playwright/Cypress Tests

**Test Complete User Flows**

```javascript
// e2e/user-journey.spec.js (Playwright)
import { test, expect } from '@playwright/test';

test.describe('User Journey', () => {
  test('complete purchase flow', async ({ page }) => {
    // Navigate to home
    await page.goto('http://localhost:3000');
    
    // Navigate to products
    await page.click('text=Products');
    await expect(page).toHaveURL(/.*products/);
    
    // Verify Products MFE loaded
    await expect(page.locator('.products-app')).toBeVisible();
    
    // Add product to cart
    await page.click('button:has-text("Add to Cart")');
    
    // Verify cart updated
    await expect(page.locator('.cart-count')).toHaveText('1');
    
    // Navigate to checkout
    await page.click('text=Checkout');
    await expect(page).toHaveURL(/.*checkout/);
    
    // Verify Checkout MFE loaded
    await expect(page.locator('.checkout-app')).toBeVisible();
    
    // Complete checkout
    await page.fill('input[name="email"]', 'test@example.com');
    await page.click('button:has-text("Place Order")');
    
    // Verify success
    await expect(page.locator('.order-confirmation')).toBeVisible();
  });

  test('navigation between MFEs', async ({ page }) => {
    await page.goto('http://localhost:3000');
    
    // Products → Checkout
    await page.click('text=Products');
    await expect(page.locator('.products-app')).toBeVisible();
    
    await page.click('text=Checkout');
    await expect(page.locator('.checkout-app')).toBeVisible();
    
    // Back button should work
    await page.goBack();
    await expect(page.locator('.products-app')).toBeVisible();
  });
});
```

**Cypress Example**

```javascript
// cypress/e2e/user-journey.cy.js
describe('User Journey', () => {
  beforeEach(() => {
    cy.visit('/');
  });

  it('completes purchase flow', () => {
    // Navigate to products
    cy.contains('Products').click();
    cy.url().should('include', '/products');
    
    // Verify Products MFE
    cy.get('.products-app').should('be.visible');
    
    // Add to cart
    cy.contains('Add to Cart').first().click();
    
    // Verify cart count
    cy.get('.cart-count').should('have.text', '1');
    
    // Checkout
    cy.contains('Checkout').click();
    cy.url().should('include', '/checkout');
    
    // Fill form
    cy.get('input[name="email"]').type('test@example.com');
    cy.contains('Place Order').click();
    
    // Verify success
    cy.get('.order-confirmation').should('be.visible');
  });
});
```

### Visual Regression Testing

**Detect Unintended UI Changes**

```javascript
// visual-regression.spec.js
import { test } from '@playwright/test';
import { percySnapshot } from '@percy/playwright';

test.describe('Visual Regression', () => {
  test('products page', async ({ page }) => {
    await page.goto('http://localhost:3000/products');
    await page.waitForSelector('.products-app');
    
    // Take screenshot and compare
    await percySnapshot(page, 'Products Page');
  });

  test('checkout page', async ({ page }) => {
    await page.goto('http://localhost:3000/checkout');
    await page.waitForSelector('.checkout-app');
    
    await percySnapshot(page, 'Checkout Page');
  });

  test('responsive - mobile', async ({ page }) => {
    await page.setViewportSize({ width: 375, height: 667 });
    await page.goto('http://localhost:3000/products');
    
    await percySnapshot(page, 'Products Page - Mobile');
  });
});
```

## Performance Testing

**Measure Loading Performance**

```javascript
// performance.test.js
import { test, expect } from '@playwright/test';

test.describe('Performance', () => {
  test('MFE loads within budget', async ({ page }) => {
    // Start measuring
    const startTime = Date.now();
    
    await page.goto('http://localhost:3000/products');
    
    // Wait for MFE to fully load
    await page.waitForSelector('.products-app');
    
    const loadTime = Date.now() - startTime;
    
    // Assert load time is acceptable
    expect(loadTime).toBeLessThan(3000); // 3 seconds
  });

  test('bundle size is within budget', async ({ page }) => {
    const metrics = await page.evaluate(() => {
      return performance.getEntriesByType('resource')
        .filter(r => r.name.includes('products'))
        .reduce((total, r) => total + r.transferSize, 0);
    });
    
    // Assert bundle size (in bytes)
    expect(metrics).toBeLessThan(200 * 1024); // 200KB
  });
});
```

## Test Organization

### Recommended Structure

```
products-mfe/
├── src/
│   ├── components/
│   │   ├── ProductCard.jsx
│   │   └── ProductCard.test.jsx
│   ├── services/
│   │   ├── api.js
│   │   └── api.test.js
│   ├── bootstrap.js
│   └── bootstrap.test.js
├── integration/
│   ├── mount-unmount.test.js
│   └── communication.test.js
└── e2e/
    └── user-journey.spec.js

shell/
├── src/
│   ├── services/
│   │   ├── mfe-loader.js
│   │   └── mfe-loader.test.js
│   └── components/
│       ├── MicroFrontendContainer.vue
│       └── MicroFrontendContainer.spec.js
├── integration/
│   ├── shell-mfe-integration.test.js
│   └── navigation.test.js
└── e2e/
    ├── complete-flow.spec.js
    └── visual-regression.spec.js
```

## Testing Best Practices

1. **Test Independence**: Each MFE should have comprehensive unit tests
2. **Mock External Dependencies**: Don't test other MFEs in unit tests
3. **Contract Tests**: Ensure MFEs meet expected interface
4. **Integration Tests**: Test shell-MFE interactions
5. **E2E Tests**: Test critical user journeys
6. **Visual Regression**: Catch unintended UI changes
7. **Performance Tests**: Monitor bundle size and load times
8. **CI/CD Integration**: Run tests automatically on every commit
9. **Test Environments**: Separate test env for each MFE
10. **Coverage Goals**: Aim for 80%+ coverage on critical paths

## CI/CD Test Pipeline

```yaml
# .github/workflows/test.yml
name: Test

on: [push, pull_request]

jobs:
  unit-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - uses: actions/setup-node@v2
      - run: npm install
      - run: npm test
      - run: npm run test:coverage

  integration-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - run: npm install
      - run: npm run test:integration

  e2e-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - run: npm install
      - run: npm run build
      - run: npm run test:e2e

  visual-regression:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - run: npm install
      - run: npm run test:visual
```

## Debugging Tests

### React Testing Library Debug

```javascript
import { render, screen } from '@testing-library/react';

test('debug component', () => {
  const { debug } = render(<ProductCard />);
  
  // Print entire component tree
  debug();
  
  // Print specific element
  debug(screen.getByRole('button'));
});
```

### Test Isolation Issues

```javascript
// Reset global state between tests
afterEach(() => {
  // Clear event bus
  window.__SHELL_EVENT_BUS__?.clear();
  
  // Clear stores
  window.__CART_STORE__?.clear();
  
  // Clear localStorage
  localStorage.clear();
  
  // Unmount any mounted MFEs
  document.body.innerHTML = '';
});
```

---

**Next**: [12-deployment-devops.md](./12-deployment-devops.md) - Learn about deploying micro frontends in production.

