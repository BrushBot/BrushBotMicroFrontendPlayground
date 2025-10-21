# Vue Shell - Basic Implementation

## Project Structure

```
vue-shell/
├── public/
│   └── index.html
├── src/
│   ├── main.js
│   ├── App.vue
│   ├── router/
│   │   └── index.js
│   ├── stores/
│   │   └── auth.js
│   ├── services/
│   │   ├── mfe-loader.js
│   │   ├── mfe-registry.js
│   │   └── event-bus.js
│   ├── components/
│   │   ├── MicroFrontendContainer.vue
│   │   └── ErrorBoundary.vue
│   └── layouts/
│       └── DefaultLayout.vue
├── webpack.config.js
├── package.json
└── README.md
```

## Installation

```bash
npm create vue@latest vue-shell
cd vue-shell
npm install
npm install pinia vue-router
npm install -D webpack webpack-cli webpack-dev-server
npm install -D @module-federation/webpack-5-plugin
```

## Configuration Files

### package.json

```json
{
  "name": "vue-shell",
  "version": "1.0.0",
  "scripts": {
    "dev": "webpack serve --mode development",
    "build": "webpack --mode production",
    "serve": "serve dist -p 3000"
  },
  "dependencies": {
    "vue": "^3.3.0",
    "vue-router": "^4.2.0",
    "pinia": "^2.1.0"
  },
  "devDependencies": {
    "webpack": "^5.88.0",
    "webpack-cli": "^5.1.0",
    "webpack-dev-server": "^4.15.0",
    "@module-federation/webpack-5-plugin": "^0.0.1",
    "vue-loader": "^17.2.0",
    "@vue/compiler-sfc": "^3.3.0",
    "css-loader": "^6.8.0",
    "style-loader": "^3.3.0",
    "html-webpack-plugin": "^5.5.0"
  }
}
```

### webpack.config.js

```javascript
const path = require('path');
const HtmlWebpackPlugin = require('html-webpack-plugin');
const { VueLoaderPlugin } = require('vue-loader');
const { ModuleFederationPlugin } = require('webpack').container;

module.exports = {
  entry: './src/main.js',
  mode: 'development',
  
  devServer: {
    port: 3000,
    historyApiFallback: true,
    hot: true,
    open: true
  },
  
  output: {
    path: path.resolve(__dirname, 'dist'),
    filename: '[name].[contenthash].js',
    publicPath: 'http://localhost:3000/',
    clean: true
  },
  
  resolve: {
    extensions: ['.js', '.vue', '.json'],
    alias: {
      '@': path.resolve(__dirname, 'src')
    }
  },
  
  module: {
    rules: [
      {
        test: /\.vue$/,
        loader: 'vue-loader'
      },
      {
        test: /\.js$/,
        exclude: /node_modules/,
        use: {
          loader: 'babel-loader',
          options: {
            presets: ['@babel/preset-env']
          }
        }
      },
      {
        test: /\.css$/,
        use: ['style-loader', 'css-loader']
      }
    ]
  },
  
  plugins: [
    new VueLoaderPlugin(),
    new HtmlWebpackPlugin({
      template: './public/index.html',
      title: 'Micro Frontend Shell'
    }),
    new ModuleFederationPlugin({
      name: 'shell',
      remotes: {
        products: 'products@http://localhost:3001/remoteEntry.js',
        checkout: 'checkout@http://localhost:3002/remoteEntry.js'
      },
      shared: {
        vue: {
          singleton: true,
          requiredVersion: '^3.3.0',
          eager: false
        },
        'vue-router': {
          singleton: true,
          eager: false
        },
        pinia: {
          singleton: true,
          eager: false
        }
      }
    })
  ]
};
```

## Source Files

### public/index.html

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Micro Frontend Shell</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }
    
    body {
      font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
    }
  </style>
</head>
<body>
  <div id="app"></div>
</body>
</html>
```

### src/main.js

```javascript
import { createApp } from 'vue';
import { createRouter, createWebHistory } from 'vue-router';
import { createPinia } from 'pinia';
import App from './App.vue';
import routes from './router';
import { setupMicroFrontends } from './services/mfe-loader';
import { eventBus } from './services/event-bus';

// Create Vue app
const app = createApp(App);

// Setup Pinia
const pinia = createPinia();
app.use(pinia);

// Setup Router
const router = createRouter({
  history: createWebHistory(),
  routes
});
app.use(router);

// Initialize micro frontends
setupMicroFrontends();

// Make event bus globally accessible
window.__SHELL_EVENT_BUS__ = eventBus;

// Mount app
app.mount('#app');

console.log('✅ Shell application mounted');
```

### src/App.vue

```vue
<template>
  <div id="app">
    <ErrorBoundary>
      <header class="shell-header">
        <div class="container">
          <div class="logo">
            <h1>MicroShop</h1>
          </div>
          
          <nav class="main-nav">
            <router-link to="/" class="nav-link">Home</router-link>
            <router-link to="/products" class="nav-link">Products</router-link>
            <router-link to="/checkout" class="nav-link">Checkout</router-link>
          </nav>
          
          <div class="user-info">
            <template v-if="user">
              <span>{{ user.name }}</span>
              <button @click="handleLogout" class="btn-logout">Logout</button>
            </template>
            <template v-else>
              <button @click="handleLogin" class="btn-login">Login</button>
            </template>
          </div>
        </div>
      </header>

      <main class="shell-content">
        <router-view v-slot="{ Component }">
          <Suspense>
            <component :is="Component" />
            <template #fallback>
              <div class="loading">
                <div class="spinner"></div>
                <p>Loading...</p>
              </div>
            </template>
          </Suspense>
        </router-view>
      </main>

      <footer class="shell-footer">
        <div class="container">
          <p>&copy; 2025 MicroShop. Built with Micro Frontends.</p>
        </div>
      </footer>
    </ErrorBoundary>
  </div>
</template>

<script setup>
import { ref, onMounted, watch } from 'vue';
import { useRoute } from 'vue-router';
import { useAuthStore } from './stores/auth';
import ErrorBoundary from './components/ErrorBoundary.vue';
import { eventBus } from './services/event-bus';

const route = useRoute();
const authStore = useAuthStore();
const user = ref(null);

onMounted(async () => {
  await authStore.initialize();
  user.value = authStore.user;
  
  console.log('🚀 Shell App mounted, current route:', route.path);
});

// Watch for route changes and notify MFEs
watch(() => route.path, (newPath) => {
  console.log('📍 Route changed:', newPath);
  eventBus.emit('route:change', {
    path: newPath,
    params: route.params,
    query: route.query
  });
});

const handleLogin = async () => {
  await authStore.login({
    email: 'demo@example.com',
    password: 'demo123'
  });
  user.value = authStore.user;
};

const handleLogout = async () => {
  await authStore.logout();
  user.value = null;
};
</script>

<style scoped>
#app {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
}

.shell-header {
  background: #2c3e50;
  color: white;
  padding: 1rem 0;
  box-shadow: 0 2px 4px rgba(0,0,0,0.1);
}

.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 1rem;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.logo h1 {
  font-size: 1.5rem;
  margin: 0;
}

.main-nav {
  display: flex;
  gap: 2rem;
}

.nav-link {
  color: white;
  text-decoration: none;
  padding: 0.5rem 1rem;
  border-radius: 4px;
  transition: background 0.2s;
}

.nav-link:hover,
.nav-link.router-link-active {
  background: rgba(255,255,255,0.1);
}

.user-info {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.btn-login,
.btn-logout {
  background: #42b983;
  color: white;
  border: none;
  padding: 0.5rem 1rem;
  border-radius: 4px;
  cursor: pointer;
  transition: background 0.2s;
}

.btn-login:hover,
.btn-logout:hover {
  background: #35a372;
}

.shell-content {
  flex: 1;
  background: #f5f5f5;
}

.loading {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  min-height: 400px;
}

.spinner {
  width: 50px;
  height: 50px;
  border: 4px solid #f3f3f3;
  border-top: 4px solid #42b983;
  border-radius: 50%;
  animation: spin 1s linear infinite;
}

@keyframes spin {
  0% { transform: rotate(0deg); }
  100% { transform: rotate(360deg); }
}

.shell-footer {
  background: #2c3e50;
  color: white;
  padding: 2rem 0;
  text-align: center;
}
</style>
```

### src/router/index.js

```javascript
import { defineAsyncComponent } from 'vue';

const routes = [
  {
    path: '/',
    name: 'home',
    component: () => import('@/views/Home.vue')
  },
  {
    path: '/products/:pathMatch(.*)*',
    name: 'products',
    component: defineAsyncComponent(() => 
      import('@/components/MicroFrontendContainer.vue')
    ),
    props: { mfeName: 'products' },
    meta: { title: 'Products' }
  },
  {
    path: '/checkout/:pathMatch(.*)*',
    name: 'checkout',
    component: defineAsyncComponent(() => 
      import('@/components/MicroFrontendContainer.vue')
    ),
    props: { mfeName: 'checkout' },
    meta: { title: 'Checkout', requiresAuth: true }
  }
];

export default routes;
```

### src/services/event-bus.js

```javascript
/**
 * Event Bus for cross-MFE communication
 */
class EventBus {
  constructor() {
    this.events = new Map();
    console.log('📢 Event Bus initialized');
  }

  on(event, handler) {
    if (!this.events.has(event)) {
      this.events.set(event, []);
    }
    this.events.get(event).push(handler);
    
    console.log(`🔔 Subscribed to: ${event}`);
    
    // Return unsubscribe function
    return () => this.off(event, handler);
  }

  off(event, handler) {
    if (!this.events.has(event)) return;

    const handlers = this.events.get(event);
    const index = handlers.indexOf(handler);
    if (index > -1) {
      handlers.splice(index, 1);
      console.log(`🔕 Unsubscribed from: ${event}`);
    }
  }

  emit(event, data) {
    if (!this.events.has(event)) return;

    console.log(`📣 Event emitted: ${event}`, data);
    
    this.events.get(event).forEach(handler => {
      try {
        handler(data);
      } catch (error) {
        console.error(`❌ Error in event handler for "${event}":`, error);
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
```

### src/services/mfe-registry.js

```javascript
/**
 * Registry for tracking available micro frontends
 */
class MicroFrontendRegistry {
  constructor() {
    this.registry = new Map();
    console.log('📝 MFE Registry initialized');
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

    console.log(`✅ Registered MFE: ${name} (${framework})`);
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
      throw new Error(`Micro frontend "${name}" not found in registry`);
    }

    if (mfe.loaded) {
      console.log(`⚡ MFE already loaded: ${name}`);
      return mfe;
    }

    console.log(`📦 Loading MFE: ${name} from ${mfe.url}`);

    // Load the script
    const script = document.createElement('script');
    script.src = mfe.url;
    script.async = true;

    await new Promise((resolve, reject) => {
      script.onload = () => {
        console.log(`✅ MFE loaded: ${name}`);
        resolve();
      };
      script.onerror = () => {
        console.error(`❌ Failed to load MFE: ${name}`);
        reject(new Error(`Failed to load ${name}`));
      };
      document.head.appendChild(script);
    });

    mfe.loaded = true;
    return mfe;
  }
}

export const registry = new MicroFrontendRegistry();

/**
 * Register all micro frontends
 */
export function registerMicroFrontends() {
  // Register Products MFE (React)
  registry.register({
    name: 'products',
    framework: 'react',
    url: 'http://localhost:3001/remoteEntry.js',
    routes: ['/products'],
    mount: async (containerId, props) => {
      try {
        const module = await import('products/App');
        return module.mount(containerId, props);
      } catch (error) {
        console.error('Failed to mount products MFE:', error);
        throw error;
      }
    },
    unmount: async (containerId) => {
      try {
        const module = await import('products/App');
        return module.unmount(containerId);
      } catch (error) {
        console.error('Failed to unmount products MFE:', error);
      }
    }
  });

  // Register Checkout MFE (React/Angular)
  registry.register({
    name: 'checkout',
    framework: 'react',
    url: 'http://localhost:3002/remoteEntry.js',
    routes: ['/checkout'],
    mount: async (containerId, props) => {
      try {
        const module = await import('checkout/App');
        return module.mount(containerId, props);
      } catch (error) {
        console.error('Failed to mount checkout MFE:', error);
        throw error;
      }
    },
    unmount: async (containerId) => {
      try {
        const module = await import('checkout/App');
        return module.unmount(containerId);
      } catch (error) {
        console.error('Failed to unmount checkout MFE:', error);
      }
    }
  });

  console.log('📋 All MFEs registered');
}
```

### src/services/mfe-loader.js

```javascript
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

    console.log(`🔧 Mounting MFE: ${name}`);

    // Mount the micro frontend
    const instance = await mfe.mount(containerId, props);
    mfe.instance = instance;

    console.log(`✅ MFE mounted: ${name}`);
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

    console.log(`🔧 Unmounting MFE: ${name}`);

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
    
    console.log(`✅ MFE unmounted: ${name}`);
  } catch (error) {
    console.error(`Failed to unmount micro frontend: ${name}`, error);
  }
}
```

### src/stores/auth.js

```javascript
import { defineStore } from 'pinia';
import { ref } from 'vue';
import { eventBus } from '../services/event-bus';

export const useAuthStore = defineStore('auth', () => {
  const user = ref(null);
  const token = ref(null);
  const isAuthenticated = ref(false);

  async function initialize() {
    console.log('🔐 Initializing auth store...');
    
    // Load from storage
    const storedToken = localStorage.getItem('auth_token');
    if (storedToken) {
      token.value = storedToken;
      await fetchUser();
    }
  }

  async function login(credentials) {
    try {
      console.log('🔐 Logging in...');
      
      // Simulate API call
      await new Promise(resolve => setTimeout(resolve, 500));
      
      const mockUser = {
        id: 1,
        name: 'John Doe',
        email: credentials.email
      };
      
      const mockToken = 'mock-jwt-token-12345';
      
      user.value = mockUser;
      token.value = mockToken;
      isAuthenticated.value = true;

      localStorage.setItem('auth_token', mockToken);

      // Notify all MFEs
      eventBus.emit('auth:login', {
        user: user.value,
        token: token.value
      });

      console.log('✅ Login successful');
      
      return { user: mockUser, token: mockToken };
    } catch (error) {
      console.error('❌ Login failed:', error);
      throw error;
    }
  }

  async function logout() {
    console.log('🔐 Logging out...');
    
    user.value = null;
    token.value = null;
    isAuthenticated.value = false;
    localStorage.removeItem('auth_token');

    // Notify all MFEs
    eventBus.emit('auth:logout');
    
    console.log('✅ Logout successful');
  }

  async function fetchUser() {
    try {
      // Simulate API call
      await new Promise(resolve => setTimeout(resolve, 300));
      
      user.value = {
        id: 1,
        name: 'John Doe',
        email: 'john@example.com'
      };
      isAuthenticated.value = true;
      
      console.log('✅ User fetched');
    } catch (error) {
      console.error('❌ Failed to fetch user:', error);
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

### src/components/MicroFrontendContainer.vue

```vue
<template>
  <div class="mfe-wrapper">
    <div v-if="loading" class="mfe-loading">
      <div class="spinner"></div>
      <p>Loading {{ mfeName }}...</p>
    </div>
    
    <div v-else-if="error" class="mfe-error">
      <h2>⚠️ Failed to load {{ mfeName }}</h2>
      <p>{{ error.message }}</p>
      <button @click="retry" class="btn-retry">Retry</button>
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
        window.location.href = path;
      },
      eventBus: {
        emit: eventBus.emit.bind(eventBus),
        on: eventBus.on.bind(eventBus),
        off: eventBus.off.bind(eventBus)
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
  min-height: 400px;
}

.mfe-loading,
.mfe-error {
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  min-height: 400px;
  padding: 2rem;
}

.spinner {
  width: 50px;
  height: 50px;
  border: 4px solid #f3f3f3;
  border-top: 4px solid #42b983;
  border-radius: 50%;
  animation: spin 1s linear infinite;
  margin-bottom: 1rem;
}

@keyframes spin {
  0% { transform: rotate(0deg); }
  100% { transform: rotate(360deg); }
}

.mfe-error {
  color: #dc3545;
}

.btn-retry {
  background: #42b983;
  color: white;
  border: none;
  padding: 0.75rem 1.5rem;
  border-radius: 4px;
  cursor: pointer;
  font-size: 1rem;
  margin-top: 1rem;
}

.btn-retry:hover {
  background: #35a372;
}

.mfe-container {
  width: 100%;
  height: 100%;
}
</style>
```

### src/components/ErrorBoundary.vue

```vue
<template>
  <div class="error-boundary">
    <div v-if="error" class="error-display">
      <h2>⚠️ Something went wrong</h2>
      <p>{{ error.message }}</p>
      <details>
        <summary>Error Details</summary>
        <pre>{{ error.stack }}</pre>
      </details>
      <button @click="reset" class="btn-reset">Try Again</button>
    </div>
    <slot v-else></slot>
  </div>
</template>

<script setup>
import { ref, onErrorCaptured } from 'vue';

const error = ref(null);

onErrorCaptured((err) => {
  error.value = err;
  console.error('❌ Error caught by boundary:', err);
  
  // Prevent error from propagating
  return false;
});

function reset() {
  error.value = null;
}
</script>

<style scoped>
.error-display {
  padding: 2rem;
  background-color: #fee;
  border: 2px solid #fcc;
  border-radius: 8px;
  margin: 2rem;
  text-align: center;
}

.error-display h2 {
  color: #dc3545;
  margin-bottom: 1rem;
}

.error-display p {
  margin-bottom: 1rem;
}

details {
  text-align: left;
  background: white;
  padding: 1rem;
  border-radius: 4px;
  margin: 1rem 0;
}

summary {
  cursor: pointer;
  font-weight: bold;
  margin-bottom: 0.5rem;
}

pre {
  overflow-x: auto;
  font-size: 0.875rem;
}

.btn-reset {
  background: #42b983;
  color: white;
  border: none;
  padding: 0.75rem 1.5rem;
  border-radius: 4px;
  cursor: pointer;
  font-size: 1rem;
  margin-top: 1rem;
}

.btn-reset:hover {
  background: #35a372;
}
</style>
```

### src/views/Home.vue

```vue
<template>
  <div class="home">
    <div class="container">
      <h1>Welcome to MicroShop</h1>
      <p>A micro frontend e-commerce example</p>
      
      <div class="features">
        <div class="feature-card">
          <h3>🛍️ Browse Products</h3>
          <p>Explore our product catalog (React MFE)</p>
          <router-link to="/products" class="btn">View Products</router-link>
        </div>
        
        <div class="feature-card">
          <h3>🛒 Checkout</h3>
          <p>Complete your purchase (React/Angular MFE)</p>
          <router-link to="/checkout" class="btn">Go to Checkout</router-link>
        </div>
      </div>
      
      <div class="info">
        <h2>Architecture</h2>
        <ul>
          <li>Shell: Vue 3 + Module Federation</li>
          <li>Products MFE: React 18</li>
          <li>Checkout MFE: React 18 / Angular 15+</li>
          <li>Communication: Event Bus + Shared State</li>
        </ul>
      </div>
    </div>
  </div>
</template>

<script setup>
import { onMounted } from 'vue';

onMounted(() => {
  console.log('🏠 Home page mounted');
});
</script>

<style scoped>
.home {
  padding: 3rem 0;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 1rem;
}

h1 {
  font-size: 2.5rem;
  margin-bottom: 0.5rem;
  text-align: center;
}

.home > .container > p {
  text-align: center;
  font-size: 1.25rem;
  color: #666;
  margin-bottom: 3rem;
}

.features {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 2rem;
  margin-bottom: 3rem;
}

.feature-card {
  background: white;
  padding: 2rem;
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.1);
  text-align: center;
}

.feature-card h3 {
  font-size: 1.5rem;
  margin-bottom: 1rem;
}

.feature-card p {
  margin-bottom: 1.5rem;
  color: #666;
}

.btn {
  display: inline-block;
  background: #42b983;
  color: white;
  text-decoration: none;
  padding: 0.75rem 1.5rem;
  border-radius: 4px;
  transition: background 0.2s;
}

.btn:hover {
  background: #35a372;
}

.info {
  background: white;
  padding: 2rem;
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.1);
}

.info h2 {
  margin-bottom: 1rem;
}

.info ul {
  list-style-position: inside;
  line-height: 1.8;
}
</style>
```

## Running the Shell

```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build

# Serve production build
npm run serve
```

The shell will be available at `http://localhost:3000`.

**Note**: Make sure your MFEs are running on their respective ports (3001 for Products, 3002 for Checkout) before starting the shell.

