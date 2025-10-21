# Vue Shell Implementation

## Overview

This guide covers implementing Vue 3 as the shell/orchestrator application for a micro frontend architecture. The shell is responsible for loading, mounting, and coordinating React and Angular micro frontends.

## Shell Responsibilities

The Vue shell application must handle:

1. **Application Lifecycle**: Load, mount, unmount micro frontends
2. **Routing**: Determine which MFE to display based on URL
3. **Layout Management**: Provide page structure and slots
4. **Communication**: Enable cross-MFE messaging
5. **Shared Services**: Authentication, API clients, analytics
6. **Error Handling**: Graceful degradation when MFEs fail
7. **Performance**: Lazy loading, code splitting

## Basic Shell Architecture

```
vue-shell/
├── src/
│   ├── main.js                 # App entry point
│   ├── App.vue                 # Root component
│   ├── router/
│   │   └── index.js            # Vue Router configuration
│   ├── store/
│   │   └── index.js            # Shared state (Pinia/Vuex)
│   ├── services/
│   │   ├── mfe-loader.js       # Load micro frontends
│   │   ├── mfe-registry.js     # Track available MFEs
│   │   ├── event-bus.js        # Cross-MFE communication
│   │   └── auth.js             # Shared auth service
│   ├── components/
│   │   ├── MicroFrontendContainer.vue
│   │   └── ErrorBoundary.vue
│   └── layouts/
│       └── DefaultLayout.vue
├── webpack.config.js           # Module Federation config
└── package.json
```

## Creating the Shell

### 1. Core Shell Setup (main.js)

```javascript
import { createApp } from 'vue';
import { createRouter, createWebHistory } from 'vue-router';
import { createPinia } from 'pinia';
import App from './App.vue';
import { setupMicroFrontends } from './services/mfe-loader';

// Create Vue app
const app = createApp(App);

// Setup Pinia for state management
const pinia = createPinia();
app.use(pinia);

// Setup router
const router = createRouter({
  history: createWebHistory(),
  routes: [
    {
      path: '/',
      name: 'home',
      component: () => import('./views/Home.vue')
    },
    // Dynamic routes for micro frontends
    {
      path: '/products/:pathMatch(.*)*',
      name: 'products',
      component: () => import('./components/MicroFrontendContainer.vue'),
      props: { mfeName: 'products' }
    },
    {
      path: '/checkout/:pathMatch(.*)*',
      name: 'checkout',
      component: () => import('./components/MicroFrontendContainer.vue'),
      props: { mfeName: 'checkout' }
    }
  ]
});

app.use(router);

// Initialize micro frontends
setupMicroFrontends();

// Mount app
app.mount('#app');
```

### 2. App.vue - Root Component

```vue
<template>
  <div id="app">
    <ErrorBoundary>
      <!-- Shell-owned header -->
      <header class="shell-header">
        <nav>
          <router-link to="/">Home</router-link>
          <router-link to="/products">Products</router-link>
          <router-link to="/checkout">Checkout</router-link>
        </nav>
        <div class="user-info">{{ user?.name }}</div>
      </header>

      <!-- Main content area where MFEs render -->
      <main class="shell-content">
        <router-view v-slot="{ Component }">
          <Suspense>
            <component :is="Component" />
            <template #fallback>
              <div class="loading">Loading...</div>
            </template>
          </Suspense>
        </router-view>
      </main>

      <!-- Shell-owned footer -->
      <footer class="shell-footer">
        <p>&copy; 2025 My Company</p>
      </footer>
    </ErrorBoundary>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue';
import { useAuthStore } from './stores/auth';
import ErrorBoundary from './components/ErrorBoundary.vue';

const authStore = useAuthStore();
const user = ref(null);

onMounted(async () => {
  await authStore.initialize();
  user.value = authStore.user;
});
</script>

<style>
/* Shell-level styles */
#app {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
}

.shell-content {
  flex: 1;
}

/* Styles scoped to shell, won't affect MFEs */
</style>
```

### 3. Micro Frontend Registry

```javascript
// services/mfe-registry.js
class MicroFrontendRegistry {
  constructor() {
    this.registry = new Map();
  }

  register(config) {
    const {
      name,
      framework,
      url,
      mount,
      unmount,
      routes = [],
      props = {}
    } = config;

    this.registry.set(name, {
      name,
      framework,
      url,
      mount,
      unmount,
      routes,
      props,
      loaded: false,
      instance: null
    });
  }

  get(name) {
    return this.registry.get(name);
  }

  getAll() {
    return Array.from(this.registry.values());
  }

  getByRoute(path) {
    for (const mfe of this.registry.values()) {
      if (mfe.routes.some(route => path.startsWith(route))) {
        return mfe;
      }
    }
    return null;
  }

  async load(name) {
    const mfe = this.registry.get(name);
    if (!mfe) {
      throw new Error(`Micro frontend "${name}" not found`);
    }

    if (mfe.loaded) {
      return mfe.instance;
    }

    // Load the script
    const script = document.createElement('script');
    script.src = mfe.url;
    script.async = true;

    await new Promise((resolve, reject) => {
      script.onload = resolve;
      script.onerror = reject;
      document.head.appendChild(script);
    });

    mfe.loaded = true;
    return mfe;
  }
}

export const registry = new MicroFrontendRegistry();

// Register micro frontends
export function registerMicroFrontends() {
  // React Products MFE
  registry.register({
    name: 'products',
    framework: 'react',
    url: 'http://localhost:3001/remoteEntry.js',
    routes: ['/products'],
    mount: async (containerId, props) => {
      const module = await import('products/App');
      return module.mount(containerId, props);
    },
    unmount: async (containerId) => {
      const module = await import('products/App');
      return module.unmount(containerId);
    }
  });

  // Angular Checkout MFE
  registry.register({
    name: 'checkout',
    framework: 'angular',
    url: 'http://localhost:3002/main.js',
    routes: ['/checkout'],
    mount: async (containerId, props) => {
      const module = await import('checkout/App');
      return module.mount(containerId, props);
    },
    unmount: async (containerId) => {
      const module = await import('checkout/App');
      return module.unmount(containerId);
    }
  });
}
```

### 4. Micro Frontend Loader Service

```javascript
// services/mfe-loader.js
import { registry, registerMicroFrontends } from './mfe-registry';

export function setupMicroFrontends() {
  registerMicroFrontends();
}

export async function loadMicroFrontend(name) {
  try {
    const mfe = await registry.load(name);
    return mfe;
  } catch (error) {
    console.error(`Failed to load micro frontend: ${name}`, error);
    throw error;
  }
}

export async function mountMicroFrontend(name, containerId, props = {}) {
  try {
    const mfe = registry.get(name);
    
    if (!mfe) {
      throw new Error(`Micro frontend "${name}" not found`);
    }

    if (!mfe.loaded) {
      await loadMicroFrontend(name);
    }

    // Create container if it doesn't exist
    let container = document.getElementById(containerId);
    if (!container) {
      container = document.createElement('div');
      container.id = containerId;
      document.body.appendChild(container);
    }

    // Mount the micro frontend
    const instance = await mfe.mount(containerId, props);
    mfe.instance = instance;

    return instance;
  } catch (error) {
    console.error(`Failed to mount micro frontend: ${name}`, error);
    throw error;
  }
}

export async function unmountMicroFrontend(name, containerId) {
  try {
    const mfe = registry.get(name);
    
    if (!mfe || !mfe.loaded) {
      return;
    }

    // Unmount the micro frontend
    if (mfe.unmount) {
      await mfe.unmount(containerId);
    }

    // Clean up container
    const container = document.getElementById(containerId);
    if (container) {
      container.innerHTML = '';
    }

    mfe.instance = null;
  } catch (error) {
    console.error(`Failed to unmount micro frontend: ${name}`, error);
  }
}
```

### 5. Micro Frontend Container Component

```vue
<!-- components/MicroFrontendContainer.vue -->
<template>
  <div class="mfe-wrapper">
    <div v-if="loading" class="mfe-loading">
      <p>Loading {{ mfeName }}...</p>
    </div>
    
    <div v-else-if="error" class="mfe-error">
      <p>Failed to load {{ mfeName }}</p>
      <button @click="retry">Retry</button>
    </div>
    
    <div
      v-else
      :id="containerId"
      class="mfe-container"
      ref="containerRef"
    ></div>
  </div>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount, watch } from 'vue';
import { useRoute } from 'vue-router';
import { mountMicroFrontend, unmountMicroFrontend } from '../services/mfe-loader';
import { useAuthStore } from '../stores/auth';
import { eventBus } from '../services/event-bus';

const props = defineProps({
  mfeName: {
    type: String,
    required: true
  }
});

const route = useRoute();
const authStore = useAuthStore();

const loading = ref(true);
const error = ref(null);
const containerRef = ref(null);
const containerId = `mfe-${props.mfeName}-container`;

async function loadAndMount() {
  loading.value = true;
  error.value = null;

  try {
    // Prepare props to pass to MFE
    const mfeProps = {
      basePath: route.path,
      user: authStore.user,
      token: authStore.token,
      navigate: (path) => {
        // Provide navigation function
        window.location.href = path;
      },
      eventBus: {
        emit: eventBus.emit,
        on: eventBus.on,
        off: eventBus.off
      }
    };

    await mountMicroFrontend(props.mfeName, containerId, mfeProps);
  } catch (err) {
    console.error('Error loading micro frontend:', err);
    error.value = err;
  } finally {
    loading.value = false;
  }
}

async function unmount() {
  await unmountMicroFrontend(props.mfeName, containerId);
}

function retry() {
  loadAndMount();
}

onMounted(() => {
  loadAndMount();
});

onBeforeUnmount(() => {
  unmount();
});

// Reload MFE if route changes within same MFE
watch(() => route.path, (newPath, oldPath) => {
  if (newPath !== oldPath) {
    // Notify MFE of route change instead of full unmount/remount
    eventBus.emit('route:change', { path: newPath });
  }
});
</script>

<style scoped>
.mfe-wrapper {
  width: 100%;
  height: 100%;
}

.mfe-loading,
.mfe-error {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 400px;
}

.mfe-container {
  width: 100%;
  height: 100%;
}
</style>
```

### 6. Event Bus for Communication

```javascript
// services/event-bus.js
class EventBus {
  constructor() {
    this.events = new Map();
  }

  on(event, handler) {
    if (!this.events.has(event)) {
      this.events.set(event, []);
    }
    this.events.get(event).push(handler);

    // Return unsubscribe function
    return () => this.off(event, handler);
  }

  off(event, handler) {
    if (!this.events.has(event)) return;

    const handlers = this.events.get(event);
    const index = handlers.indexOf(handler);
    if (index > -1) {
      handlers.splice(index, 1);
    }
  }

  emit(event, data) {
    if (!this.events.has(event)) return;

    this.events.get(event).forEach(handler => {
      try {
        handler(data);
      } catch (error) {
        console.error(`Error in event handler for "${event}":`, error);
      }
    });
  }

  once(event, handler) {
    const wrappedHandler = (data) => {
      handler(data);
      this.off(event, wrappedHandler);
    };
    this.on(event, wrappedHandler);
  }

  clear(event) {
    if (event) {
      this.events.delete(event);
    } else {
      this.events.clear();
    }
  }
}

export const eventBus = new EventBus();

// Make globally accessible
if (typeof window !== 'undefined') {
  window.__SHELL_EVENT_BUS__ = eventBus;
}
```

### 7. Shared Authentication Store

```javascript
// stores/auth.js
import { defineStore } from 'pinia';
import { ref } from 'vue';

export const useAuthStore = defineStore('auth', () => {
  const user = ref(null);
  const token = ref(null);
  const isAuthenticated = ref(false);

  async function initialize() {
    // Load from storage or validate token
    const storedToken = localStorage.getItem('auth_token');
    if (storedToken) {
      token.value = storedToken;
      await fetchUser();
    }
  }

  async function login(credentials) {
    try {
      const response = await fetch('/api/auth/login', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(credentials)
      });

      const data = await response.json();
      token.value = data.token;
      user.value = data.user;
      isAuthenticated.value = true;

      localStorage.setItem('auth_token', data.token);

      // Notify all MFEs of auth change
      window.__SHELL_EVENT_BUS__?.emit('auth:login', { user: user.value });

      return data;
    } catch (error) {
      console.error('Login failed:', error);
      throw error;
    }
  }

  async function logout() {
    user.value = null;
    token.value = null;
    isAuthenticated.value = false;
    localStorage.removeItem('auth_token');

    // Notify all MFEs
    window.__SHELL_EVENT_BUS__?.emit('auth:logout');
  }

  async function fetchUser() {
    try {
      const response = await fetch('/api/auth/me', {
        headers: {
          'Authorization': `Bearer ${token.value}`
        }
      });

      user.value = await response.json();
      isAuthenticated.value = true;
    } catch (error) {
      console.error('Failed to fetch user:', error);
      logout();
    }
  }

  return {
    user,
    token,
    isAuthenticated,
    initialize,
    login,
    logout
  };
});
```

### 8. Error Boundary Component

```vue
<!-- components/ErrorBoundary.vue -->
<template>
  <div class="error-boundary">
    <div v-if="error" class="error-display">
      <h2>Something went wrong</h2>
      <p>{{ error.message }}</p>
      <button @click="reset">Try Again</button>
    </div>
    <slot v-else></slot>
  </div>
</template>

<script setup>
import { ref, onErrorCaptured } from 'vue';

const error = ref(null);

onErrorCaptured((err) => {
  error.value = err;
  console.error('Caught error:', err);
  
  // Prevent error from propagating
  return false;
});

function reset() {
  error.value = null;
}
</script>

<style scoped>
.error-display {
  padding: 20px;
  background-color: #fee;
  border: 1px solid #fcc;
  border-radius: 4px;
  margin: 20px;
}
</style>
```

## Performance Optimizations

### Lazy Loading MFEs

```javascript
// Only load MFE when needed
const router = createRouter({
  routes: [
    {
      path: '/products',
      component: () => import('./components/MicroFrontendContainer.vue'),
      // Route-level code splitting
      props: { mfeName: 'products' }
    }
  ]
});
```

### Preloading

```javascript
// Preload likely-needed MFEs
router.afterEach((to) => {
  if (to.path === '/') {
    // User on home, likely to visit products
    loadMicroFrontend('products');
  }
});
```

### Caching

```javascript
// Cache loaded MFEs
const loadedScripts = new Map();

async function loadScript(url) {
  if (loadedScripts.has(url)) {
    return loadedScripts.get(url);
  }

  const promise = new Promise((resolve, reject) => {
    const script = document.createElement('script');
    script.src = url;
    script.onload = resolve;
    script.onerror = reject;
    document.head.appendChild(script);
  });

  loadedScripts.set(url, promise);
  return promise;
}
```

---

**Next**: [04-framework-integration.md](./04-framework-integration.md) - Learn how to integrate React and Angular micro frontends with the Vue shell.

