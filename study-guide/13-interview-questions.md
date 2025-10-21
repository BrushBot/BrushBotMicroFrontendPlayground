# Interview Questions and Answers

## Architecture and Fundamentals

### Q1: What are micro frontends and why would you use them?

**Answer:**
Micro frontends extend the microservices concept to frontend development. They decompose a frontend application into smaller, semi-independent applications that can be developed, tested, and deployed independently.

**Use them when:**
- Large teams (multiple teams working on same product)
- Need for technology flexibility
- Independent deployment requirements
- Large codebase becoming hard to maintain
- Legacy migration needs

**Don't use them when:**
- Small team (< 3 people)
- Simple application
- Features are tightly coupled
- Limited DevOps capability

**Key benefits:**
- Team autonomy
- Independent deployments
- Technology flexibility
- Incremental upgrades
- Better scalability

### Q2: What are the main challenges with micro frontends?

**Answer:**
The main challenges are:

1. **Performance**: More JavaScript to download, multiple frameworks
   - *Solution*: Module Federation for sharing dependencies, code splitting

2. **Consistency**: Maintaining UX coherence across teams
   - *Solution*: Shared design system, design tokens

3. **Shared Dependencies**: Managing common libraries
   - *Solution*: Module Federation, versioning strategies

4. **Communication**: How MFEs communicate
   - *Solution*: Event bus, shared state, props from shell

5. **Testing**: Integration testing complexity
   - *Solution*: Contract tests, comprehensive E2E tests

6. **Operational Complexity**: More moving parts
   - *Solution*: Good DevOps practices, monitoring

### Q3: Explain the different composition patterns for micro frontends.

**Answer:**
There are four main composition patterns:

1. **Client-Side Composition** (Runtime)
   - JavaScript loads and mounts MFEs in browser
   - Pros: True independence, flexible
   - Cons: Performance impact, SEO challenges
   - Best for: SPAs with rich interactivity

2. **Server-Side Composition**
   - Server assembles HTML from multiple services
   - Pros: Fast first paint, SEO friendly
   - Cons: Backend complexity, limited interactivity
   - Best for: Content-heavy sites

3. **Build-Time Composition**
   - MFEs composed during build process
   - Pros: Simple, optimized bundles
   - Cons: Not truly independent, coordinated releases
   - Best for: Gradual migration

4. **Edge-Side Composition**
   - CDN/Edge workers assemble response
   - Pros: Performance, scalability
   - Cons: CDN lock-in, limited logic
   - Best for: Global applications

**Recommendation**: Client-side composition with Module Federation for most modern applications.

### Q4: How do you handle routing in a micro frontend architecture?

**Answer:**
Three main strategies:

1. **Shell-Based Routing** (Centralized)
   ```javascript
   // Shell owns all routes
   routes: [
     { path: '/products/*', component: ProductsMFE },
     { path: '/checkout/*', component: CheckoutMFE }
   ]
   ```
   - Pros: Simple, centralized control
   - Cons: Shell must know all routes

2. **Delegated Routing** (Decentralized)
   ```javascript
   // MFEs register their routes with shell
   shellAPI.registerRoutes('products', ['/products', '/products/:id'])
   ```
   - Pros: MFE autonomy
   - Cons: Potential conflicts

3. **Hybrid Routing** (Recommended)
   ```javascript
   // Shell handles top-level
   { path: '/products/*', component: ProductsContainer }
   // MFE handles sub-routes internally
   <BrowserRouter basename="/products">
     <Routes>
       <Route path="/" element={<ProductList />} />
       <Route path="/:id" element={<ProductDetail />} />
     </Routes>
   </BrowserRouter>
   ```

**Key considerations:**
- Deep linking support
- Browser back/forward
- Route guards (authentication)
- Active state indication

## Module Federation

### Q5: Explain Webpack Module Federation and its benefits.

**Answer:**
Module Federation is a Webpack 5 feature that enables JavaScript applications to dynamically load code from another application at runtime.

**Key concepts:**
- **Host**: Application that loads remote modules (shell)
- **Remote**: Application that exposes modules (MFEs)
- **Shared**: Dependencies shared between host and remotes
- **Exposes**: Modules that remote makes available

**Configuration example:**
```javascript
// Shell (host)
new ModuleFederationPlugin({
  name: 'shell',
  remotes: {
    products: 'products@http://cdn.com/products.js'
  },
  shared: {
    react: { singleton: true }
  }
})

// Products MFE (remote)
new ModuleFederationPlugin({
  name: 'products',
  filename: 'remoteEntry.js',
  exposes: {
    './App': './src/App'
  },
  shared: {
    react: { singleton: true }
  }
})
```

**Benefits:**
- Intelligent dependency sharing (load React once)
- Dynamic loading at runtime
- Independent deployments
- Automatic version management

**Challenge:** Webpack-specific, requires async boundaries

### Q6: What is the "async boundary" problem in Module Federation?

**Answer:**
When using shared dependencies in Module Federation, you need an async boundary to ensure shared modules are loaded before application code runs.

**The Problem:**
```javascript
// index.js - synchronous
import React from 'react'; // ❌ Error: React not loaded yet
import App from './App';
```

**The Solution:**
```javascript
// index.js - sync file, just imports bootstrap
import('./bootstrap'); // Async boundary

// bootstrap.js - async file, can use shared deps
import React from 'react'; // ✅ Works
import ReactDOM from 'react-dom';
import App from './App';

ReactDOM.render(<App />, document.getElementById('root'));
```

**Why needed:** Module Federation needs time to negotiate shared dependencies between host and remote before any code runs.

## Communication and State

### Q7: How do micro frontends communicate with each other?

**Answer:**
Multiple patterns, each with trade-offs:

1. **Custom Events** (Browser API)
   ```javascript
   window.dispatchEvent(new CustomEvent('cart:updated', { detail: cart }));
   window.addEventListener('cart:updated', handler);
   ```
   - Pros: Native, simple
   - Cons: No type safety, global namespace

2. **Event Bus** (Custom implementation)
   ```javascript
   eventBus.emit('cart:updated', cart);
   eventBus.on('cart:updated', handler);
   ```
   - Pros: Centralized, easy to debug
   - Cons: Requires shared implementation

3. **Shared State** (Observable store)
   ```javascript
   cartStore.setState({ items: [...] });
   cartStore.subscribe(newState => { /* update UI */ });
   ```
   - Pros: Reactive, single source of truth
   - Cons: Tighter coupling

4. **Props/Callbacks** (Shell to MFE)
   ```javascript
   mountMFE('products', { onAddToCart: (product) => { /* ... */ } });
   ```
   - Pros: Explicit, type-safe
   - Cons: Only shell-to-MFE

5. **URL/Query Parameters**
   ```javascript
   navigate('/products?category=electronics');
   ```
   - Pros: Bookmarkable, SEO friendly
   - Cons: Limited to strings

**Recommendation**: Event bus for most cases, shared state for frequently changing data (like cart), props for shell-to-MFE communication.

### Q8: How do you manage shared state across micro frontends?

**Answer:**
Several strategies depending on requirements:

1. **Shell-Managed State**
   ```javascript
   // Shell owns state, passes to MFEs as props
   const [cart, setCart] = useState([]);
   mountMFE('products', { cart, onCartUpdate: setCart });
   ```
   - Best for: Authentication, global settings

2. **Shared Observable Store**
   ```javascript
   // Shared store accessible to all MFEs
   window.__CART_STORE__.subscribe(updateUI);
   ```
   - Best for: Shopping cart, notifications

3. **Event-Based Sync**
   ```javascript
   // Each MFE maintains own state, syncs via events
   eventBus.on('cart:updated', (newCart) => setLocalCart(newCart));
   ```
   - Best for: Loosely coupled features

4. **Backend as Source of Truth**
   ```javascript
   // Fetch from API when needed
   const cart = await api.get('/cart');
   ```
   - Best for: Critical data, multi-device sync

**Best practices:**
- Minimize shared state (only what's truly needed)
- Define clear ownership (who writes vs reads)
- Use immutable updates
- Handle stale state

## Vue Shell with React/Angular

### Q9: How would you integrate a React micro frontend into a Vue shell?

**Answer:**
Using dynamic loading with mount/unmount lifecycle:

**React MFE (bootstrap.js):**
```javascript
import React from 'react';
import ReactDOM from 'react-dom/client';
import App from './App';

let root = null;

export function mount(containerId, props) {
  const container = document.getElementById(containerId);
  root = ReactDOM.createRoot(container);
  root.render(<App {...props} />);
}

export function unmount(containerId) {
  if (root) {
    root.unmount();
    root = null;
  }
}
```

**Vue Shell:**
```vue
<template>
  <div :id="containerId" ref="containerRef"></div>
</template>

<script setup>
import { onMounted, onBeforeUnmount } from 'vue';
import { mountMicroFrontend, unmountMicroFrontend } from './mfe-loader';

const props = defineProps(['mfeName']);
const containerId = `mfe-${props.mfeName}`;

onMounted(async () => {
  await mountMicroFrontend(props.mfeName, containerId, {
    user: currentUser,
    onNavigate: (path) => router.push(path)
  });
});

onBeforeUnmount(async () => {
  await unmountMicroFrontend(props.mfeName, containerId);
});
</script>
```

**Key points:**
- Clean mount/unmount lifecycle
- Props passing from shell to MFE
- Module Federation for shared dependencies
- Event communication for bidirectional data flow

### Q10: What challenges arise when mixing frameworks (Vue, React, Angular)?

**Answer:**
**Challenges:**

1. **Multiple Framework Runtimes**
   - Problem: Load Vue, React, Angular = large bundle
   - Solution: Module Federation to share where possible

2. **Different Lifecycle Management**
   - Problem: Each framework has different lifecycle
   - Solution: Standardized mount/unmount interface

3. **Zone.js Conflicts** (Angular specific)
   - Problem: Multiple Angular apps sharing Zone.js
   - Solution: Load Zone.js once in shell, or use zone-less Angular

4. **Router Conflicts**
   - Problem: Each framework has its own router
   - Solution: Hybrid routing (shell top-level, MFE internal)

5. **State Management**
   - Problem: Vue uses Pinia, React uses Redux, Angular uses Services
   - Solution: Framework-agnostic event bus or shared store

6. **CSS Conflicts**
   - Problem: Global styles from different frameworks
   - Solution: CSS modules, scoped styles, or Shadow DOM

**Best practices:**
- Standardize on communication patterns
- Use Web Components as abstraction layer (if needed)
- Test integration thoroughly
- Document framework-specific gotchas

## Performance and Optimization

### Q11: How do you optimize performance in a micro frontend architecture?

**Answer:**
Multiple strategies across different dimensions:

**Bundle Size:**
- Module Federation to share dependencies
- Tree shaking
- Code splitting and lazy loading
- Bundle analysis and optimization

**Loading Performance:**
- Lazy load MFEs (route-based code splitting)
- Preload/prefetch likely-needed MFEs
- Progressive loading (critical first, then rest)
- HTTP/2 or HTTP/3 for parallel loading

**Runtime Performance:**
- Memoization to prevent unnecessary re-renders
- Virtualization for long lists
- Web Workers for heavy computation
- Debounce/throttle frequent events

**Caching:**
- Long cache for versioned assets (1 year)
- Short cache for manifests (60 seconds)
- Service Worker for offline support
- CDN for global distribution

**Monitoring:**
- Track Web Vitals (LCP, FID, CLS)
- Performance API for custom metrics
- Error tracking (Sentry)
- Set and enforce performance budgets

**Example optimization:**
```javascript
// Before: 600KB total
// Shell: 200KB (React) + Products: 200KB (React) + Checkout: 200KB (React)

// After with Module Federation: 295KB total
// Shell: 200KB (React, shared) + Products: 50KB + Checkout: 45KB
// 50% reduction!
```

### Q12: What metrics would you track for a micro frontend application?

**Answer:**
**Performance Metrics:**
- **Core Web Vitals:**
  - LCP (Largest Contentful Paint): < 2.5s
  - FID (First Input Delay): < 100ms
  - CLS (Cumulative Layout Shift): < 0.1
- **Custom metrics:**
  - Time to load each MFE
  - Time to interactive
  - Bundle sizes

**Error Tracking:**
- Error rate per MFE
- Error types and stack traces
- Affected user percentage
- Browser/device breakdown

**Usage Metrics:**
- MFE load frequency
- User flows between MFEs
- Feature adoption rates
- Conversion funnels

**Operational Metrics:**
- Deployment frequency per MFE
- Deployment success rate
- Rollback frequency
- Build times

**Example implementation:**
```javascript
// Web Vitals
import { getLCP, getFID, getCLS } from 'web-vitals';

getLCP(metric => sendToAnalytics({
  name: 'LCP',
  value: metric.value,
  mfe: 'products'
}));

// Custom MFE load time
performance.mark('mfe-start');
await loadMFE('products');
performance.mark('mfe-end');
performance.measure('mfe-load', 'mfe-start', 'mfe-end');
```

## Testing

### Q13: How do you test micro frontends?

**Answer:**
Multi-layered testing approach:

**1. Unit Tests** (Most)
- Test individual components in isolation
- Mock external dependencies
- Fast, cheap, run frequently
```javascript
it('renders product card', () => {
  render(<ProductCard product={mockProduct} />);
  expect(screen.getByText('Product Name')).toBeInTheDocument();
});
```

**2. Integration Tests** (Some)
- Test MFE interactions
- Test mount/unmount lifecycle
- Test communication (event bus, shared state)
```javascript
it('mounts correctly', async () => {
  await mount('container', { user: mockUser });
  expect(container.innerHTML).not.toBe('');
});
```

**3. Contract Tests**
- Ensure MFEs conform to expected interface
- Test that exported functions exist and work
```javascript
it('exports mount and unmount', () => {
  expect(typeof ProductsMFE.mount).toBe('function');
  expect(typeof ProductsMFE.unmount).toBe('function');
});
```

**4. End-to-End Tests** (Few)
- Test complete user journeys
- Test navigation between MFEs
- Use Playwright or Cypress
```javascript
test('complete checkout flow', async ({ page }) => {
  await page.goto('/products');
  await page.click('button:has-text("Add to Cart")');
  await page.goto('/checkout');
  await page.click('button:has-text("Complete Purchase")');
  await expect(page.locator('.confirmation')).toBeVisible();
});
```

**5. Visual Regression Tests**
- Catch unintended UI changes
- Screenshot comparison
```javascript
await percySnapshot(page, 'Products Page');
```

**Key principles:**
- Each MFE has comprehensive unit tests
- Integration tests verify shell-MFE interactions
- E2E tests cover critical user flows
- Run tests in CI/CD pipeline

### Q14: What are the challenges with testing micro frontends?

**Answer:**
**Challenges:**

1. **Integration Complexity**
   - Testing interactions between independently developed MFEs
   - Solution: Contract tests, comprehensive integration tests

2. **Environment Setup**
   - Need all MFEs running for E2E tests
   - Solution: Docker Compose, test environments

3. **Test Data Management**
   - Shared test data across MFEs
   - Solution: API mocking, test data fixtures

4. **Flaky Tests**
   - Race conditions in async loading
   - Solution: Proper waits, retry logic

5. **Version Compatibility**
   - Ensuring tests cover version combinations
   - Solution: Test matrix in CI/CD

6. **Test Ownership**
   - Who owns integration/E2E tests?
   - Solution: Shared responsibility, dedicated QA team

**Best practices:**
- Test MFEs independently in isolation
- Mock external dependencies in unit tests
- Run E2E tests against staging environment
- Use contract tests to catch breaking changes
- Automate everything in CI/CD

## Deployment and Operations

### Q15: How do you handle deployments in a micro frontend architecture?

**Answer:**
**Deployment Strategies:**

1. **Independent Deployment** (Recommended)
   - Each MFE deploys independently
   - Fast iteration, team autonomy
   - Requires good versioning and compatibility testing

2. **Progressive Deployment**
   - Deploy to small percentage first
   - Monitor metrics
   - Gradually increase traffic
   - Easy rollback

**Example workflow:**
```
1. Develop feature in Products MFE
2. Run unit + integration tests
3. Deploy to staging
4. Run E2E tests on staging
5. Deploy to production (10% traffic)
6. Monitor metrics for 1 hour
7. If good: Increase to 50%, then 100%
8. If issues: Rollback to previous version
```

**Versioning:**
```javascript
// Semantic versioning
"version": "2.3.1" // MAJOR.MINOR.PATCH

// Immutable deployments
s3://mfe-products/v2.3.1/remoteEntry.js // Never changes
s3://mfe-products/latest.json // Points to current version
```

**Rollback:**
```bash
# Update version pointer
echo '{"version": "2.3.0"}' > latest.json
aws s3 cp latest.json s3://bucket/
aws cloudfront create-invalidation --paths "/latest.json"
```

**Key principles:**
- Immutable deployments (never overwrite)
- Version all assets
- Quick rollback capability
- Monitor after deployment
- Gradual rollouts for risk mitigation

### Q16: How do you handle breaking changes between the shell and MFEs?

**Answer:**
**Strategies:**

1. **Versioning and Compatibility Matrix**
```javascript
// Document compatible versions
{
  "shell@1.x": {
    "products": "^2.0.0",
    "checkout": "^1.5.0"
  }
}
```

2. **Graceful Degradation**
```javascript
// Shell checks MFE capabilities
if (typeof productsMFE.mount === 'function') {
  // Use new API
  productsMFE.mount(container, props);
} else {
  // Fall back to old API
  productsMFE.render(container);
}
```

3. **Feature Flags**
```javascript
// Enable new features gradually
if (featureFlags.newPropsFormat) {
  mountMFE({ user, cart, onNavigate });
} else {
  mountMFE({ user });
}
```

4. **Contract Tests**
```javascript
// Fail CI if contract broken
it('maintains backward compatibility', () => {
  expect(typeof mount).toBe('function');
  expect(mount.length).toBe(2); // Still accepts 2 args
});
```

5. **Communication**
- Announce breaking changes early
- Provide migration guide
- Support multiple versions temporarily

**Best practices:**
- Avoid breaking changes when possible
- Use semantic versioning
- Communicate changes to all teams
- Provide migration period
- Test compatibility in CI/CD

## Scenario-Based Questions

### Q17: Design a micro frontend architecture for an e-commerce site.

**Answer:**
**Requirements Analysis:**
- Multiple teams: Catalog, Cart/Checkout, User Account
- High traffic, need performance
- Frequent deployments
- Mix of React and Vue

**Architecture:**
```
┌─────────────────────────────────────────┐
│      Vue Shell Application               │
│  - Routing                               │
│  - Authentication                        │
│  - Global navigation/header              │
│  - Shared services (API, analytics)      │
└─────────────┬───────────────────────────┘
              │
    ┌─────────┼─────────┐
    │         │         │
┌───▼────┐ ┌──▼─────┐ ┌▼────────┐
│Products│ │  Cart/ │ │ Account │
│  MFE   │ │Checkout│ │   MFE   │
│(React) │ │  MFE   │ │  (Vue)  │
│        │ │(React) │ │         │
└────────┘ └────────┘ └─────────┘
```

**Routes:**
- `/` - Shell (home page)
- `/products/*` - Products MFE
- `/cart` - Cart MFE
- `/checkout` - Checkout MFE
- `/account/*` - Account MFE

**Communication:**
- Event bus for cross-MFE events (cart updates)
- Shared cart state (observable store)
- Props from shell (user, auth token)

**Technology:**
- Module Federation for dependency sharing
- Vue 3 + Composition API for shell
- React 18 for Products and Cart MFEs
- Pinia for shell state
- Shared design system (CSS custom properties)

**Deployment:**
- S3 + CloudFront
- Independent CI/CD per MFE
- Progressive deployment with monitoring
- Semantic versioning

**Performance:**
- Lazy load MFEs by route
- Share React between MFEs
- Preload likely-needed MFEs
- CDN caching strategy

### Q18: How would you migrate a legacy monolithic application to micro frontends?

**Answer:**
**Strangler Fig Pattern - Gradual Migration:**

**Phase 1: Setup (Weeks 1-2)**
1. Create shell application (Vue)
2. Setup Module Federation
3. Establish communication patterns
4. Create shared design system

**Phase 2: First MFE (Weeks 3-6)**
1. Choose least coupled feature (e.g., User Profile)
2. Build as standalone MFE
3. Integrate with shell via iframe initially
4. Gradually migrate to proper integration

**Phase 3: Incremental Migration (Months 2-12)**
- Migrate feature by feature
- Prioritize by business value and complexity
- Run old and new in parallel

**Example:**
```
Month 1: Shell + User Profile MFE
Month 2: + Product Catalog MFE
Month 3: + Shopping Cart MFE
Month 4: + Checkout MFE
...
Month 12: Full migration complete
```

**Routing Strategy:**
```javascript
// Shell handles all routes
{
  path: '/profile',
  component: ProfileMFE // New MFE
},
{
  path: '/legacy/*',
  component: IframeLegacy // Old app in iframe
}
```

**Key principles:**
- Don't rewrite everything at once
- Business value drives migration order
- Run old and new in parallel
- Incremental, low-risk migration
- Measure and communicate progress

## Additional 2024 Interview Questions

### Q19: What are the most common anti-patterns in micro frontends and how do you avoid them?

**Answer:**
Based on recent research and 2024 best practices:

**Common Anti-Patterns:**

1. **Over-Fragmentation**
   - Problem: Too many micro frontends, unnecessary complexity
   - Solution: Balance modularity with simplicity, combine related features
   - Rule of thumb: Each MFE should represent a significant business domain

2. **Complex Shared State**
   - Problem: Tightly coupled MFEs through shared state
   - Solution: Minimize shared state, use event-driven communication
   - Best practice: "Share nothing unless absolutely necessary"

3. **Inconsistent UI/UX**
   - Problem: Different teams create different user experiences
   - Solution: Mandatory shared design system with reusable components
   - Enforcement: Automated UI testing, design reviews

4. **Communication Breakdown**
   - Problem: Teams working in silos without coordination
   - Solution: Regular cross-team meetings, shared documentation
   - Tools: Confluence, ADRs (Architecture Decision Records)

5. **Inadequate Testing**
   - Problem: Faulty MFEs causing production issues
   - Solution: Comprehensive testing strategy (unit, integration, E2E)
   - Coverage goal: 80%+ for critical paths

6. **Tight Coupling Through APIs**
   - Problem: MFEs dependent on specific API versions
   - Solution: API versioning, backward compatibility
   - Pattern: Use BFF (Backend for Frontend) pattern

**Prevention Strategies:**
- Code reviews with architecture focus
- Regular architecture audits
- Automated checks in CI/CD
- Documentation of patterns and anti-patterns
- Knowledge sharing sessions

### Q20: How do you handle error management across multiple micro frontends?

**Answer:**
Modern error handling strategy (2024 best practices):

**Error Categories:**

1. **Blocking Errors** (prevent app from working)
   ```javascript
   class ErrorBoundary extends React.Component {
     state = { hasError: false, error: null };
     
     static getDerivedStateFromError(error) {
       return { hasError: true, error };
     }
     
     componentDidCatch(error, errorInfo) {
       // Log to error tracking service
       errorTrackingService.log({
         mfe: 'products',
         error: error.message,
         stack: error.stack,
         componentStack: errorInfo.componentStack
       });
     }
     
     render() {
       if (this.state.hasError) {
         return <ErrorFallback error={this.state.error} />;
       }
       return this.props.children;
     }
   }
   ```

2. **Non-Blocking Errors** (app continues working)
   ```javascript
   try {
     await loadOptionalFeature();
   } catch (error) {
     // Log but don't break
     logger.warn('Optional feature failed', error);
     // Show graceful degradation
     showBasicVersion();
   }
   ```

3. **Network Errors**
   ```javascript
   const fetchWithRetry = async (url, retries = 3) => {
     for (let i = 0; i < retries; i++) {
       try {
         return await fetch(url);
       } catch (error) {
         if (i === retries - 1) throw error;
         await delay(1000 * Math.pow(2, i)); // Exponential backoff
       }
     }
   };
   ```

**Centralized Error Management:**
```javascript
// Shell error service
class GlobalErrorManager {
  constructor() {
    this.handlers = new Map();
    this.setupGlobalHandlers();
  }
  
  setupGlobalHandlers() {
    window.addEventListener('error', (event) => {
      this.handleError({
        type: 'runtime',
        message: event.message,
        source: event.filename,
        line: event.lineno
      });
    });
    
    window.addEventListener('unhandledrejection', (event) => {
      this.handleError({
        type: 'promise',
        message: event.reason
      });
    });
  }
  
  handleError(error) {
    // Log to monitoring service
    monitoring.captureException(error);
    
    // Notify user if needed
    if (this.isUserFacing(error)) {
      notificationService.showError(error);
    }
    
    // Attempt recovery
    this.attemptRecovery(error);
  }
  
  registerMFEHandler(mfeName, handler) {
    this.handlers.set(mfeName, handler);
  }
}
```

**Best Practices:**
- Categorize errors by severity
- Use error boundaries in each MFE
- Centralized logging and monitoring
- Graceful degradation
- User-friendly error messages
- Automatic retry with exponential backoff

### Q21: What monitoring and observability strategies do you implement for micro frontends?

**Answer:**
Comprehensive monitoring approach:

**1. Performance Monitoring**
```javascript
// Web Vitals tracking
import { getCLS, getFID, getFCP, getLCP, getTTFB } from 'web-vitals';

function sendToAnalytics(metric) {
  const body = JSON.stringify({
    mfe: 'products',
    metric: metric.name,
    value: metric.value,
    timestamp: Date.now()
  });
  
  // Use sendBeacon for reliability
  navigator.sendBeacon('/api/analytics', body);
}

getCLS(sendToAnalytics);
getFID(sendToAnalytics);
getFCP(sendToAnalytics);
getLCP(sendToAnalytics);
getTTFB(sendToAnalytics);
```

**2. MFE Load Time Tracking**
```javascript
performance.mark('mfe-products-start');
await loadMicroFrontend('products');
performance.mark('mfe-products-end');
performance.measure('mfe-products-load', 'mfe-products-start', 'mfe-products-end');

const measure = performance.getEntriesByName('mfe-products-load')[0];
sendMetric({
  mfe: 'products',
  loadTime: measure.duration,
  timestamp: Date.now()
});
```

**3. Error Tracking**
```javascript
// Sentry integration per MFE
Sentry.init({
  dsn: 'YOUR_DSN',
  environment: 'production',
  release: 'products-mfe@2.3.1',
  integrations: [
    new BrowserTracing(),
    new Replay()
  ],
  tracesSampleRate: 0.1,
  replaysSessionSampleRate: 0.1,
  replaysOnErrorSampleRate: 1.0
});

// Tag with MFE info
Sentry.setTag('mfe', 'products');
Sentry.setTag('version', '2.3.1');
```

**4. User Journey Tracking**
```javascript
// Track navigation between MFEs
eventBus.on('mfe:mount', (data) => {
  analytics.track('MFE Mounted', {
    mfe: data.name,
    previousMfe: data.from,
    loadTime: data.duration
  });
});

eventBus.on('mfe:unmount', (data) => {
  analytics.track('MFE Unmounted', {
    mfe: data.name,
    sessionDuration: data.duration
  });
});
```

**5. Business Metrics**
```javascript
// Track feature usage per MFE
const trackFeatureUsage = (feature) => {
  analytics.track('Feature Used', {
    mfe: 'products',
    feature: feature,
    user: userId,
    timestamp: Date.now()
  });
};
```

**Tools & Services:**
- **Application Performance**: New Relic, Datadog, Dynatrace
- **Error Tracking**: Sentry, Rollbar, Bugsnag
- **User Analytics**: Google Analytics, Mixpanel, Amplitude
- **Real User Monitoring**: SpeedCurve, Pingdom
- **Logging**: ELK Stack, Splunk, Loggly

**Dashboard Metrics to Track:**
- Load time per MFE
- Error rate per MFE
- User flow between MFEs
- Bundle sizes over time
- API response times
- User engagement per MFE

### Q22: How do you implement CI/CD pipelines for micro frontends?

**Answer:**
Modern CI/CD setup (2024 approach):

**Pipeline Structure:**

```yaml
# GitHub Actions example
name: Deploy Products MFE

on:
  push:
    branches: [main]
    paths:
      - 'products-mfe/**'

jobs:
  lint-and-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
      - run: npm ci
      - run: npm run lint
      - run: npm test -- --coverage
      - name: Upload coverage
        uses: codecov/codecov-action@v3

  build:
    needs: lint-and-test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - run: npm ci
      - run: npm run build
      - name: Bundle size check
        run: npm run bundlesize
      - uses: actions/upload-artifact@v3
        with:
          name: dist
          path: dist/

  deploy-staging:
    needs: build
    runs-on: ubuntu-latest
    environment: staging
    steps:
      - uses: actions/download-artifact@v3
      - name: Deploy to S3
        run: |
          aws s3 sync dist/ s3://mfe-products-staging/
      - name: Invalidate CDN
        run: |
          aws cloudfront create-invalidation \
            --distribution-id ${{ secrets.CF_DIST_ID }} \
            --paths "/*"

  integration-tests:
    needs: deploy-staging
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - run: npm install -g playwright
      - run: playwright install
      - run: npm run test:e2e:staging

  deploy-production:
    needs: integration-tests
    runs-on: ubuntu-latest
    environment: production
    steps:
      - uses: actions/download-artifact@v3
      - name: Deploy with versioning
        run: |
          VERSION=$(cat dist/version.txt)
          aws s3 sync dist/ s3://mfe-products-prod/v${VERSION}/
      - name: Update latest pointer
        run: |
          echo "{\"version\": \"${VERSION}\"}" | \
            aws s3 cp - s3://mfe-products-prod/latest.json
      - name: Notify teams
        run: |
          curl -X POST ${{ secrets.SLACK_WEBHOOK }} \
            -d '{"text":"Products MFE v'${VERSION}' deployed"}'
```

**Key Components:**

1. **Independent Pipelines**: Each MFE has its own pipeline
2. **Automated Testing**: Lint, unit, integration, E2E
3. **Bundle Size Checks**: Prevent performance regressions
4. **Staging Deployment**: Test in production-like environment
5. **Integration Tests**: Verify MFE works with shell
6. **Versioned Deployment**: Immutable deployments
7. **Gradual Rollout**: Canary or blue-green deployments
8. **Monitoring**: Track deployment health

**Best Practices:**
- Deploy small, incremental changes
- Use feature flags for risky features
- Maintain backward compatibility
- Have rollback plan (automated if possible)
- Monitor metrics post-deployment
- Use semantic versioning

### Q23: What is Islands Architecture and how does it relate to micro frontends?

**Answer:**
Islands Architecture is a modern pattern popularized in 2024 that challenges traditional SPA approaches:

**Core Concept:**
- Server renders entire page as static HTML
- Only interactive components ("islands") ship JavaScript
- Each island hydrates independently
- Dramatically reduces JavaScript payload

**Relation to Micro Frontends:**

Islands Architecture can be viewed as a **complementary pattern** to traditional micro frontends:

```javascript
// Traditional MFE: Load entire React app
<div id="products-container">
  <!-- 500KB React + Router + State Management + All Components -->
</div>

// Islands Approach: Load only interactive parts
<div class="products-page">
  <!-- Static HTML (0KB JS) -->
  <header>Product Catalog</header>
  
  <!-- Island 1: 20KB JS -->
  <product-filter client:visible />
  
  <!-- Static HTML -->
  <div class="product-grid">...</div>
  
  <!-- Island 2: 15KB JS -->
  <add-to-cart-button client:idle />
</div>
```

**When to Use Each:**

| Use Case | Best Approach |
|----------|---------------|
| Marketing Website | Islands Architecture |
| Blog / Documentation | Islands Architecture |
| E-commerce Product Pages | Islands Architecture |
| Admin Dashboard | Traditional MFE |
| Real-time Collaboration | Traditional MFE |
| Complex Web Apps | Traditional MFE |

**Hybrid Architecture (2024 Best Practice):**

```
┌─────────────────────────────────────┐
│  Public Site (Islands)              │
│  - Landing pages                    │
│  - Product pages                    │
│  - Blog                             │
│  └─ Minimal JS, Fast load           │
└─────────────────────────────────────┘
           │
    User logs in
           ↓
┌─────────────────────────────────────┐
│  Application (Traditional MFE)      │
│  - Dashboard                        │
│  - Account management               │
│  - Complex interactions             │
│  └─ Full interactivity, Vue Shell   │
└─────────────────────────────────────┘
```

**Key Differences:**

1. **JavaScript Loading**
   - Islands: Minimal, per-component
   - MFE: Full application bundles

2. **Interactivity**
   - Islands: Selective, progressive
   - MFE: Entire app interactive

3. **Performance**
   - Islands: Faster initial load
   - MFE: Better for app-like experiences

4. **State Management**
   - Islands: Per-island or simple shared state
   - MFE: Complex shared state management

**Popular Frameworks:**
- **Astro** (most popular)
- **Fresh** (Deno)
- **Qwik** (resumability)
- **Marko** (eBay)

**Interview Tip**: Show awareness of Islands Architecture as a **complementary pattern**, not a replacement. Many companies use both - Islands for marketing sites, Traditional MFEs for applications.

### Q24: What new tools and frameworks should I know about in 2024?

**Answer:**
Essential tools for modern micro frontends:

**Orchestration Frameworks:**
1. **Webpack Module Federation** - Industry standard
2. **Single-SPA** - Battle-tested framework
3. **Piral** - Next-gen portal framework
4. **Qiankun** - Alibaba's micro frontend solution

**Build & Development:**
1. **Vite** - Next-gen build tool (faster than Webpack)
2. **Turbopack** - Rust-based successor to Webpack
3. **Lerna** - Monorepo management
4. **Nx** - Smart, fast build system

**State Management:**
1. **Zustand** - Lightweight state management
2. **Jotai** - Primitive and flexible
3. **Valtio** - Proxy-based state

**Testing:**
1. **Playwright** - Modern E2E testing (replacing Cypress)
2. **Vitest** - Fast unit testing (Vite-powered)
3. **Testing Library** - User-centric testing

**Monitoring:**
1. **Sentry** - Error tracking
2. **Datadog** - Full-stack observability
3. **Lighthouse CI** - Performance monitoring

**Example - Vite with Module Federation:**
```javascript
// vite.config.js
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';
import federation from '@originjs/vite-plugin-federation';

export default defineConfig({
  plugins: [
    react(),
    federation({
      name: 'products',
      filename: 'remoteEntry.js',
      exposes: {
        './App': './src/App'
      },
      shared: ['react', 'react-dom']
    })
  ],
  build: {
    target: 'esnext',
    minify: false,
    cssCodeSplit: false
  }
});
```

---

**Congratulations!** You've completed the updated micro frontend study guide with 2024 best practices. Review these questions, practice with the code examples, and you'll be well-prepared for your interview.

