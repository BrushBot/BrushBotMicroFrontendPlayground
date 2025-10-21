# Module Federation

## Overview

Webpack Module Federation is a game-changing feature (introduced in Webpack 5) that enables JavaScript applications to dynamically load code from another application at runtime. It's one of the most powerful tools for implementing micro frontends.

## Core Concepts

### What is Module Federation?

Module Federation allows a JavaScript application to dynamically run code from another bundle/build, enabling:

- **Code Sharing**: Share dependencies between applications
- **Runtime Integration**: Load modules at runtime, not build time
- **Independent Deployments**: Each app can be deployed independently
- **Version Management**: Intelligent handling of dependency versions

### Key Terminology

- **Host**: The application that loads remote modules (your Vue shell)
- **Remote**: The application that exposes modules (React/Angular MFEs)
- **Shared Dependencies**: Libraries shared between host and remotes
- **Exposes**: Modules that a remote makes available
- **Remotes**: External modules that a host consumes
- **Singleton**: Only one version of a dependency can exist

## Architecture

```
┌─────────────────────────────────────────────┐
│         Vue Shell (Host)                     │
│  ┌────────────────────────────────────────┐ │
│  │  Module Federation Plugin               │ │
│  │  - remotes: [products, checkout]        │ │
│  │  - shared: [vue, react]                 │ │
│  └────────────────────────────────────────┘ │
│         ↓ loads remotes ↓                    │
└─────────────────────────────────────────────┘
           ↓                    ↓
    ┌──────────┐         ┌──────────┐
    │ Products │         │ Checkout │
    │ (Remote) │         │ (Remote) │
    │  React   │         │  Angular │
    └──────────┘         └──────────┘
```

## Configuration

### Vue Shell (Host) Configuration

```javascript
// vue-shell/webpack.config.js
const ModuleFederationPlugin = require('webpack/lib/container/ModuleFederationPlugin');
const { VueLoaderPlugin } = require('vue-loader');

module.exports = {
  mode: 'development',
  devServer: {
    port: 3000,
    historyApiFallback: true
  },
  output: {
    publicPath: 'http://localhost:3000/'
  },
  resolve: {
    extensions: ['.js', '.vue', '.json']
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
          loader: 'babel-loader'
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
    new ModuleFederationPlugin({
      name: 'shell',
      // Define remote modules to load
      remotes: {
        products: 'products@http://localhost:3001/remoteEntry.js',
        checkout: 'checkout@http://localhost:3002/remoteEntry.js'
      },
      // Share dependencies with remotes
      shared: {
        vue: {
          singleton: true,
          requiredVersion: '^3.0.0',
          eager: false
        },
        'vue-router': {
          singleton: true,
          requiredVersion: '^4.0.0',
          eager: false
        },
        pinia: {
          singleton: true,
          requiredVersion: '^2.0.0',
          eager: false
        }
      }
    })
  ]
};
```

### React Remote Configuration

```javascript
// react-products-mfe/webpack.config.js
const ModuleFederationPlugin = require('webpack/lib/container/ModuleFederationPlugin');
const HtmlWebpackPlugin = require('html-webpack-plugin');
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
    uniqueName: 'products',
    clean: true
  },
  resolve: {
    extensions: ['.js', '.jsx', '.json']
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
    new HtmlWebpackPlugin({
      template: './public/index.html'
    }),
    new ModuleFederationPlugin({
      name: 'products',
      filename: 'remoteEntry.js',
      // Expose modules for consumption
      exposes: {
        './App': './src/bootstrap',
        './ProductList': './src/components/ProductList',
        './ProductDetail': './src/components/ProductDetail'
      },
      // Share dependencies with host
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
          singleton: false, // Can have multiple instances
          requiredVersion: deps['react-router-dom']
        }
      }
    })
  ]
};
```

### Angular Remote Configuration

```javascript
// angular-checkout-mfe/webpack.config.js
const ModuleFederationPlugin = require('webpack/lib/container/ModuleFederationPlugin');
const path = require('path');

module.exports = {
  output: {
    uniqueName: 'checkout',
    publicPath: 'http://localhost:3002/'
  },
  optimization: {
    runtimeChunk: false,
    minimize: false
  },
  resolve: {
    extensions: ['.ts', '.js']
  },
  plugins: [
    new ModuleFederationPlugin({
      name: 'checkout',
      filename: 'remoteEntry.js',
      exposes: {
        './App': './src/main.ts',
        './CheckoutService': './src/app/services/checkout.service.ts'
      },
      shared: {
        '@angular/core': {
          singleton: true,
          strictVersion: true,
          requiredVersion: 'auto',
          eager: false
        },
        '@angular/common': {
          singleton: true,
          strictVersion: true,
          requiredVersion: 'auto',
          eager: false
        },
        '@angular/router': {
          singleton: true,
          strictVersion: true,
          requiredVersion: 'auto',
          eager: false
        },
        '@angular/platform-browser': {
          singleton: true,
          strictVersion: true,
          requiredVersion: 'auto',
          eager: false
        },
        '@angular/platform-browser-dynamic': {
          singleton: true,
          strictVersion: true,
          requiredVersion: 'auto',
          eager: false
        }
      }
    })
  ]
};
```

## Shared Dependencies

### Configuration Options

```javascript
shared: {
  'library-name': {
    // Only one version across all MFEs
    singleton: true,
    
    // Fail if version requirements aren't met
    strictVersion: false,
    
    // Required semver range
    requiredVersion: '^3.0.0',
    
    // Load shared lib immediately (not lazy)
    eager: false,
    
    // Use package.json version automatically
    requiredVersion: 'auto',
    
    // Version from this package will be shared
    version: '3.2.0',
    
    // Share both scope and key
    shareKey: 'library-name',
    shareScope: 'default',
    
    // Import this shared module
    import: 'library-name'
  }
}
```

### Common Sharing Strategies

#### Strategy 1: Singleton Libraries (Recommended)

```javascript
// Use for libraries that must have single instance
shared: {
  react: { singleton: true, eager: false },
  'react-dom': { singleton: true, eager: false },
  vue: { singleton: true, eager: false },
  '@angular/core': { singleton: true, strictVersion: true }
}
```

**Why**: Prevents multiple versions causing conflicts (e.g., React context)

#### Strategy 2: Version Ranges

```javascript
shared: {
  lodash: {
    singleton: false,
    requiredVersion: '^4.17.0' // Accept any 4.x
  }
}
```

**Why**: Flexibility for utility libraries

#### Strategy 3: Eager Loading

```javascript
shared: {
  vue: {
    singleton: true,
    eager: true // Load immediately with host
  }
}
```

**Why**: Critical dependencies needed at startup

### Fallback Behavior

If shared dependency not available:

```javascript
shared: {
  react: {
    singleton: true,
    eager: false,
    // If host doesn't provide, load from remote
    import: 'react'
  }
}
```

## Dynamic Remote Loading

### Loading Remotes at Runtime

```javascript
// Dynamic remote configuration
const loadRemoteModule = async (remoteName, exposedModule) => {
  // Construct remote URL
  const remoteUrl = await getRemoteUrl(remoteName);
  
  // Load the remote container
  await __webpack_init_sharing__('default');
  const container = await loadRemoteContainer(remoteUrl);
  await container.init(__webpack_share_scopes__.default);
  
  // Get the exposed module
  const factory = await container.get(exposedModule);
  const module = factory();
  
  return module;
};

// Usage
const ProductsApp = await loadRemoteModule('products', './App');
```

### Dynamic Remote URLs

```javascript
// Fetch remote configuration from API
const remoteConfig = await fetch('/api/micro-frontends').then(r => r.json());

// Configure remotes dynamically
const remotes = {};
remoteConfig.forEach(mfe => {
  remotes[mfe.name] = `${mfe.name}@${mfe.url}/remoteEntry.js`;
});
```

### Promise-Based Remotes

```javascript
// webpack.config.js
new ModuleFederationPlugin({
  name: 'shell',
  remotes: {
    // Static remote
    products: 'products@http://localhost:3001/remoteEntry.js',
    
    // Dynamic remote with promise
    checkout: `promise new Promise(resolve => {
      const remoteUrl = getRemoteUrl('checkout');
      const script = document.createElement('script');
      script.src = remoteUrl;
      script.onload = () => {
        resolve({
          get: (request) => window.checkout.get(request),
          init: (arg) => {
            try {
              return window.checkout.init(arg);
            } catch(e) {
              console.log('checkout already initialized');
            }
          }
        });
      };
      document.head.appendChild(script);
    })`
  }
});
```

## Advanced Patterns

### Bi-directional Sharing

Both host and remote can share modules:

```javascript
// Shell exposes shared components
new ModuleFederationPlugin({
  name: 'shell',
  exposes: {
    './Button': './src/components/Button.vue',
    './Modal': './src/components/Modal.vue'
  },
  remotes: {
    products: 'products@...'
  }
});

// Remote uses shell components
import Button from 'shell/Button';
```

### Multiple Hosts

Remote can be consumed by multiple hosts:

```javascript
// Products MFE can be loaded by:
// - Vue shell
// - React admin panel
// - Mobile wrapper

new ModuleFederationPlugin({
  name: 'products',
  filename: 'remoteEntry.js',
  exposes: {
    './App': './src/bootstrap'
  },
  // Works with any host
});
```

### Federated Types (TypeScript)

```typescript
// Generate types for remotes
// @module-federation/typescript plugin

// In shell, import with types
import type { ProductsAppType } from 'products/App';

const ProductsApp = await import('products/App') as ProductsAppType;
```

## Performance Optimization

### Code Splitting with Module Federation

```javascript
// Lazy load remote modules
const ProductsApp = lazy(() => import('products/App'));

function App() {
  return (
    <Suspense fallback={<Loading />}>
      <ProductsApp />
    </Suspense>
  );
}
```

### Preloading Remotes

```javascript
// Preload likely-needed remotes
const preloadProducts = () => {
  const link = document.createElement('link');
  link.rel = 'preload';
  link.as = 'script';
  link.href = 'http://localhost:3001/remoteEntry.js';
  document.head.appendChild(link);
};

// Preload on user interaction
button.addEventListener('mouseenter', preloadProducts);
```

### Chunk Loading Optimization

```javascript
output: {
  chunkLoading: 'jsonp', // or 'import'
  chunkFormat: 'array',
  asyncChunks: true
}
```

## Troubleshooting

### Common Issues

#### 1. "Shared module is not available for eager consumption"

**Problem**: Trying to use shared module before it's initialized

**Solution**: Use async boundary

```javascript
// index.js - sync
import('./bootstrap'); // Load actual app async

// bootstrap.js - async
import React from 'react';
import ReactDOM from 'react-dom';
import App from './App';
```

#### 2. Multiple Instances of Singleton

**Problem**: Both host and remote bundle the same singleton

**Solution**: Ensure both mark as singleton and eager: false

```javascript
shared: {
  react: {
    singleton: true,
    eager: false // Important!
  }
}
```

#### 3. Version Mismatch

**Problem**: Host has React 17, Remote needs React 18

**Solution**: Use version ranges or strictVersion: false

```javascript
shared: {
  react: {
    singleton: true,
    requiredVersion: false, // Accept any version
    strictVersion: false
  }
}
```

#### 4. CORS Errors

**Problem**: Loading remote from different origin

**Solution**: Enable CORS on remote server

```javascript
devServer: {
  headers: {
    'Access-Control-Allow-Origin': '*'
  }
}
```

### Debugging

```javascript
// Enable Module Federation debug mode
new ModuleFederationPlugin({
  name: 'shell',
  remotes: { /* ... */ },
  shared: { /* ... */ },
  // Add debug output
  runtimePlugins: [require.resolve('./mf-debug-plugin.js')]
});
```

## Best Practices

1. **Always use async boundaries** for shared dependencies
2. **Mark framework libraries as singletons** (React, Vue, Angular core)
3. **Use `eager: false`** for lazy-loaded dependencies
4. **Version carefully**: Use semver ranges appropriately
5. **Test integration**: Ensure shared versions are compatible
6. **Monitor bundle sizes**: Check what's being shared vs duplicated
7. **Document exposed modules**: Clear contract for consumers
8. **Handle loading failures**: Graceful degradation
9. **Use publicPath correctly**: Especially for production
10. **Consider network latency**: Loading remotes has cost

## Module Federation vs. Other Approaches

| Feature | Module Federation | iframes | Web Components |
|---------|------------------|---------|----------------|
| Code Sharing | ✅ Intelligent | ❌ None | ⚠️ Manual |
| Performance | ✅ Optimized | ⚠️ Overhead | ✅ Good |
| Type Safety | ✅ Possible | ❌ No | ⚠️ Limited |
| Learning Curve | ⚠️ Moderate | ✅ Easy | ⚠️ Moderate |
| Browser Support | ✅ Modern | ✅ Universal | ⚠️ Polyfills |
| Framework Integration | ✅ Excellent | ⚠️ Isolated | ✅ Agnostic |

---

**Next**: [06-communication-patterns.md](./06-communication-patterns.md) - Learn how micro frontends communicate with each other.

