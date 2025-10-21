# Performance Optimization

## Overview

Micro frontends can introduce performance challenges: more JavaScript to download, multiple frameworks, duplicate dependencies. This section covers strategies to optimize loading time, bundle size, and runtime performance.

## Performance Challenges

### Common Performance Issues

1. **Large Bundle Sizes**: Multiple MFEs + frameworks = lots of JavaScript
2. **Duplicate Dependencies**: Same library bundled multiple times
3. **Sequential Loading**: Waiting for shell before loading MFEs
4. **Network Waterfalls**: Chain of requests before content appears
5. **Framework Overhead**: Multiple framework runtimes
6. **Memory Leaks**: Improper cleanup when unmounting MFEs
7. **Re-renders**: Unnecessary updates across boundaries

## Loading Performance

### 1. Code Splitting

**Lazy Load MFEs Only When Needed**

```javascript
// Vue Shell - Route-based code splitting
const routes = [
  {
    path: '/products',
    component: () => import('./components/MicroFrontendContainer.vue'),
    props: { mfeName: 'products' }
  },
  {
    path: '/checkout',
    component: () => import('./components/MicroFrontendContainer.vue'),
    props: { mfeName: 'checkout' }
  }
];

// Only load Products MFE when /products route is accessed
```

```jsx
// React - Lazy loading with Suspense
import { lazy, Suspense } from 'react';

const ProductsMFE = lazy(() => import('products/App'));
const CheckoutMFE = lazy(() => import('checkout/App'));

function App() {
  return (
    <Suspense fallback={<Loading />}>
      <Routes>
        <Route path="/products/*" element={<ProductsMFE />} />
        <Route path="/checkout/*" element={<CheckoutMFE />} />
      </Routes>
    </Suspense>
  );
}
```

### 2. Preloading and Prefetching

**Load Likely-Needed MFEs in Background**

```javascript
// Preload on user interaction
const preloadProductsMFE = () => {
  const link = document.createElement('link');
  link.rel = 'preload';
  link.as = 'script';
  link.href = 'http://localhost:3001/remoteEntry.js';
  document.head.appendChild(link);
};

// Trigger on hover
<button onMouseEnter={preloadProductsMFE}>
  View Products
</button>

// Or prefetch during idle time
if ('requestIdleCallback' in window) {
  requestIdleCallback(() => {
    preloadProductsMFE();
  });
}
```

**Webpack Prefetch**

```javascript
// Webpack magic comment
const ProductsMFE = lazy(() => import(
  /* webpackPrefetch: true */
  'products/App'
));

// Generates: <link rel="prefetch" href="products.js">
```

### 3. Parallel Loading

**Load Shell and MFEs Simultaneously**

```html
<!DOCTYPE html>
<html>
<head>
  <!-- Load shell and MFE scripts in parallel -->
  <link rel="modulepreload" href="/shell.js">
  <link rel="modulepreload" href="http://cdn.com/products.js">
  <link rel="modulepreload" href="http://cdn.com/checkout.js">
</head>
<body>
  <div id="app"></div>
  <script type="module" src="/shell.js"></script>
</body>
</html>
```

### 4. Progressive Loading

**Show Content Incrementally**

```javascript
// Load critical MFEs first
async function initializeApp() {
  // 1. Show shell immediately
  renderShell();
  
  // 2. Load critical MFEs (above fold)
  await Promise.all([
    loadMFE('header'),
    loadMFE('hero')
  ]);
  
  // 3. Load secondary MFEs (below fold)
  requestIdleCallback(() => {
    loadMFE('footer');
    loadMFE('recommendations');
  });
}
```

### 5. Streaming SSR

**Server-Side Render Shell, Hydrate MFEs Client-Side**

```javascript
// Server renders HTML shell
app.get('/', (req, res) => {
  const shellHTML = renderToString(<Shell />);
  
  res.send(`
    <!DOCTYPE html>
    <html>
      <body>
        <div id="app">${shellHTML}</div>
        <script>
          // Client hydrates and loads MFEs
          hydrate(<Shell />, document.getElementById('app'));
          loadMicroFrontends();
        </script>
      </body>
    </html>
  `);
});
```

## Bundle Size Optimization

### 1. Shared Dependencies (Module Federation)

**Share Common Libraries**

```javascript
// Shell webpack config
new ModuleFederationPlugin({
  name: 'shell',
  remotes: {
    products: 'products@http://localhost:3001/remoteEntry.js'
  },
  shared: {
    // Share React - only load once
    react: {
      singleton: true,
      eager: false,
      requiredVersion: '^18.0.0'
    },
    'react-dom': {
      singleton: true,
      eager: false
    },
    // Share utility libraries
    'lodash': {
      singleton: false // Allow different versions
    }
  }
});

// Products MFE config
new ModuleFederationPlugin({
  name: 'products',
  exposes: {
    './App': './src/App'
  },
  shared: {
    react: { singleton: true, eager: false },
    'react-dom': { singleton: true, eager: false }
  }
});

// Result: React loaded once, shared by shell and all MFEs
```

**Savings Example**:
```
Without sharing:
- Shell: 200KB (React)
- Products MFE: 200KB (React)
- Checkout MFE: 200KB (React)
- Total: 600KB

With sharing:
- Shell: 200KB (React, shared)
- Products MFE: 50KB (no React)
- Checkout MFE: 45KB (no React)
- Total: 295KB (50% reduction!)
```

### 2. Tree Shaking

**Remove Unused Code**

```javascript
// Use ES modules for tree shaking
import { debounce } from 'lodash-es'; // Only imports debounce
// NOT: import _ from 'lodash'; // Imports entire library

// webpack config
optimization: {
  usedExports: true,
  sideEffects: false
}

// package.json
{
  "sideEffects": false
}
```

### 3. Bundle Analysis

**Visualize Bundle Contents**

```javascript
// webpack-bundle-analyzer
const { BundleAnalyzerPlugin } = require('webpack-bundle-analyzer');

module.exports = {
  plugins: [
    new BundleAnalyzerPlugin({
      analyzerMode: 'static',
      openAnalyzer: false,
      reportFilename: 'bundle-report.html'
    })
  ]
};

// Run build and open bundle-report.html
// Identify large dependencies to optimize
```

### 4. Dynamic Imports

**Split Large Dependencies**

```javascript
// Instead of importing large library upfront
import Chart from 'chart.js';

// Dynamically import when needed
async function showChart(data) {
  const { Chart } = await import('chart.js');
  new Chart(ctx, config);
}
```

### 5. Compression

**Enable Compression on Server**

```javascript
// Express.js with compression
const compression = require('compression');
app.use(compression());

// Nginx gzip configuration
gzip on;
gzip_types text/plain text/css application/json application/javascript;
gzip_min_length 1000;

// Brotli for better compression
brotli on;
brotli_types text/plain text/css application/json application/javascript;
```

## Runtime Performance

### 1. Minimize Re-renders

**Avoid Unnecessary Updates**

```jsx
// React - Memoization
const ProductCard = React.memo(({ product }) => {
  return <div>{product.name}</div>;
});

// Only re-render when specific prop changes
const ProductList = React.memo(
  ({ products }) => {
    return products.map(p => <ProductCard key={p.id} product={p} />);
  },
  (prevProps, nextProps) => {
    return prevProps.products === nextProps.products;
  }
);

// useMemo for expensive calculations
const filteredProducts = useMemo(() => {
  return products.filter(p => p.category === selectedCategory);
}, [products, selectedCategory]);
```

```vue
<!-- Vue - Computed properties (cached) -->
<script setup>
import { computed } from 'vue';

const filteredProducts = computed(() => {
  return products.value.filter(p => p.category === selectedCategory.value);
});
</script>
```

### 2. Virtualization

**Render Only Visible Items**

```jsx
// React Virtualized / React Window
import { FixedSizeList } from 'react-window';

function ProductList({ products }) {
  const Row = ({ index, style }) => (
    <div style={style}>
      <ProductCard product={products[index]} />
    </div>
  );

  return (
    <FixedSizeList
      height={600}
      itemCount={products.length}
      itemSize={100}
      width="100%"
    >
      {Row}
    </FixedSizeList>
  );
}

// Instead of rendering 10,000 products, only render ~10 visible ones
```

### 3. Debouncing and Throttling

**Limit Event Handler Calls**

```javascript
// Debounce search input
import { debounce } from 'lodash-es';

const handleSearch = debounce((query) => {
  searchProducts(query);
}, 300); // Wait 300ms after user stops typing

<input onChange={(e) => handleSearch(e.target.value)} />

// Throttle scroll handler
import { throttle } from 'lodash-es';

const handleScroll = throttle(() => {
  checkIfNeedToLoadMore();
}, 100); // Run at most once per 100ms

window.addEventListener('scroll', handleScroll);
```

### 4. Web Workers

**Offload Heavy Computation**

```javascript
// Create worker
const worker = new Worker('calculation-worker.js');

// Send data to worker
worker.postMessage({ products, filters });

// Receive result
worker.onmessage = (event) => {
  const filteredProducts = event.data;
  setProducts(filteredProducts);
};

// calculation-worker.js
self.onmessage = (event) => {
  const { products, filters } = event.data;
  
  // Heavy calculation doesn't block main thread
  const filtered = products.filter(/* complex logic */);
  
  self.postMessage(filtered);
};
```

### 5. Proper Cleanup

**Prevent Memory Leaks**

```javascript
// React - cleanup in useEffect
useEffect(() => {
  const subscription = eventBus.on('event', handler);
  
  // Cleanup function
  return () => {
    subscription.unsubscribe();
  };
}, []);

// Unmount MFE properly
async function unmountMFE(name, containerId) {
  const mfe = registry.get(name);
  
  // Call MFE's unmount function
  if (mfe.unmount) {
    await mfe.unmount(containerId);
  }
  
  // Clear container
  const container = document.getElementById(containerId);
  if (container) {
    container.innerHTML = '';
  }
  
  // Remove event listeners
  eventBus.off(`${name}:*`);
  
  // Clear references
  mfe.instance = null;
}
```

## Caching Strategies

### 1. HTTP Caching

**Leverage Browser Cache**

```javascript
// webpack output with content hashes
output: {
  filename: '[name].[contenthash].js',
  chunkFilename: '[name].[contenthash].chunk.js'
}

// Server cache headers
app.use('/static', express.static('public', {
  maxAge: '1y', // Cache for 1 year
  immutable: true
}));

// HTML (no cache)
res.set('Cache-Control', 'no-cache');

// JS/CSS with hash (long cache)
res.set('Cache-Control', 'public, max-age=31536000, immutable');
```

### 2. Service Worker Caching

**Offline Support and Faster Loading**

```javascript
// service-worker.js
const CACHE_NAME = 'mfe-cache-v1';
const urlsToCache = [
  '/',
  '/shell.js',
  '/static/css/main.css'
];

self.addEventListener('install', (event) => {
  event.waitUntil(
    caches.open(CACHE_NAME)
      .then((cache) => cache.addAll(urlsToCache))
  );
});

self.addEventListener('fetch', (event) => {
  event.respondWith(
    caches.match(event.request)
      .then((response) => {
        // Cache hit - return cached response
        if (response) {
          return response;
        }
        // Fetch from network
        return fetch(event.request);
      })
  );
});
```

### 3. Application-Level Caching

**Cache API Responses**

```javascript
class CachedAPIClient {
  constructor() {
    this.cache = new Map();
    this.ttl = 5 * 60 * 1000; // 5 minutes
  }
  
  async get(url) {
    const cached = this.cache.get(url);
    
    if (cached && Date.now() - cached.timestamp < this.ttl) {
      return cached.data;
    }
    
    const data = await fetch(url).then(r => r.json());
    
    this.cache.set(url, {
      data,
      timestamp: Date.now()
    });
    
    return data;
  }
  
  invalidate(url) {
    this.cache.delete(url);
  }
}
```

## Monitoring Performance

### 1. Web Vitals

**Measure Core Web Vitals**

```javascript
// Install web-vitals
import { getCLS, getFID, getFCP, getLCP, getTTFB } from 'web-vitals';

function sendToAnalytics(metric) {
  // Send to your analytics endpoint
  fetch('/api/analytics', {
    method: 'POST',
    body: JSON.stringify(metric)
  });
}

getCLS(sendToAnalytics);   // Cumulative Layout Shift
getFID(sendToAnalytics);   // First Input Delay
getFCP(sendToAnalytics);   // First Contentful Paint
getLCP(sendToAnalytics);   // Largest Contentful Paint
getTTFB(sendToAnalytics);  // Time to First Byte
```

### 2. Performance API

**Measure Custom Timings**

```javascript
// Mark start of MFE load
performance.mark('mfe-products-start');

await loadMicroFrontend('products');

// Mark end of MFE load
performance.mark('mfe-products-end');

// Calculate duration
performance.measure(
  'mfe-products-load',
  'mfe-products-start',
  'mfe-products-end'
);

// Get measurement
const measures = performance.getEntriesByName('mfe-products-load');
console.log(`Products MFE loaded in ${measures[0].duration}ms`);
```

### 3. Resource Timing

**Analyze Network Requests**

```javascript
// Get all resource timings
const resources = performance.getEntriesByType('resource');

resources.forEach(resource => {
  console.log(`${resource.name}: ${resource.duration}ms`);
  
  // Breakdown
  const dns = resource.domainLookupEnd - resource.domainLookupStart;
  const tcp = resource.connectEnd - resource.connectStart;
  const ttfb = resource.responseStart - resource.requestStart;
  const download = resource.responseEnd - resource.responseStart;
  
  console.log(`  DNS: ${dns}ms, TCP: ${tcp}ms, TTFB: ${ttfb}ms, Download: ${download}ms`);
});
```

## Performance Budget

**Set and Enforce Limits**

```javascript
// webpack-bundle-size-analyzer
// package.json
{
  "scripts": {
    "build": "webpack --mode production",
    "analyze": "webpack --mode production --analyze"
  },
  "bundlesize": [
    {
      "path": "./dist/shell.*.js",
      "maxSize": "200 KB"
    },
    {
      "path": "./dist/products.*.js",
      "maxSize": "100 KB"
    },
    {
      "path": "./dist/checkout.*.js",
      "maxSize": "80 KB"
    }
  ]
}

// CI/CD fails if bundle exceeds budget
```

## Best Practices Checklist

- [ ] Use Module Federation to share dependencies
- [ ] Implement code splitting and lazy loading
- [ ] Preload/prefetch likely-needed MFEs
- [ ] Enable compression (gzip/brotli)
- [ ] Use content hashing for cache busting
- [ ] Implement service worker for offline support
- [ ] Minimize re-renders with memoization
- [ ] Use virtualization for long lists
- [ ] Debounce/throttle frequent events
- [ ] Clean up subscriptions and event listeners
- [ ] Monitor Web Vitals
- [ ] Set and enforce performance budgets
- [ ] Optimize images (WebP, lazy loading)
- [ ] Use CDN for static assets
- [ ] Profile and optimize runtime performance

## Performance Testing

```javascript
// Lighthouse CI
// .lighthouserc.json
{
  "ci": {
    "collect": {
      "url": ["http://localhost:3000/"],
      "numberOfRuns": 3
    },
    "assert": {
      "assertions": {
        "first-contentful-paint": ["error", { "maxNumericValue": 2000 }],
        "largest-contentful-paint": ["error", { "maxNumericValue": 3000 }],
        "cumulative-layout-shift": ["error", { "maxNumericValue": 0.1 }]
      }
    }
  }
}
```

---

**Next**: [11-testing-strategies.md](./11-testing-strategies.md) - Learn how to test micro frontends effectively.

