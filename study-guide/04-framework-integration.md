# Framework Integration

## Overview

This section covers how to integrate React and Angular micro frontends into a Vue shell application. Each framework has its own lifecycle and mounting requirements that must be handled properly.

## Integration Principles

### Key Requirements

1. **Clean Mount/Unmount**: Properly initialize and cleanup
2. **Props Passing**: Pass data from shell to MFE
3. **Event Handling**: Enable bidirectional communication
4. **Routing Integration**: Handle navigation within and between MFEs
5. **Style Isolation**: Prevent CSS conflicts
6. **Error Boundaries**: Graceful error handling

### Lifecycle Management

```
Shell Lifecycle:
  1. Load MFE bundle (script)
  2. Call mount() with container and props
  3. MFE renders into container
  4. On navigation away: call unmount()
  5. Clean up container
```

## React Integration

### React MFE Structure

```
react-products-mfe/
├── src/
│   ├── index.js              # Export mount/unmount
│   ├── App.jsx               # Root React component
│   ├── bootstrap.js          # Async initialization
│   └── components/
├── webpack.config.js         # Module Federation config
└── package.json
```

### React MFE Entry Point

```javascript
// src/bootstrap.js
import React from 'react';
import ReactDOM from 'react-dom/client';
import { BrowserRouter } from 'react-router-dom';
import App from './App';

let root = null;

// Mount function called by shell
export function mount(containerId, props = {}) {
  const container = document.getElementById(containerId);
  
  if (!container) {
    throw new Error(`Container #${containerId} not found`);
  }

  // Create React root
  root = ReactDOM.createRoot(container);

  // Render with props from shell
  root.render(
    <React.StrictMode>
      <BrowserRouter basename={props.basePath || '/products'}>
        <App
          user={props.user}
          onNavigate={props.navigate}
          eventBus={props.eventBus}
        />
      </BrowserRouter>
    </React.StrictMode>
  );

  return {
    update(newProps) {
      // Handle prop updates without full remount
      root.render(
        <React.StrictMode>
          <BrowserRouter basename={newProps.basePath || '/products'}>
            <App
              user={newProps.user}
              onNavigate={newProps.navigate}
              eventBus={newProps.eventBus}
            />
          </BrowserRouter>
        </React.StrictMode>
      );
    }
  };
}

// Unmount function called by shell
export function unmount(containerId) {
  if (root) {
    root.unmount();
    root = null;
  }

  // Additional cleanup
  const container = document.getElementById(containerId);
  if (container) {
    container.innerHTML = '';
  }
}

// For standalone development
if (process.env.NODE_ENV === 'development' && !window.__POWERED_BY_SHELL__) {
  mount('root', {
    basePath: '/products',
    user: { id: 1, name: 'Dev User' }
  });
}
```

```javascript
// src/index.js
// Async boundary to enable dynamic imports
import('./bootstrap');
```

### React App Component

```jsx
// src/App.jsx
import React, { useEffect, useState } from 'react';
import { Routes, Route, useNavigate } from 'react-router-dom';
import ProductList from './components/ProductList';
import ProductDetail from './components/ProductDetail';

function App({ user, onNavigate, eventBus }) {
  const navigate = useNavigate();
  const [currentUser, setCurrentUser] = useState(user);

  useEffect(() => {
    // Listen for auth changes from shell
    const unsubscribe = eventBus?.on('auth:login', (data) => {
      setCurrentUser(data.user);
    });

    eventBus?.on('auth:logout', () => {
      setCurrentUser(null);
    });

    // Listen for route changes from shell
    eventBus?.on('route:change', (data) => {
      const newPath = data.path.replace('/products', '');
      navigate(newPath || '/');
    });

    return () => {
      unsubscribe?.();
    };
  }, [eventBus, navigate]);

  // Custom navigation that notifies shell
  const handleNavigate = (path) => {
    if (path.startsWith('/products')) {
      // Internal route
      navigate(path.replace('/products', ''));
    } else {
      // External route - use shell navigation
      onNavigate?.(path);
    }
  };

  return (
    <div className="react-products-app">
      <h1>Products (React MFE)</h1>
      {currentUser && <p>Welcome, {currentUser.name}</p>}
      
      <Routes>
        <Route path="/" element={<ProductList onNavigate={handleNavigate} />} />
        <Route path="/:id" element={<ProductDetail onNavigate={handleNavigate} />} />
      </Routes>
    </div>
  );
}

export default App;
```

### React Webpack Configuration

```javascript
// webpack.config.js
const ModuleFederationPlugin = require('webpack/lib/container/ModuleFederationPlugin');
const deps = require('./package.json').dependencies;

module.exports = {
  entry: './src/index.js',
  mode: 'development',
  devServer: {
    port: 3001,
    historyApiFallback: true,
    headers: {
      'Access-Control-Allow-Origin': '*'
    }
  },
  output: {
    publicPath: 'http://localhost:3001/',
    uniqueName: 'products'
  },
  module: {
    rules: [
      {
        test: /\.jsx?$/,
        exclude: /node_modules/,
        use: {
          loader: 'babel-loader',
          options: {
            presets: ['@babel/preset-react', '@babel/preset-env']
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
    new ModuleFederationPlugin({
      name: 'products',
      filename: 'remoteEntry.js',
      exposes: {
        './App': './src/bootstrap'
      },
      shared: {
        react: {
          singleton: true,
          requiredVersion: deps.react,
          eager: false
        },
        'react-dom': {
          singleton: true,
          requiredVersion: deps['react-dom'],
          eager: false
        },
        'react-router-dom': {
          singleton: true,
          requiredVersion: deps['react-router-dom'],
          eager: false
        }
      }
    })
  ]
};
```

## Angular Integration

### Angular MFE Structure

```
angular-checkout-mfe/
├── src/
│   ├── main.ts                    # Bootstrap and exports
│   ├── app/
│   │   ├── app.module.ts
│   │   ├── app.component.ts
│   │   └── components/
│   └── index.html
├── webpack.config.js              # Module Federation
├── angular.json
└── package.json
```

### Angular MFE Bootstrap

```typescript
// src/main.ts
import { platformBrowserDynamic } from '@angular/platform-browser-dynamic';
import { AppModule } from './app/app.module';
import { ApplicationRef } from '@angular/core';

let appRef: ApplicationRef | null = null;

// Mount function for shell
export async function mount(containerId: string, props: any = {}) {
  const container = document.getElementById(containerId);
  
  if (!container) {
    throw new Error(`Container #${containerId} not found`);
  }

  // Create app element
  const appRoot = document.createElement('app-root');
  container.appendChild(appRoot);

  // Provide props through global object (Angular can access via injection)
  (window as any).__SHELL_PROPS__ = props;

  // Bootstrap Angular
  const moduleRef = await platformBrowserDynamic().bootstrapModule(AppModule);
  appRef = moduleRef.injector.get(ApplicationRef);

  return {
    update(newProps: any) {
      // Update global props
      (window as any).__SHELL_PROPS__ = newProps;
      // Could emit event that Angular app subscribes to
      window.dispatchEvent(new CustomEvent('shell:props:update', { 
        detail: newProps 
      }));
    }
  };
}

// Unmount function for shell
export async function unmount(containerId: string) {
  if (appRef) {
    appRef.destroy();
    appRef = null;
  }

  const container = document.getElementById(containerId);
  if (container) {
    container.innerHTML = '';
  }

  // Cleanup global
  delete (window as any).__SHELL_PROPS__;
}

// Standalone development
if ((window as any).__SHELL_MODE__ !== true) {
  mount('root', {
    basePath: '/checkout',
    user: { id: 1, name: 'Dev User' }
  });
}
```

### Angular App Module

```typescript
// src/app/app.module.ts
import { NgModule, APP_INITIALIZER } from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';
import { RouterModule } from '@angular/router';
import { AppComponent } from './app.component';
import { ShellService } from './services/shell.service';

function initializeApp(shellService: ShellService) {
  return () => shellService.initialize();
}

@NgModule({
  declarations: [AppComponent],
  imports: [
    BrowserModule,
    RouterModule.forRoot([
      { path: '', component: CheckoutComponent },
      { path: 'confirmation', component: ConfirmationComponent }
    ], { useHash: false })
  ],
  providers: [
    ShellService,
    {
      provide: APP_INITIALIZER,
      useFactory: initializeApp,
      deps: [ShellService],
      multi: true
    }
  ],
  bootstrap: [AppComponent]
})
export class AppModule {}
```

### Angular Shell Service

```typescript
// src/app/services/shell.service.ts
import { Injectable } from '@angular/core';
import { Router } from '@angular/router';
import { BehaviorSubject, fromEvent } from 'rxjs';

interface ShellProps {
  basePath?: string;
  user?: any;
  navigate?: (path: string) => void;
  eventBus?: {
    emit: (event: string, data: any) => void;
    on: (event: string, handler: (data: any) => void) => void;
    off: (event: string, handler: (data: any) => void) => void;
  };
}

@Injectable({
  providedIn: 'root'
})
export class ShellService {
  private propsSubject = new BehaviorSubject<ShellProps>({});
  public props$ = this.propsSubject.asObservable();

  constructor(private router: Router) {}

  initialize() {
    // Load initial props from global
    const initialProps = (window as any).__SHELL_PROPS__ || {};
    this.propsSubject.next(initialProps);

    // Listen for prop updates
    fromEvent(window, 'shell:props:update').subscribe((event: any) => {
      this.propsSubject.next(event.detail);
    });

    // Listen for shell events
    if (initialProps.eventBus) {
      initialProps.eventBus.on('auth:login', (data: any) => {
        console.log('Auth login event received', data);
        this.propsSubject.next({ ...this.propsSubject.value, user: data.user });
      });

      initialProps.eventBus.on('auth:logout', () => {
        console.log('Auth logout event received');
        this.propsSubject.next({ ...this.propsSubject.value, user: null });
      });

      initialProps.eventBus.on('route:change', (data: any) => {
        const newPath = data.path.replace('/checkout', '');
        this.router.navigateByUrl(newPath || '/');
      });
    }
  }

  getProps(): ShellProps {
    return this.propsSubject.value;
  }

  navigate(path: string) {
    const props = this.propsSubject.value;
    if (path.startsWith('/checkout')) {
      // Internal navigation
      this.router.navigateByUrl(path.replace('/checkout', ''));
    } else if (props.navigate) {
      // External navigation via shell
      props.navigate(path);
    } else {
      // Fallback
      window.location.href = path;
    }
  }

  emit(event: string, data: any) {
    const props = this.propsSubject.value;
    props.eventBus?.emit(event, data);
  }
}
```

### Angular App Component

```typescript
// src/app/app.component.ts
import { Component, OnInit } from '@angular/core';
import { ShellService } from './services/shell.service';

@Component({
  selector: 'app-root',
  template: `
    <div class="angular-checkout-app">
      <h1>Checkout (Angular MFE)</h1>
      <p *ngIf="user">Welcome, {{ user.name }}</p>
      <router-outlet></router-outlet>
    </div>
  `,
  styleUrls: ['./app.component.css']
})
export class AppComponent implements OnInit {
  user: any = null;

  constructor(private shellService: ShellService) {}

  ngOnInit() {
    this.shellService.props$.subscribe(props => {
      this.user = props.user;
    });
  }
}
```

### Angular Webpack Configuration

```javascript
// webpack.config.js
const ModuleFederationPlugin = require('webpack/lib/container/ModuleFederationPlugin');
const path = require('path');

module.exports = {
  output: {
    uniqueName: 'checkout',
    publicPath: 'http://localhost:3002/'
  },
  optimization: {
    runtimeChunk: false
  },
  resolve: {
    alias: {
      '@angular': path.resolve(__dirname, 'node_modules/@angular')
    }
  },
  plugins: [
    new ModuleFederationPlugin({
      name: 'checkout',
      filename: 'remoteEntry.js',
      exposes: {
        './App': './src/main.ts'
      },
      shared: {
        '@angular/core': { singleton: true, strictVersion: true, eager: false },
        '@angular/common': { singleton: true, strictVersion: true, eager: false },
        '@angular/router': { singleton: true, strictVersion: true, eager: false },
        '@angular/platform-browser': { singleton: true, strictVersion: true, eager: false }
      }
    })
  ]
};
```

## Web Components as Integration Layer

### Benefits of Web Components

- Framework agnostic by nature
- Standard browser API
- Built-in encapsulation (Shadow DOM)
- Works with any framework

### Wrapping React in Web Component

```javascript
// react-mfe/src/web-component.js
import React from 'react';
import ReactDOM from 'react-dom/client';
import App from './App';

class ProductsWebComponent extends HTMLElement {
  connectedCallback() {
    const mountPoint = document.createElement('div');
    this.attachShadow({ mode: 'open' }).appendChild(mountPoint);

    // Get attributes as props
    const props = {
      user: this.getAttribute('user') ? JSON.parse(this.getAttribute('user')) : null,
      basePath: this.getAttribute('base-path') || '/products'
    };

    this.root = ReactDOM.createRoot(mountPoint);
    this.root.render(<App {...props} />);
  }

  disconnectedCallback() {
    if (this.root) {
      this.root.unmount();
    }
  }

  static get observedAttributes() {
    return ['user', 'base-path'];
  }

  attributeChangedCallback(name, oldValue, newValue) {
    // Handle prop updates
    if (this.root && oldValue !== newValue) {
      const props = {
        user: this.getAttribute('user') ? JSON.parse(this.getAttribute('user')) : null,
        basePath: this.getAttribute('base-path') || '/products'
      };
      this.root.render(<App {...props} />);
    }
  }
}

customElements.define('products-app', ProductsWebComponent);
```

### Using Web Component in Vue Shell

```vue
<template>
  <products-app
    :user="JSON.stringify(user)"
    :base-path="basePath"
  ></products-app>
</template>

<script setup>
import { ref, onMounted } from 'vue';

const user = ref({ id: 1, name: 'John' });
const basePath = ref('/products');

onMounted(() => {
  // Load the web component script
  const script = document.createElement('script');
  script.src = 'http://localhost:3001/products-wc.js';
  document.head.appendChild(script);
});
</script>
```

## Handling Framework-Specific Challenges

### React 18+ Concurrent Features

```javascript
// Use createRoot for React 18+
import { createRoot } from 'react-dom/client';

const root = createRoot(container);
root.render(<App />);

// Cleanup
root.unmount();
```

### Angular Zone.js Conflicts

```typescript
// Multiple Angular apps need zone.js coordination
// Option 1: Load zone.js once in shell
// Option 2: Use zone-less Angular (Angular 14+)

// In angular.json
{
  "projects": {
    "checkout-mfe": {
      "architect": {
        "build": {
          "options": {
            "polyfills": [] // Don't bundle zone.js
          }
        }
      }
    }
  }
}
```

### CSS Isolation Strategies

```javascript
// Option 1: CSS Modules
import styles from './App.module.css';

// Option 2: CSS-in-JS
import styled from 'styled-components';

// Option 3: Scoped styles with prefix
.products-mfe-button { /* ... */ }

// Option 4: Shadow DOM (Web Components)
```

## Testing Integration

### Testing React MFE Independently

```javascript
// React MFE test
import { render, screen } from '@testing-library/react';
import { mount } from './bootstrap';

test('mounts correctly', () => {
  const container = document.createElement('div');
  container.id = 'test-container';
  document.body.appendChild(container);

  mount('test-container', {
    user: { id: 1, name: 'Test User' }
  });

  expect(screen.getByText('Test User')).toBeInTheDocument();
});
```

### Testing Integration in Shell

```javascript
// Vue shell integration test
import { mount } from '@vue/test-utils';
import MicroFrontendContainer from './MicroFrontendContainer.vue';

test('loads React MFE', async () => {
  const wrapper = mount(MicroFrontendContainer, {
    props: {
      mfeName: 'products'
    }
  });

  await wrapper.vm.$nextTick();
  
  // Verify container is rendered
  expect(wrapper.find('#mfe-products-container').exists()).toBe(true);
});
```

---

**Next**: [05-module-federation.md](./05-module-federation.md) - Deep dive into Webpack Module Federation.

