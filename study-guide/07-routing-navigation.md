# Routing and Navigation

## Overview

Routing in micro frontend architectures requires coordinating navigation between the shell and multiple independently-developed applications. This section covers strategies for managing routes, deep linking, and navigation patterns.

## Routing Challenges

### The Problem

- **Multiple Routers**: Each MFE may have its own router (Vue Router, React Router, Angular Router)
- **Route Ownership**: Who owns which routes?
- **Deep Linking**: URLs must work for any MFE
- **Browser History**: Back/forward buttons must work correctly
- **Route Transitions**: Seamless navigation between MFEs
- **Active States**: Highlight active navigation across boundaries

## Routing Strategies

### 1. Shell-Based Routing (Centralized)

**Shell owns all top-level routes**

```javascript
// Vue Shell Router
import { createRouter, createWebHistory } from 'vue-router';
import MicroFrontendContainer from './components/MicroFrontendContainer.vue';

const router = createRouter({
  history: createWebHistory(),
  routes: [
    {
      path: '/',
      name: 'home',
      component: () => import('./views/Home.vue')
    },
    {
      path: '/products/:pathMatch(.*)*',
      name: 'products',
      component: MicroFrontendContainer,
      props: { mfeName: 'products' }
    },
    {
      path: '/checkout/:pathMatch(.*)*',
      name: 'checkout',
      component: MicroFrontendContainer,
      props: { mfeName: 'checkout' }
    },
    {
      path: '/account/:pathMatch(.*)*',
      name: 'account',
      component: MicroFrontendContainer,
      props: { mfeName: 'account' }
    }
  ]
});

// Navigation guard
router.beforeEach((to, from, next) => {
  // Authentication check
  if (to.meta.requiresAuth && !isAuthenticated()) {
    next('/login');
  } else {
    next();
  }
});

export default router;
```

**Pros**:
- Single source of truth
- Easy to implement global guards
- Consistent behavior
- Simple navigation API

**Cons**:
- Shell needs to know all routes
- Less MFE autonomy
- Tight coupling

**Best For**: Smaller applications, strong governance

### 2. Delegated Routing (Decentralized)

**Each MFE manages its own routes**

```javascript
// Shell provides routing API
class RouterRegistry {
  constructor(vueRouter) {
    this.router = vueRouter;
    this.mfeRoutes = new Map();
  }

  registerRoutes(mfeName, routes) {
    this.mfeRoutes.set(mfeName, routes);
    
    // Add routes to Vue Router
    routes.forEach(route => {
      this.router.addRoute({
        path: route.path,
        component: () => import('./components/MicroFrontendContainer.vue'),
        props: { mfeName, route: route.path }
      });
    });
  }

  navigate(path, options = {}) {
    this.router.push({ path, ...options });
  }
}

// Expose to MFEs
window.__SHELL_ROUTER__ = new RouterRegistry(router);

// Products MFE registers routes
window.__SHELL_ROUTER__.registerRoutes('products', [
  { path: '/products', meta: { title: 'Products' } },
  { path: '/products/:id', meta: { title: 'Product Detail' } },
  { path: '/products/search', meta: { title: 'Search' } }
]);

// Checkout MFE registers routes
window.__SHELL_ROUTER__.registerRoutes('checkout', [
  { path: '/checkout', meta: { title: 'Checkout', requiresAuth: true } },
  { path: '/checkout/confirmation', meta: { title: 'Order Confirmation' } }
]);
```

**Pros**:
- MFE autonomy
- Decoupled
- Dynamic route registration

**Cons**:
- Route conflicts possible
- Complex coordination
- Harder to debug

**Best For**: Large applications, autonomous teams

### 3. Hybrid Routing (Recommended)

**Shell manages top-level, MFEs manage sub-routes**

```javascript
// Shell Router - Top Level
const router = createRouter({
  history: createWebHistory(),
  routes: [
    {
      path: '/products',
      component: MicroFrontendContainer,
      props: { mfeName: 'products' },
      children: [] // MFE handles internal routing
    }
  ]
});

// Products MFE - Internal Routes
// Uses React Router in isolation
import { BrowserRouter, Routes, Route } from 'react-router-dom';

function ProductsApp({ basePath }) {
  return (
    <BrowserRouter basename={basePath}>
      <Routes>
        <Route path="/" element={<ProductList />} />
        <Route path="/:id" element={<ProductDetail />} />
        <Route path="/search" element={<ProductSearch />} />
      </Routes>
    </BrowserRouter>
  );
}
```

**Pros**:
- Balance of control and autonomy
- Clear boundaries
- MFEs can use their preferred router

**Cons**:
- Need coordination on path structure
- More complex setup

**Best For**: Most scenarios - good balance

## Implementation Patterns

### History Mode Configuration

```javascript
// Shell: HTML5 History Mode
const shellRouter = createRouter({
  history: createWebHistory(),
  routes: [/* ... */]
});

// React MFE: Must use basename
<BrowserRouter basename="/products">
  <App />
</BrowserRouter>

// Angular MFE: Must set base href
// In bootstrap
providers: [
  { provide: APP_BASE_HREF, useValue: '/checkout' }
]
```

### Passing Routing Props to MFEs

```javascript
// Shell passes routing info
mountMicroFrontend('products', 'container', {
  basePath: '/products',
  initialRoute: window.location.pathname,
  onNavigate: (path) => {
    // MFE requests navigation
    router.push(path);
  }
});

// React MFE uses props
function ProductsApp({ basePath, initialRoute, onNavigate }) {
  const navigate = useNavigate();

  const handleExternalNav = (path) => {
    if (path.startsWith(basePath)) {
      // Internal navigation
      navigate(path.replace(basePath, ''));
    } else {
      // External navigation via shell
      onNavigate(path);
    }
  };

  return (/* ... */);
}
```

### Synchronizing Routes

```javascript
// Shell notifies MFE of route changes
import { watch } from 'vue';
import { useRoute } from 'vue-router';

export default {
  setup() {
    const route = useRoute();

    watch(() => route.path, (newPath) => {
      // Notify MFEs
      window.__SHELL_EVENT_BUS__.emit('route:change', {
        path: newPath,
        params: route.params,
        query: route.query
      });
    });
  }
};

// MFE listens for route changes
useEffect(() => {
  const handleRouteChange = ({ path }) => {
    const relativePath = path.replace('/products', '');
    navigate(relativePath || '/');
  };

  const unsubscribe = eventBus.on('route:change', handleRouteChange);
  return unsubscribe;
}, []);
```

## Navigation Patterns

### 1. Programmatic Navigation

```javascript
// From Shell
router.push('/products/123');

// From MFE (via provided API)
props.onNavigate('/checkout');

// Via Event Bus
eventBus.emit('navigate', { path: '/account' });

// Shell listens
eventBus.on('navigate', ({ path }) => {
  router.push(path);
});
```

### 2. Link Components

```vue
<!-- Shell Navigation -->
<template>
  <nav>
    <router-link to="/">Home</router-link>
    <router-link to="/products">Products</router-link>
    <router-link to="/checkout">Checkout</router-link>
  </nav>
</template>
```

```jsx
// React MFE - Custom Link Component
function NavLink({ to, children }) {
  const handleClick = (e) => {
    e.preventDefault();
    
    if (to.startsWith('/products')) {
      // Internal navigation
      navigate(to.replace('/products', ''));
    } else {
      // External navigation
      window.__SHELL_ROUTER__.navigate(to);
    }
  };

  return (
    <a href={to} onClick={handleClick}>
      {children}
    </a>
  );
}

// Usage
<NavLink to="/products/123">Product 123</NavLink>
<NavLink to="/checkout">Checkout</NavLink>
```

### 3. Back/Forward Handling

```javascript
// Shell handles browser back/forward
window.addEventListener('popstate', (event) => {
  const path = window.location.pathname;
  
  // Notify current MFE
  eventBus.emit('route:change', { path });
  
  // Update shell router if needed
  if (router.currentRoute.value.path !== path) {
    router.replace(path);
  }
});
```

## Deep Linking

### Supporting Direct URLs

```javascript
// Shell must handle any MFE route
// Example: User shares https://example.com/products/123

// Shell router catch-all
{
  path: '/products/:pathMatch(.*)*',
  component: MicroFrontendContainer,
  props: (route) => ({
    mfeName: 'products',
    initialPath: route.path // Pass full path to MFE
  })
}

// MFE uses initialPath
function ProductsApp({ initialPath, basePath }) {
  const navigate = useNavigate();

  useEffect(() => {
    const relativePath = initialPath.replace(basePath, '');
    navigate(relativePath || '/');
  }, []);

  return (/* ... */);
}
```

### Query Parameters

```javascript
// Preserve query params across navigation
const navigate = (path, query = {}) => {
  const queryString = new URLSearchParams(query).toString();
  const fullPath = queryString ? `${path}?${queryString}` : path;
  router.push(fullPath);
};

// Access query params in MFE
const searchParams = new URLSearchParams(window.location.search);
const category = searchParams.get('category');
```

## Route Guards

### Shell-Level Guards

```javascript
// Global authentication check
router.beforeEach(async (to, from, next) => {
  if (to.meta.requiresAuth) {
    const isAuth = await checkAuth();
    if (!isAuth) {
      next('/login');
      return;
    }
  }
  next();
});

// Per-route guards
{
  path: '/checkout',
  component: MicroFrontendContainer,
  meta: { requiresAuth: true },
  beforeEnter: (to, from, next) => {
    if (!hasItemsInCart()) {
      next('/products');
      return;
    }
    next();
  }
}
```

### MFE-Level Guards

```javascript
// React Router guards
function ProtectedRoute({ children }) {
  const user = useSharedStore(userStore);
  
  if (!user) {
    return <Navigate to="/login" replace />;
  }
  
  return children;
}

// Usage
<Routes>
  <Route path="/profile" element={
    <ProtectedRoute>
      <Profile />
    </ProtectedRoute>
  } />
</Routes>
```

## Active Route Indication

### Detecting Active Routes

```vue
<!-- Shell Navigation with Active State -->
<template>
  <nav>
    <router-link
      v-for="link in links"
      :key="link.path"
      :to="link.path"
      :class="{ active: isActive(link.path) }"
    >
      {{ link.label }}
    </router-link>
  </nav>
</template>

<script setup>
import { computed } from 'vue';
import { useRoute } from 'vue-router';

const route = useRoute();

const isActive = (path) => {
  return route.path.startsWith(path);
};
</script>
```

### Cross-MFE Active States

```javascript
// Shell broadcasts current route
watch(() => route.path, (path) => {
  eventBus.emit('route:active', { path });
});

// MFE listens and updates active state
const [activePath, setActivePath] = useState('');

useEffect(() => {
  const unsubscribe = eventBus.on('route:active', ({ path }) => {
    setActivePath(path);
  });
  return unsubscribe;
}, []);

// Apply active class
<Link 
  to="/products"
  className={activePath.startsWith('/products') ? 'active' : ''}
>
  Products
</Link>
```

## Advanced Patterns

### Lazy Loading Based on Route

```javascript
// Load MFE only when route is accessed
const routes = [
  {
    path: '/products',
    component: () => import('./components/MicroFrontendContainer.vue'),
    props: { mfeName: 'products' },
    // Route-level code splitting
    beforeEnter: async (to, from, next) => {
      // Preload MFE before showing route
      await loadMicroFrontend('products');
      next();
    }
  }
];
```

### Route-Based Title Management

```javascript
// Shell updates document title
router.afterEach((to) => {
  document.title = to.meta.title || 'My App';
  
  // Notify MFE for internal title changes
  eventBus.emit('route:title-change', { title: to.meta.title });
});

// MFE can request title change
eventBus.emit('request:title-change', { title: 'Product Detail' });

// Shell listens
eventBus.on('request:title-change', ({ title }) => {
  document.title = title;
});
```

### Breadcrumb Navigation

```javascript
// Shell provides breadcrumb API
class BreadcrumbService {
  constructor() {
    this.crumbs = [];
    this.subscribers = new Set();
  }

  set(crumbs) {
    this.crumbs = crumbs;
    this.notify();
  }

  add(crumb) {
    this.crumbs.push(crumb);
    this.notify();
  }

  subscribe(callback) {
    this.subscribers.add(callback);
    return () => this.subscribers.delete(callback);
  }

  notify() {
    this.subscribers.forEach(cb => cb(this.crumbs));
  }
}

// MFE sets breadcrumbs
window.__BREADCRUMB_SERVICE__.set([
  { label: 'Home', path: '/' },
  { label: 'Products', path: '/products' },
  { label: 'Electronics', path: '/products?category=electronics' }
]);
```

## Testing Navigation

### Unit Testing

```javascript
// Test shell router
import { createRouter, createMemoryHistory } from 'vue-router';

test('navigates to products', async () => {
  const router = createRouter({
    history: createMemoryHistory(),
    routes: [/* ... */]
  });

  await router.push('/products');
  expect(router.currentRoute.value.path).toBe('/products');
});
```

### Integration Testing

```javascript
// Test MFE navigation
import { render, screen, fireEvent } from '@testing-library/react';
import { BrowserRouter } from 'react-router-dom';

test('navigates between product pages', () => {
  const mockNavigate = jest.fn();
  
  render(
    <BrowserRouter>
      <ProductsApp onNavigate={mockNavigate} />
    </BrowserRouter>
  );

  fireEvent.click(screen.getByText('View Product'));
  expect(mockNavigate).toHaveBeenCalledWith('/products/123');
});
```

## Best Practices

1. **Use URL as Source of Truth**: State should be derived from URL when possible
2. **Consistent Path Structure**: Agree on path conventions across teams
3. **Handle 404s Gracefully**: Both shell and MFEs should handle unknown routes
4. **Preserve Query Params**: Don't lose query params during navigation
5. **Support Deep Links**: Any URL should work when entered directly
6. **Update Document Title**: Reflect current page in browser tab
7. **Test Navigation Flows**: Ensure back/forward work correctly
8. **Avoid Hard Refreshes**: Use client-side navigation where possible
9. **Coordinate Route Changes**: Unmount old MFE before mounting new one
10. **Document Route Ownership**: Clear which team owns which routes

---

**Next**: [08-styling-isolation.md](./08-styling-isolation.md) - Learn how to prevent CSS conflicts between micro frontends.

