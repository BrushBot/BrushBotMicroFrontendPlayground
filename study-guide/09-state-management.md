# State Management

## Overview

Managing state in a micro frontend architecture is complex because state can live in multiple places: the shell, individual MFEs, or shared between them. This section covers strategies for effective state management.

## Types of State

### 1. Local State

**State that belongs to a single component/MFE**

```javascript
// React component state
const [count, setCount] = useState(0);

// Vue component state
const count = ref(0);
```

**Characteristics**:
- Private to component
- No sharing needed
- Simple to manage

**Examples**: Form inputs, UI toggles, loading states

### 2. MFE-Level State

**State shared across components within one MFE**

```javascript
// React Context
const ProductsContext = createContext();

function ProductsProvider({ children }) {
  const [filters, setFilters] = useState({});
  const [products, setProducts] = useState([]);
  
  return (
    <ProductsContext.Provider value={{ filters, products, setFilters }}>
      {children}
    </ProductsContext.Provider>
  );
}

// Vue Pinia Store
import { defineStore } from 'pinia';

export const useProductsStore = defineStore('products', {
  state: () => ({
    filters: {},
    products: []
  }),
  actions: {
    setFilters(filters) {
      this.filters = filters;
    }
  }
});
```

**Characteristics**:
- Scoped to MFE
- Not shared across MFEs
- Can use any state management library

**Examples**: Filters, pagination, search queries

### 3. Shared State

**State that needs to be accessed by multiple MFEs**

```javascript
// Shared user state
window.__SHARED_STATE__.user = {
  id: 123,
  name: 'John Doe',
  email: 'john@example.com'
};
```

**Characteristics**:
- Crosses MFE boundaries
- Needs coordination
- Potential consistency issues

**Examples**: Authentication, shopping cart, user preferences

### 4. Server State

**State that lives on the backend**

```javascript
// Fetched from API
const { data: products } = await fetch('/api/products');
```

**Characteristics**:
- Source of truth is server
- May be cached locally
- Can be stale

**Examples**: Product catalog, user profile, order history

## State Management Strategies

### Strategy 1: Shell-Managed State

**Shell owns and distributes state to MFEs**

```javascript
// shell/stores/auth.js
import { defineStore } from 'pinia';

export const useAuthStore = defineStore('auth', {
  state: () => ({
    user: null,
    token: null,
    isAuthenticated: false
  }),
  
  actions: {
    async login(credentials) {
      const response = await fetch('/api/login', {
        method: 'POST',
        body: JSON.stringify(credentials)
      });
      const data = await response.json();
      
      this.user = data.user;
      this.token = data.token;
      this.isAuthenticated = true;
      
      // Persist
      localStorage.setItem('auth_token', data.token);
      
      // Notify MFEs
      window.__SHELL_EVENT_BUS__.emit('auth:login', {
        user: data.user,
        token: data.token
      });
    },
    
    logout() {
      this.user = null;
      this.token = null;
      this.isAuthenticated = false;
      localStorage.removeItem('auth_token');
      
      window.__SHELL_EVENT_BUS__.emit('auth:logout');
    }
  }
});

// Shell passes state to MFEs as props
mountMicroFrontend('products', 'container', {
  user: authStore.user,
  token: authStore.token
});
```

```jsx
// React MFE receives and uses state
function ProductsApp({ user, token }) {
  const [localUser, setLocalUser] = useState(user);
  
  useEffect(() => {
    // Listen for auth changes
    const unsubscribe = window.__SHELL_EVENT_BUS__.on('auth:login', (data) => {
      setLocalUser(data.user);
    });
    
    window.__SHELL_EVENT_BUS__.on('auth:logout', () => {
      setLocalUser(null);
    });
    
    return unsubscribe;
  }, []);
  
  return (
    <div>
      {localUser ? `Welcome, ${localUser.name}` : 'Please login'}
    </div>
  );
}
```

**Pros**:
- Single source of truth
- Centralized control
- Easy to debug

**Cons**:
- Shell becomes complex
- Tight coupling
- All state changes go through shell

**Best For**: Authentication, global settings

### Strategy 2: Shared Observable Store

**State in reactive store accessible to all MFEs**

```javascript
// shared-state/cart-store.js
class CartStore {
  constructor() {
    this.state = {
      items: [],
      total: 0
    };
    this.subscribers = new Set();
    this.loadFromStorage();
  }
  
  getState() {
    return { ...this.state };
  }
  
  addItem(product) {
    this.state.items.push({
      ...product,
      quantity: 1
    });
    this.state.total += product.price;
    this.notify();
    this.saveToStorage();
  }
  
  removeItem(productId) {
    const index = this.state.items.findIndex(item => item.id === productId);
    if (index > -1) {
      this.state.total -= this.state.items[index].price;
      this.state.items.splice(index, 1);
      this.notify();
      this.saveToStorage();
    }
  }
  
  clear() {
    this.state.items = [];
    this.state.total = 0;
    this.notify();
    this.saveToStorage();
  }
  
  subscribe(callback) {
    this.subscribers.add(callback);
    // Immediately call with current state
    callback(this.getState());
    // Return unsubscribe function
    return () => this.subscribers.delete(callback);
  }
  
  notify() {
    this.subscribers.forEach(callback => {
      try {
        callback(this.getState());
      } catch (error) {
        console.error('Error in cart subscriber:', error);
      }
    });
  }
  
  saveToStorage() {
    localStorage.setItem('cart', JSON.stringify(this.state));
  }
  
  loadFromStorage() {
    try {
      const saved = localStorage.getItem('cart');
      if (saved) {
        this.state = JSON.parse(saved);
      }
    } catch (error) {
      console.error('Error loading cart:', error);
    }
  }
}

export const cartStore = new CartStore();

// Make globally accessible
window.__CART_STORE__ = cartStore;
```

```jsx
// React Hook for using shared store
import { useState, useEffect } from 'react';

function useCartStore() {
  const [cart, setCart] = useState(window.__CART_STORE__.getState());
  
  useEffect(() => {
    const unsubscribe = window.__CART_STORE__.subscribe(setCart);
    return unsubscribe;
  }, []);
  
  return {
    cart,
    addItem: (product) => window.__CART_STORE__.addItem(product),
    removeItem: (id) => window.__CART_STORE__.removeItem(id),
    clear: () => window.__CART_STORE__.clear()
  };
}

// Usage in Products MFE
function ProductCard({ product }) {
  const { addItem } = useCartStore();
  
  return (
    <div>
      <h3>{product.name}</h3>
      <button onClick={() => addItem(product)}>
        Add to Cart
      </button>
    </div>
  );
}

// Usage in Checkout MFE
function CartSummary() {
  const { cart, removeItem, clear } = useCartStore();
  
  return (
    <div>
      <h2>Cart ({cart.items.length} items)</h2>
      {cart.items.map(item => (
        <div key={item.id}>
          {item.name} - ${item.price}
          <button onClick={() => removeItem(item.id)}>Remove</button>
        </div>
      ))}
      <p>Total: ${cart.total}</p>
      <button onClick={clear}>Clear Cart</button>
    </div>
  );
}
```

```vue
<!-- Vue Composable for shared store -->
<script setup>
import { ref, onMounted, onUnmounted } from 'vue';

function useCartStore() {
  const cart = ref(window.__CART_STORE__.getState());
  let unsubscribe;
  
  onMounted(() => {
    unsubscribe = window.__CART_STORE__.subscribe((newCart) => {
      cart.value = newCart;
    });
  });
  
  onUnmounted(() => {
    unsubscribe?.();
  });
  
  return {
    cart,
    addItem: (product) => window.__CART_STORE__.addItem(product),
    removeItem: (id) => window.__CART_STORE__.removeItem(id),
    clear: () => window.__CART_STORE__.clear()
  };
}

// Usage
const { cart, addItem } = useCartStore();
</script>

<template>
  <div>Cart: {{ cart.items.length }} items</div>
</template>
```

**Pros**:
- True shared state
- MFEs have direct access
- Framework agnostic

**Cons**:
- No built-in dev tools
- Manual synchronization
- Debugging harder

**Best For**: Shopping cart, notifications, frequently changing shared data

### Strategy 3: Event-Based State Sync

**MFEs maintain own state, sync via events**

```javascript
// Products MFE maintains local cart state
function ProductsMFE() {
  const [localCart, setLocalCart] = useState([]);
  
  useEffect(() => {
    // Listen for cart updates from other MFEs
    const unsubscribe = window.__SHELL_EVENT_BUS__.on('cart:updated', (cart) => {
      setLocalCart(cart.items);
    });
    
    return unsubscribe;
  }, []);
  
  const addToCart = (product) => {
    // Update local state
    const newCart = [...localCart, product];
    setLocalCart(newCart);
    
    // Broadcast update
    window.__SHELL_EVENT_BUS__.emit('cart:updated', {
      items: newCart,
      total: newCart.reduce((sum, item) => sum + item.price, 0)
    });
  };
  
  return (/* ... */);
}

// Checkout MFE also maintains local cart state
function CheckoutMFE() {
  const [localCart, setLocalCart] = useState([]);
  
  useEffect(() => {
    // Request initial cart state
    window.__SHELL_EVENT_BUS__.emit('cart:request');
    
    // Listen for responses and updates
    const unsubscribe = window.__SHELL_EVENT_BUS__.on('cart:updated', (cart) => {
      setLocalCart(cart.items);
    });
    
    return unsubscribe;
  }, []);
  
  return (/* ... */);
}
```

**Pros**:
- Loose coupling
- MFEs stay independent
- Easy to understand

**Cons**:
- Potential inconsistency
- Race conditions
- No single source of truth

**Best For**: Notification systems, activity feeds

### Strategy 4: Backend as Source of Truth

**State lives on server, MFEs fetch as needed**

```javascript
// Shared API client
class APIClient {
  constructor(baseURL, token) {
    this.baseURL = baseURL;
    this.token = token;
  }
  
  async get(endpoint) {
    const response = await fetch(`${this.baseURL}${endpoint}`, {
      headers: {
        'Authorization': `Bearer ${this.token}`
      }
    });
    return response.json();
  }
  
  async post(endpoint, data) {
    const response = await fetch(`${this.baseURL}${endpoint}`, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'Authorization': `Bearer ${this.token}`
      },
      body: JSON.stringify(data)
    });
    return response.json();
  }
}

// Shell provides API client to MFEs
window.__API_CLIENT__ = new APIClient('https://api.example.com', authToken);

// Products MFE fetches cart from API
function ProductsApp() {
  const [cart, setCart] = useState(null);
  
  useEffect(() => {
    loadCart();
  }, []);
  
  const loadCart = async () => {
    const data = await window.__API_CLIENT__.get('/cart');
    setCart(data);
  };
  
  const addToCart = async (product) => {
    await window.__API_CLIENT__.post('/cart/items', { productId: product.id });
    await loadCart(); // Reload cart
    
    // Notify other MFEs
    window.__SHELL_EVENT_BUS__.emit('cart:updated');
  };
  
  return (/* ... */);
}

// Checkout MFE also fetches from API
function CheckoutApp() {
  const [cart, setCart] = useState(null);
  
  useEffect(() => {
    loadCart();
    
    // Reload when notified
    const unsubscribe = window.__SHELL_EVENT_BUS__.on('cart:updated', loadCart);
    return unsubscribe;
  }, []);
  
  const loadCart = async () => {
    const data = await window.__API_CLIENT__.get('/cart');
    setCart(data);
  };
  
  return (/* ... */);
}
```

**Pros**:
- Authoritative source
- Survives page refresh
- Cross-device sync
- Security (validation on server)

**Cons**:
- Network latency
- Requires backend changes
- More API calls
- Offline challenges

**Best For**: Critical data (orders, payments), user profile, multi-device scenarios

### Strategy 5: Local Storage / Session Storage

**Use browser storage as shared state layer**

```javascript
// Utility for storage-based state
class StorageState {
  constructor(key, storage = localStorage) {
    this.key = key;
    this.storage = storage;
    this.subscribers = new Set();
    this.setupListener();
  }
  
  get() {
    try {
      const value = this.storage.getItem(this.key);
      return value ? JSON.parse(value) : null;
    } catch (error) {
      console.error('Error reading from storage:', error);
      return null;
    }
  }
  
  set(value) {
    try {
      this.storage.setItem(this.key, JSON.stringify(value));
      this.notify(value);
    } catch (error) {
      console.error('Error writing to storage:', error);
    }
  }
  
  remove() {
    this.storage.removeItem(this.key);
    this.notify(null);
  }
  
  subscribe(callback) {
    this.subscribers.add(callback);
    // Call immediately with current value
    callback(this.get());
    return () => this.subscribers.delete(callback);
  }
  
  notify(value) {
    this.subscribers.forEach(callback => {
      try {
        callback(value);
      } catch (error) {
        console.error('Error in storage subscriber:', error);
      }
    });
  }
  
  setupListener() {
    // Listen for changes from other tabs
    window.addEventListener('storage', (event) => {
      if (event.key === this.key) {
        const newValue = event.newValue ? JSON.parse(event.newValue) : null;
        this.notify(newValue);
      }
    });
  }
}

// Create shared states
window.__SHARED_STORAGE__ = {
  cart: new StorageState('app:cart'),
  preferences: new StorageState('app:preferences'),
  recentlyViewed: new StorageState('app:recently-viewed')
};

// Usage in MFEs
function useStorageState(storageState) {
  const [value, setValue] = useState(storageState.get());
  
  useEffect(() => {
    const unsubscribe = storageState.subscribe(setValue);
    return unsubscribe;
  }, [storageState]);
  
  return [value, (newValue) => storageState.set(newValue)];
}

// Component
function CartIcon() {
  const [cart] = useStorageState(window.__SHARED_STORAGE__.cart);
  return <div>Cart: {cart?.items.length || 0}</div>;
}
```

**Pros**:
- Persistent across refreshes
- Cross-tab sync (storage event)
- Simple API
- No backend needed

**Cons**:
- String-only values (need JSON)
- Storage limits (5-10MB)
- Same-origin only
- Synchronous API

**Best For**: User preferences, recently viewed, temporary data

## State Hydration

### Loading Initial State

```javascript
// Shell loads and hydrates state on initialization
async function initializeApp() {
  // 1. Load from storage
  const savedAuth = localStorage.getItem('auth_token');
  if (savedAuth) {
    authStore.setToken(savedAuth);
  }
  
  // 2. Fetch from server
  if (authStore.token) {
    const user = await fetchCurrentUser();
    authStore.setUser(user);
  }
  
  // 3. Load cart
  const cart = await fetchCart();
  cartStore.setState(cart);
  
  // 4. Notify MFEs that state is ready
  window.__SHELL_EVENT_BUS__.emit('state:hydrated', {
    user: authStore.user,
    cart: cartStore.getState()
  });
}

// MFEs wait for hydration
function ProductsApp() {
  const [isReady, setIsReady] = useState(false);
  
  useEffect(() => {
    const unsubscribe = window.__SHELL_EVENT_BUS__.on('state:hydrated', () => {
      setIsReady(true);
    });
    return unsubscribe;
  }, []);
  
  if (!isReady) {
    return <div>Loading...</div>;
  }
  
  return <ProductsList />;
}
```

## State Consistency

### Optimistic Updates

```javascript
async function addToCart(product) {
  // 1. Optimistic update (immediate UI feedback)
  cartStore.addItem(product);
  
  try {
    // 2. Send to server
    await api.post('/cart/items', { productId: product.id });
  } catch (error) {
    // 3. Rollback on error
    cartStore.removeItem(product.id);
    showError('Failed to add item to cart');
  }
}
```

### Conflict Resolution

```javascript
// Last-write-wins strategy
function updateUser(updates) {
  const currentUser = userStore.getState();
  const newUser = {
    ...currentUser,
    ...updates,
    updatedAt: Date.now() // Timestamp for conflict resolution
  };
  
  userStore.setState(newUser);
  api.put('/user', newUser);
}

// Server-authoritative strategy
async function updateUser(updates) {
  // Update server first
  const serverUser = await api.put('/user', updates);
  
  // Then update local state with server response
  userStore.setState(serverUser);
}
```

## Best Practices

1. **Minimize Shared State**: Only share what's truly needed across MFEs
2. **Define Clear Ownership**: One source writes, others read
3. **Use Immutable Updates**: Never mutate state directly
4. **Version Your State**: Include version/timestamp for conflict resolution
5. **Handle Stale State**: Implement refresh/invalidation strategies
6. **Clean Up Subscriptions**: Prevent memory leaks
7. **Provide State Getters**: Don't expose raw state object
8. **Document State Shape**: Clear types/interfaces
9. **Test State Flows**: Unit and integration tests
10. **Monitor State Size**: Large objects impact performance

## Anti-Patterns

❌ **Sharing Too Much State**
```javascript
// BAD: Everything is shared
window.__SHARED_STATE__ = {
  products, cart, user, filters, searchQuery, ui, modals, ...
};
```

❌ **Direct State Mutation**
```javascript
// BAD: Mutating shared state directly
window.__SHARED_STATE__.cart.items.push(newItem);
```

❌ **No Synchronization**
```javascript
// BAD: Multiple MFEs writing without coordination
// Products MFE sets cart
// Checkout MFE also sets cart
// → Race condition, data loss
```

---

**Next**: [10-performance-optimization.md](./10-performance-optimization.md) - Learn how to optimize micro frontend performance.

