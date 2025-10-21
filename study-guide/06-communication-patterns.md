# Communication Patterns

## Overview

Micro frontends need to communicate with each other and the shell application. This section covers various communication patterns, their trade-offs, and implementation strategies.

## Communication Requirements

### What Needs to Be Communicated?

1. **User Actions**: Button clicks, navigation, form submissions
2. **State Changes**: Auth status, cart updates, user preferences
3. **Data**: Shared entities (user profile, product data)
4. **Navigation**: Route changes, deep linking
5. **Lifecycle Events**: MFE loaded, error occurred, cleanup needed
6. **UI Coordination**: Modal opened, toast notification

### Design Principles

- **Loose Coupling**: MFEs should work independently
- **No Direct Dependencies**: MFEs shouldn't import from each other
- **Technology Agnostic**: Communication should work across frameworks
- **Opt-in**: MFEs choose what to listen to
- **Discoverable**: Clear contract/API for communication

## Communication Patterns

### 1. Custom Events (Browser API)

**Using Native DOM Events**

```javascript
// Emitting event (from any MFE)
const event = new CustomEvent('user:updated', {
  detail: {
    userId: 123,
    name: 'John Doe'
  },
  bubbles: true,
  composed: true
});
window.dispatchEvent(event);

// Listening for event (in any MFE)
window.addEventListener('user:updated', (event) => {
  console.log('User updated:', event.detail);
  updateLocalUser(event.detail);
});
```

**Pros**:
- Native browser API
- Works across frameworks
- Simple to understand
- No dependencies

**Cons**:
- No type safety
- Global namespace pollution
- Hard to track subscribers
- Memory leaks if not cleaned up

**Best For**: Simple, infrequent communication

### 2. Event Bus (Custom Implementation)

**Centralized Event System**

```javascript
// event-bus.js (Provided by shell)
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
}

export const eventBus = new EventBus();

// Make globally accessible
window.__SHELL_EVENT_BUS__ = eventBus;
```

**Usage in MFEs**:

```javascript
// React MFE
import { useEffect } from 'react';

function ProductList({ eventBus }) {
  useEffect(() => {
    // Subscribe to cart updates
    const unsubscribe = eventBus.on('cart:updated', (cart) => {
      console.log('Cart updated:', cart);
    });

    // Cleanup
    return unsubscribe;
  }, [eventBus]);

  const addToCart = (product) => {
    // Emit event
    eventBus.emit('cart:add', { product });
  };

  return (/* ... */);
}

// Vue MFE
import { onMounted, onUnmounted } from 'vue';

export default {
  setup() {
    const eventBus = window.__SHELL_EVENT_BUS__;
    let unsubscribe;

    onMounted(() => {
      unsubscribe = eventBus.on('cart:updated', (cart) => {
        console.log('Cart updated:', cart);
      });
    });

    onUnmounted(() => {
      unsubscribe?.();
    });
  }
};
```

**Pros**:
- Centralized control
- Easy to debug (single source)
- Can add middleware
- Memory management

**Cons**:
- Still no type safety
- MFEs depend on shell's event bus
- Requires documentation

**Best For**: Most micro frontend scenarios

### 3. Shared State (Observable Store)

**Reactive State Management**

```javascript
// shared-store.js
class SharedStore {
  constructor(initialState = {}) {
    this.state = initialState;
    this.subscribers = new Set();
  }

  getState() {
    return { ...this.state };
  }

  setState(updates) {
    this.state = { ...this.state, ...updates };
    this.notify();
  }

  subscribe(subscriber) {
    this.subscribers.add(subscriber);
    
    // Return unsubscribe
    return () => this.subscribers.delete(subscriber);
  }

  notify() {
    this.subscribers.forEach(subscriber => {
      try {
        subscriber(this.getState());
      } catch (error) {
        console.error('Error in subscriber:', error);
      }
    });
  }
}

// Create shared stores
export const userStore = new SharedStore({
  user: null,
  isAuthenticated: false
});

export const cartStore = new SharedStore({
  items: [],
  total: 0
});

// Expose globally
window.__SHARED_STORES__ = {
  user: userStore,
  cart: cartStore
};
```

**Usage**:

```javascript
// React Hook
import { useState, useEffect } from 'react';

function useSharedStore(store) {
  const [state, setState] = useState(store.getState());

  useEffect(() => {
    const unsubscribe = store.subscribe(setState);
    return unsubscribe;
  }, [store]);

  return state;
}

// React Component
function Header() {
  const cartState = useSharedStore(window.__SHARED_STORES__.cart);
  
  return (
    <div>
      Cart Items: {cartState.items.length}
    </div>
  );
}

// Vue Composable
import { ref, onMounted, onUnmounted } from 'vue';

function useSharedStore(store) {
  const state = ref(store.getState());
  let unsubscribe;

  onMounted(() => {
    unsubscribe = store.subscribe((newState) => {
      state.value = newState;
    });
  });

  onUnmounted(() => {
    unsubscribe?.();
  });

  return state;
}
```

**Pros**:
- Reactive updates
- Single source of truth
- Easy to reason about
- Framework adapters possible

**Cons**:
- Tighter coupling
- State management complexity
- Need careful scoping

**Best For**: Shared data that changes frequently (cart, user session)

### 4. Props/Callbacks

**Direct Communication via Props**

```javascript
// Shell passes props to MFE
mountMicroFrontend('products', 'container', {
  user: currentUser,
  onAddToCart: (product) => {
    // Shell handles cart logic
    cartService.add(product);
  },
  onNavigate: (path) => {
    router.push(path);
  }
});

// React MFE receives props
function ProductList({ user, onAddToCart, onNavigate }) {
  return (
    <div>
      <button onClick={() => onAddToCart(product)}>
        Add to Cart
      </button>
      <button onClick={() => onNavigate('/checkout')}>
        Checkout
      </button>
    </div>
  );
}
```

**Pros**:
- Explicit contract
- Type-safe (with TypeScript)
- Easy to test
- Clear data flow

**Cons**:
- Only shell-to-MFE (not MFE-to-MFE)
- Can be verbose
- Prop drilling

**Best For**: Shell providing APIs to MFEs

### 5. URL/Query Parameters

**Using the URL as Communication Channel**

```javascript
// Navigate with state
router.push('/products?category=electronics&sortBy=price');

// Read in MFE
const urlParams = new URLSearchParams(window.location.search);
const category = urlParams.get('category');
const sortBy = urlParams.get('sortBy');

// Listen for changes
window.addEventListener('popstate', () => {
  const newParams = new URLSearchParams(window.location.search);
  updateFilters(newParams);
});
```

**Pros**:
- Bookmarkable
- Shareable
- Browser back/forward works
- SEO friendly

**Cons**:
- Limited data types (strings)
- Size limitations
- Publicly visible
- Refresh needed for updates

**Best For**: Navigation state, filters, pagination

### 6. Web Storage (localStorage/sessionStorage)

**Sharing Data via Storage**

```javascript
// Write (Products MFE)
localStorage.setItem('recentlyViewed', JSON.stringify(products));

// Read (Recommendations MFE)
const recentlyViewed = JSON.parse(localStorage.getItem('recentlyViewed') || '[]');

// Listen for changes
window.addEventListener('storage', (e) => {
  if (e.key === 'recentlyViewed') {
    updateRecentProducts(JSON.parse(e.newValue));
  }
});
```

**Pros**:
- Persistent across page loads
- Simple API
- Synchronous access
- Cross-tab communication (storage event)

**Cons**:
- Only works in same domain
- Limited to strings
- Storage limits (5-10MB)
- Security concerns

**Best For**: User preferences, recently viewed items, temp data

### 7. Broadcast Channel API

**Cross-Tab Communication**

```javascript
// Create channel
const channel = new BroadcastChannel('mfe-channel');

// Send message
channel.postMessage({
  type: 'cart:updated',
  data: { items: [...], total: 100 }
});

// Receive messages
channel.addEventListener('message', (event) => {
  console.log('Received:', event.data);
  
  if (event.data.type === 'cart:updated') {
    updateCart(event.data.data);
  }
});

// Cleanup
channel.close();
```

**Pros**:
- Cross-tab communication
- Simple API
- Structured data (not just strings)

**Cons**:
- Browser support (modern browsers only)
- Same-origin only
- Not persistent

**Best For**: Multi-tab coordination, real-time updates

### 8. RxJS Observables

**Reactive Streams**

```javascript
// shared-observables.js
import { Subject, BehaviorSubject } from 'rxjs';

// Event streams
export const userEvents$ = new Subject();
export const cartEvents$ = new Subject();

// State streams (with initial value)
export const user$ = new BehaviorSubject(null);
export const cart$ = new BehaviorSubject({ items: [], total: 0 });

// Expose globally
window.__SHARED_RX__ = {
  userEvents$,
  cartEvents$,
  user$,
  cart$
};

// Usage in Angular MFE (natural fit)
import { Component, OnInit, OnDestroy } from '@angular/core';
import { Subject } from 'rxjs';
import { takeUntil } from 'rxjs/operators';

@Component({/* ... */})
export class CheckoutComponent implements OnInit, OnDestroy {
  private destroy$ = new Subject();

  ngOnInit() {
    window.__SHARED_RX__.cart$
      .pipe(takeUntil(this.destroy$))
      .subscribe(cart => {
        this.cartItems = cart.items;
      });
  }

  ngOnDestroy() {
    this.destroy$.next();
    this.destroy$.complete();
  }
}

// Usage in React MFE
import { useEffect, useState } from 'react';

function useObservable(observable$, initialValue) {
  const [value, setValue] = useState(initialValue);

  useEffect(() => {
    const subscription = observable$.subscribe(setValue);
    return () => subscription.unsubscribe();
  }, [observable$]);

  return value;
}

function CartIcon() {
  const cart = useObservable(window.__SHARED_RX__.cart$, { items: [] });
  return <div>Items: {cart.items.length}</div>;
}
```

**Pros**:
- Powerful operators (map, filter, debounce)
- Composable streams
- Natural for Angular
- Handles async complexity

**Cons**:
- Learning curve
- Library dependency
- Overkill for simple cases

**Best For**: Complex async patterns, Angular apps

## Communication Contracts

### Defining Event Schemas

```typescript
// communication-contract.ts
export interface EventSchema {
  // Authentication events
  'auth:login': { user: User; token: string };
  'auth:logout': void;
  'auth:session-expired': void;

  // Cart events
  'cart:add': { product: Product };
  'cart:remove': { productId: string };
  'cart:updated': { items: CartItem[]; total: number };

  // Navigation events
  'navigate': { path: string; state?: any };
  'route:change': { path: string; params: Record<string, string> };

  // UI events
  'modal:open': { component: string; props: any };
  'modal:close': void;
  'notification:show': { message: string; type: 'success' | 'error' | 'info' };
}

// Type-safe event bus
class TypedEventBus<T extends Record<string, any>> {
  private events = new Map<keyof T, Set<Function>>();

  on<K extends keyof T>(event: K, handler: (data: T[K]) => void) {
    if (!this.events.has(event)) {
      this.events.set(event, new Set());
    }
    this.events.get(event)!.add(handler);
    return () => this.off(event, handler);
  }

  emit<K extends keyof T>(event: K, data: T[K]) {
    this.events.get(event)?.forEach(handler => handler(data));
  }

  off<K extends keyof T>(event: K, handler: (data: T[K]) => void) {
    this.events.get(event)?.delete(handler);
  }
}

export const eventBus = new TypedEventBus<EventSchema>();
```

### Documentation

```markdown
# MFE Communication API

## Events

### `auth:login`
Emitted when user successfully logs in.
**Payload**: `{ user: User, token: string }`
**Emitted by**: Shell
**Consumed by**: All MFEs

### `cart:add`
Request to add product to cart.
**Payload**: `{ product: Product }`
**Emitted by**: Products MFE
**Consumed by**: Shell (cart service)

### `cart:updated`
Broadcast when cart state changes.
**Payload**: `{ items: CartItem[], total: number }`
**Emitted by**: Shell (cart service)
**Consumed by**: All MFEs (for cart count display)
```

## Anti-Patterns to Avoid

### ❌ Direct Imports Between MFEs

```javascript
// DON'T: Products MFE importing from Checkout MFE
import { checkoutService } from 'checkout/services';
```

**Why Bad**: Creates tight coupling, defeats independence

**Better**: Communicate via events or shared shell service

### ❌ Shared Mutable State

```javascript
// DON'T: Directly mutating global object
window.__SHARED_DATA__.cart.items.push(newItem);
```

**Why Bad**: Race conditions, unpredictable state

**Better**: Use immutable updates and notifications

### ❌ Synchronous Assumptions

```javascript
// DON'T: Assume MFE is loaded
window.checkoutMFE.openCheckout();
```

**Why Bad**: MFE might not be loaded yet

**Better**: Use async checks or events

## Best Practices

### 1. Namespace Events

```javascript
// Good: Namespaced events
'products:filter-changed'
'cart:item-added'
'auth:login-success'

// Bad: Generic events
'update'
'changed'
'click'
```

### 2. Document Communication Contract

Create a shared document of all events, their payloads, and purpose.

### 3. Use TypeScript for Type Safety

```typescript
interface MFEProps {
  user: User | null;
  onNavigate: (path: string) => void;
  eventBus: EventBus;
}
```

### 4. Clean Up Subscriptions

```javascript
// Always unsubscribe to prevent memory leaks
useEffect(() => {
  const unsubscribe = eventBus.on('event', handler);
  return unsubscribe; // Cleanup
}, []);
```

### 5. Error Handling

```javascript
eventBus.emit('event', data); // Should not throw

// Wrap handlers in try-catch
handlers.forEach(handler => {
  try {
    handler(data);
  } catch (error) {
    console.error('Handler error:', error);
  }
});
```

### 6. Avoid Circular Dependencies

```
Shell → emits auth:login
  ↓
Products → emits cart:add
  ↓
Shell → emits cart:updated
  ↓
Products → updates UI
```

Good: One-way flow, no circular dependency

---

**Next**: [07-routing-navigation.md](./07-routing-navigation.md) - Learn about routing strategies in micro frontends.

