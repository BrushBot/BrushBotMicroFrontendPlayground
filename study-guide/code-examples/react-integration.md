# React MFE Integration

## Complete React Products Micro Frontend

This guide shows how to create a React micro frontend that integrates with the Vue shell.

## Project Structure

```
react-products-mfe/
├── public/
│   └── index.html
├── src/
│   ├── index.js
│   ├── bootstrap.js
│   ├── App.jsx
│   ├── components/
│   │   ├── ProductList.jsx
│   │   ├── ProductCard.jsx
│   │   └── ProductDetail.jsx
│   └── styles/
│       └── App.css
├── webpack.config.js
├── package.json
└── README.md
```

## Setup

```bash
mkdir react-products-mfe
cd react-products-mfe
npm init -y
```

### package.json

```json
{
  "name": "react-products-mfe",
  "version": "2.0.0",
  "scripts": {
    "start": "webpack serve --mode development",
    "build": "webpack --mode production",
    "test": "jest"
  },
  "dependencies": {
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "react-router-dom": "^6.14.0"
  },
  "devDependencies": {
    "@babel/core": "^7.22.0",
    "@babel/preset-env": "^7.22.0",
    "@babel/preset-react": "^7.22.0",
    "babel-loader": "^9.1.2",
    "css-loader": "^6.8.0",
    "html-webpack-plugin": "^5.5.0",
    "style-loader": "^3.3.0",
    "webpack": "^5.88.0",
    "webpack-cli": "^5.1.0",
    "webpack-dev-server": "^4.15.0"
  }
}
```

### webpack.config.js

```javascript
const path = require('path');
const HtmlWebpackPlugin = require('html-webpack-plugin');
const { ModuleFederationPlugin } = require('webpack').container;
const deps = require('./package.json').dependencies;

module.exports = {
  entry: './src/index.js',
  mode: 'development',
  
  devServer: {
    port: 3001,
    historyApiFallback: true,
    hot: true,
    headers: {
      'Access-Control-Allow-Origin': '*'
    }
  },
  
  output: {
    path: path.resolve(__dirname, 'dist'),
    filename: '[name].[contenthash].js',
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
            presets: [
              '@babel/preset-env',
              ['@babel/preset-react', { runtime: 'automatic' }]
            ]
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
      template: './public/index.html',
      title: 'Products MFE'
    }),
    new ModuleFederationPlugin({
      name: 'products',
      filename: 'remoteEntry.js',
      exposes: {
        './App': './src/bootstrap',
        './ProductList': './src/components/ProductList',
        './ProductCard': './src/components/ProductCard'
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
          singleton: false,
          requiredVersion: deps['react-router-dom']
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
  <title>Products MFE - Standalone</title>
</head>
<body>
  <div id="root"></div>
  <script>
    // Flag to indicate standalone mode
    window.__STANDALONE_MODE__ = true;
  </script>
</body>
</html>
```

### src/index.js

```javascript
// Async boundary for Module Federation
// This file is synchronous and just imports bootstrap
import('./bootstrap');
```

### src/bootstrap.js

```javascript
import React from 'react';
import ReactDOM from 'react-dom/client';
import { BrowserRouter } from 'react-router-dom';
import App from './App';
import './styles/App.css';

let root = null;

/**
 * Mount function called by shell
 */
export function mount(containerId, props = {}) {
  console.log('🔧 Mounting Products MFE', { containerId, props });
  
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
          token={props.token}
          onNavigate={props.navigate}
          eventBus={props.eventBus}
        />
      </BrowserRouter>
    </React.StrictMode>
  );

  console.log('✅ Products MFE mounted');

  return {
    update(newProps) {
      console.log('🔄 Updating Products MFE props', newProps);
      // Handle prop updates without full remount
      root.render(
        <React.StrictMode>
          <BrowserRouter basename={newProps.basePath || '/products'}>
            <App
              user={newProps.user}
              token={newProps.token}
              onNavigate={newProps.navigate}
              eventBus={newProps.eventBus}
            />
          </BrowserRouter>
        </React.StrictMode>
      );
    }
  };
}

/**
 * Unmount function called by shell
 */
export function unmount(containerId) {
  console.log('🔧 Unmounting Products MFE');
  
  if (root) {
    root.unmount();
    root = null;
  }

  // Additional cleanup
  const container = document.getElementById(containerId);
  if (container) {
    container.innerHTML = '';
  }
  
  console.log('✅ Products MFE unmounted');
}

/**
 * For standalone development
 */
if (window.__STANDALONE_MODE__) {
  console.log('🚀 Running in standalone mode');
  mount('root', {
    basePath: '/products',
    user: { id: 1, name: 'Dev User' },
    onNavigate: (path) => console.log('Navigate:', path),
    eventBus: {
      emit: (event, data) => console.log('Event:', event, data),
      on: (event, handler) => console.log('Subscribe:', event),
      off: (event, handler) => console.log('Unsubscribe:', event)
    }
  });
}
```

### src/App.jsx

```javascript
import { useEffect, useState } from 'react';
import { Routes, Route, useNavigate } from 'react-router-dom';
import ProductList from './components/ProductList';
import ProductDetail from './components/ProductDetail';

function App({ user, token, onNavigate, eventBus }) {
  const navigate = useNavigate();
  const [currentUser, setCurrentUser] = useState(user);

  useEffect(() => {
    console.log('🎨 Products App mounted', { user, token });
    
    if (!eventBus) return;

    // Listen for auth changes from shell
    const unsubscribeLogin = eventBus.on('auth:login', (data) => {
      console.log('🔐 Auth login event received', data);
      setCurrentUser(data.user);
    });

    const unsubscribeLogout = eventBus.on('auth:logout', () => {
      console.log('🔐 Auth logout event received');
      setCurrentUser(null);
    });

    // Listen for route changes from shell
    const unsubscribeRoute = eventBus.on('route:change', (data) => {
      console.log('📍 Route change event received', data);
      const newPath = data.path.replace('/products', '');
      navigate(newPath || '/');
    });

    return () => {
      unsubscribeLogin?.();
      unsubscribeLogout?.();
      unsubscribeRoute?.();
    };
  }, [eventBus, navigate]);

  // Custom navigation that notifies shell
  const handleNavigate = (path) => {
    if (path.startsWith('/products')) {
      // Internal route
      const relativePath = path.replace('/products', '');
      navigate(relativePath || '/');
    } else {
      // External route - use shell navigation
      console.log('🔗 External navigation:', path);
      onNavigate?.(path);
    }
  };

  const handleAddToCart = (product) => {
    console.log('🛒 Adding to cart:', product);
    eventBus?.emit('cart:add', { product });
  };

  return (
    <div className="products-app">
      <div className="products-header">
        <h1>Products (React MFE)</h1>
        {currentUser && (
          <p className="user-greeting">Welcome, {currentUser.name}! 👋</p>
        )}
      </div>
      
      <Routes>
        <Route 
          path="/" 
          element={
            <ProductList 
              onNavigate={handleNavigate}
              onAddToCart={handleAddToCart}
              user={currentUser}
            />
          } 
        />
        <Route 
          path="/:id" 
          element={
            <ProductDetail 
              onNavigate={handleNavigate}
              onAddToCart={handleAddToCart}
              user={currentUser}
            />
          } 
        />
      </Routes>
    </div>
  );
}

export default App;
```

### src/components/ProductList.jsx

```javascript
import { useState, useEffect } from 'react';
import ProductCard from './ProductCard';

const mockProducts = [
  {
    id: 1,
    name: 'Laptop Pro',
    price: 1299.99,
    category: 'Electronics',
    image: '💻'
  },
  {
    id: 2,
    name: 'Wireless Mouse',
    price: 29.99,
    category: 'Electronics',
    image: '🖱️'
  },
  {
    id: 3,
    name: 'Mechanical Keyboard',
    price: 129.99,
    category: 'Electronics',
    image: '⌨️'
  },
  {
    id: 4,
    name: 'USB-C Cable',
    price: 19.99,
    category: 'Accessories',
    image: '🔌'
  },
  {
    id: 5,
    name: 'Headphones',
    price: 199.99,
    category: 'Electronics',
    image: '🎧'
  },
  {
    id: 6,
    name: 'Phone Case',
    price: 24.99,
    category: 'Accessories',
    image: '📱'
  }
];

function ProductList({ onNavigate, onAddToCart, user }) {
  const [products, setProducts] = useState([]);
  const [filter, setFilter] = useState('All');
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    // Simulate API call
    setTimeout(() => {
      setProducts(mockProducts);
      setLoading(false);
    }, 500);
  }, []);

  const categories = ['All', ...new Set(mockProducts.map(p => p.category))];

  const filteredProducts = filter === 'All'
    ? products
    : products.filter(p => p.category === filter);

  if (loading) {
    return (
      <div className="loading-container">
        <div className="spinner"></div>
        <p>Loading products...</p>
      </div>
    );
  }

  return (
    <div className="product-list">
      <div className="filters">
        <h2>Categories</h2>
        <div className="filter-buttons">
          {categories.map(category => (
            <button
              key={category}
              className={`filter-btn ${filter === category ? 'active' : ''}`}
              onClick={() => setFilter(category)}
            >
              {category}
            </button>
          ))}
        </div>
      </div>

      <div className="products-grid">
        {filteredProducts.map(product => (
          <ProductCard
            key={product.id}
            product={product}
            onAddToCart={onAddToCart}
            onViewDetails={() => onNavigate(`/products/${product.id}`)}
          />
        ))}
      </div>

      {filteredProducts.length === 0 && (
        <div className="no-products">
          <p>No products found in this category.</p>
        </div>
      )}
    </div>
  );
}

export default ProductList;
```

### src/components/ProductCard.jsx

```javascript
import { useState } from 'react';

function ProductCard({ product, onAddToCart, onViewDetails }) {
  const [adding, setAdding] = useState(false);

  const handleAddToCart = async () => {
    setAdding(true);
    onAddToCart(product);
    
    // Simulate async operation
    await new Promise(resolve => setTimeout(resolve, 500));
    setAdding(false);
  };

  return (
    <div className="product-card">
      <div className="product-image">{product.image}</div>
      
      <div className="product-info">
        <h3 className="product-name">{product.name}</h3>
        <p className="product-category">{product.category}</p>
        <p className="product-price">${product.price.toFixed(2)}</p>
      </div>
      
      <div className="product-actions">
        <button 
          className="btn btn-primary"
          onClick={handleAddToCart}
          disabled={adding}
        >
          {adding ? '⏳ Adding...' : '🛒 Add to Cart'}
        </button>
        
        <button 
          className="btn btn-secondary"
          onClick={onViewDetails}
        >
          📄 Details
        </button>
      </div>
    </div>
  );
}

export default ProductCard;
```

### src/components/ProductDetail.jsx

```javascript
import { useState, useEffect } from 'react';
import { useParams } from 'react-router-dom';

function ProductDetail({ onNavigate, onAddToCart, user }) {
  const { id } = useParams();
  const [product, setProduct] = useState(null);
  const [loading, setLoading] = useState(true);
  const [quantity, setQuantity] = useState(1);

  useEffect(() => {
    // Simulate API call
    setTimeout(() => {
      // Mock product detail
      setProduct({
        id: parseInt(id),
        name: 'Laptop Pro',
        price: 1299.99,
        category: 'Electronics',
        image: '💻',
        description: 'High-performance laptop for professionals',
        specs: [
          '16GB RAM',
          '512GB SSD',
          '15.6" Display',
          'Intel i7 Processor'
        ],
        inStock: true
      });
      setLoading(false);
    }, 300);
  }, [id]);

  const handleAddToCart = () => {
    onAddToCart({
      ...product,
      quantity
    });
    alert(`Added ${quantity}x ${product.name} to cart!`);
  };

  if (loading) {
    return (
      <div className="loading-container">
        <div className="spinner"></div>
        <p>Loading product details...</p>
      </div>
    );
  }

  if (!product) {
    return (
      <div className="error-container">
        <h2>Product not found</h2>
        <button onClick={() => onNavigate('/products')}>
          Back to Products
        </button>
      </div>
    );
  }

  return (
    <div className="product-detail">
      <button 
        className="btn-back"
        onClick={() => onNavigate('/products')}
      >
        ← Back to Products
      </button>

      <div className="detail-container">
        <div className="detail-image">
          <div className="large-image">{product.image}</div>
        </div>

        <div className="detail-info">
          <h1>{product.name}</h1>
          <p className="category">{product.category}</p>
          <p className="price">${product.price.toFixed(2)}</p>
          
          <div className="description">
            <h3>Description</h3>
            <p>{product.description}</p>
          </div>

          <div className="specs">
            <h3>Specifications</h3>
            <ul>
              {product.specs.map((spec, index) => (
                <li key={index}>{spec}</li>
              ))}
            </ul>
          </div>

          <div className="purchase-section">
            <div className="quantity-selector">
              <label>Quantity:</label>
              <input
                type="number"
                min="1"
                max="10"
                value={quantity}
                onChange={(e) => setQuantity(parseInt(e.target.value))}
              />
            </div>

            <button
              className="btn btn-primary btn-large"
              onClick={handleAddToCart}
              disabled={!product.inStock}
            >
              {product.inStock ? '🛒 Add to Cart' : '❌ Out of Stock'}
            </button>
          </div>

          {user && (
            <p className="user-note">
              Logged in as {user.name}
            </p>
          )}
        </div>
      </div>
    </div>
  );
}

export default ProductDetail;
```

### src/styles/App.css

```css
.products-app {
  max-width: 1200px;
  margin: 0 auto;
  padding: 2rem 1rem;
}

.products-header {
  margin-bottom: 2rem;
  text-align: center;
}

.products-header h1 {
  color: #2c3e50;
  margin-bottom: 0.5rem;
}

.user-greeting {
  color: #666;
  font-size: 1.1rem;
}

/* Product List */
.product-list {
  display: flex;
  flex-direction: column;
  gap: 2rem;
}

.filters {
  background: white;
  padding: 1.5rem;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0,0,0,0.1);
}

.filters h2 {
  margin-bottom: 1rem;
  font-size: 1.25rem;
}

.filter-buttons {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
}

.filter-btn {
  padding: 0.5rem 1rem;
  border: 2px solid #e0e0e0;
  background: white;
  border-radius: 4px;
  cursor: pointer;
  transition: all 0.2s;
}

.filter-btn:hover {
  border-color: #42b983;
}

.filter-btn.active {
  background: #42b983;
  color: white;
  border-color: #42b983;
}

.products-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
  gap: 1.5rem;
}

/* Product Card */
.product-card {
  background: white;
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.1);
  overflow: hidden;
  transition: transform 0.2s, box-shadow 0.2s;
}

.product-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 4px 16px rgba(0,0,0,0.15);
}

.product-image {
  font-size: 4rem;
  text-align: center;
  padding: 2rem;
  background: #f5f5f5;
}

.product-info {
  padding: 1rem;
}

.product-name {
  margin: 0 0 0.5rem 0;
  font-size: 1.1rem;
  color: #2c3e50;
}

.product-category {
  margin: 0 0 0.5rem 0;
  color: #666;
  font-size: 0.9rem;
}

.product-price {
  margin: 0;
  font-size: 1.25rem;
  font-weight: bold;
  color: #42b983;
}

.product-actions {
  padding: 1rem;
  display: flex;
  gap: 0.5rem;
}

/* Product Detail */
.product-detail {
  background: white;
  border-radius: 8px;
  padding: 2rem;
  box-shadow: 0 2px 8px rgba(0,0,0,0.1);
}

.btn-back {
  background: #f0f0f0;
  border: none;
  padding: 0.5rem 1rem;
  border-radius: 4px;
  cursor: pointer;
  margin-bottom: 2rem;
}

.btn-back:hover {
  background: #e0e0e0;
}

.detail-container {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 2rem;
}

.detail-image {
  display: flex;
  align-items: center;
  justify-content: center;
  background: #f5f5f5;
  border-radius: 8px;
  padding: 2rem;
}

.large-image {
  font-size: 10rem;
}

.detail-info h1 {
  margin: 0 0 0.5rem 0;
  color: #2c3e50;
}

.detail-info .category {
  color: #666;
  margin-bottom: 1rem;
}

.detail-info .price {
  font-size: 2rem;
  font-weight: bold;
  color: #42b983;
  margin-bottom: 1.5rem;
}

.description,
.specs {
  margin-bottom: 1.5rem;
}

.description h3,
.specs h3 {
  margin-bottom: 0.5rem;
}

.specs ul {
  list-style-position: inside;
  line-height: 1.8;
}

.purchase-section {
  margin-top: 2rem;
}

.quantity-selector {
  display: flex;
  align-items: center;
  gap: 1rem;
  margin-bottom: 1rem;
}

.quantity-selector input {
  width: 80px;
  padding: 0.5rem;
  border: 2px solid #e0e0e0;
  border-radius: 4px;
  font-size: 1rem;
}

.user-note {
  margin-top: 1rem;
  color: #666;
  font-style: italic;
}

/* Buttons */
.btn {
  border: none;
  padding: 0.75rem 1rem;
  border-radius: 4px;
  cursor: pointer;
  font-size: 0.9rem;
  transition: all 0.2s;
  flex: 1;
}

.btn-primary {
  background: #42b983;
  color: white;
}

.btn-primary:hover:not(:disabled) {
  background: #35a372;
}

.btn-secondary {
  background: #f0f0f0;
  color: #2c3e50;
}

.btn-secondary:hover {
  background: #e0e0e0;
}

.btn-large {
  width: 100%;
  padding: 1rem;
  font-size: 1.1rem;
}

.btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

/* Loading & Error */
.loading-container,
.error-container,
.no-products {
  text-align: center;
  padding: 3rem;
  background: white;
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.1);
}

.spinner {
  width: 50px;
  height: 50px;
  border: 4px solid #f3f3f3;
  border-top: 4px solid #42b983;
  border-radius: 50%;
  animation: spin 1s linear infinite;
  margin: 0 auto 1rem;
}

@keyframes spin {
  0% { transform: rotate(0deg); }
  100% { transform: rotate(360deg); }
}

/* Responsive */
@media (max-width: 768px) {
  .products-grid {
    grid-template-columns: 1fr;
  }
  
  .detail-container {
    grid-template-columns: 1fr;
  }
  
  .large-image {
    font-size: 6rem;
  }
}
```

## Running the React MFE

```bash
# Install dependencies
npm install

# Start development server (standalone mode)
npm start

# Build for production
npm run build
```

The Products MFE will be available at:
- Standalone: `http://localhost:3001`
- Remote entry: `http://localhost:3001/remoteEntry.js`

## Testing Integration with Shell

1. Start the React MFE: `npm start`
2. Start the Vue shell (in separate terminal)
3. Navigate to `http://localhost:3000/products`
4. The Vue shell should load and mount the React Products MFE

## Key Integration Points

- **mount()**: Called by shell to initialize React app
- **unmount()**: Called by shell to cleanup
- **Props from Shell**: user, token, onNavigate, eventBus
- **Event Communication**: Listen for auth:login, auth:logout, route:change
- **Navigation**: Internal React Router + external shell navigation

