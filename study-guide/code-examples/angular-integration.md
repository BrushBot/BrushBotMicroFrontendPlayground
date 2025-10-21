# Angular MFE Integration

## Complete Angular Checkout Micro Frontend

This guide shows how to create an Angular micro frontend that integrates with the Vue shell.

## Project Structure

```
angular-checkout-mfe/
├── src/
│   ├── app/
│   │   ├── app.module.ts
│   │   ├── app.component.ts
│   │   ├── app.component.html
│   │   ├── app.component.css
│   │   ├── components/
│   │   │   ├── cart-summary/
│   │   │   ├── checkout-form/
│   │   │   └── order-confirmation/
│   │   └── services/
│   │       └── shell.service.ts
│   ├── main.ts
│   └── index.html
├── webpack.config.js
├── angular.json
├── tsconfig.json
├── package.json
└── README.md
```

## Setup

```bash
# Install Angular CLI globally
npm install -g @angular/cli

# Create new Angular project (skip for manual setup)
ng new angular-checkout-mfe --routing --style=css

# Or manual setup
mkdir angular-checkout-mfe
cd angular-checkout-mfe
npm init -y
```

### package.json

```json
{
  "name": "angular-checkout-mfe",
  "version": "1.0.0",
  "scripts": {
    "start": "webpack serve --mode development",
    "build": "webpack --mode production",
    "test": "ng test"
  },
  "dependencies": {
    "@angular/animations": "^16.0.0",
    "@angular/common": "^16.0.0",
    "@angular/compiler": "^16.0.0",
    "@angular/core": "^16.0.0",
    "@angular/forms": "^16.0.0",
    "@angular/platform-browser": "^16.0.0",
    "@angular/platform-browser-dynamic": "^16.0.0",
    "@angular/router": "^16.0.0",
    "rxjs": "^7.8.0",
    "tslib": "^2.5.0",
    "zone.js": "^0.13.0"
  },
  "devDependencies": {
    "@angular-devkit/build-angular": "^16.0.0",
    "@angular/cli": "^16.0.0",
    "@angular/compiler-cli": "^16.0.0",
    "@types/node": "^20.0.0",
    "typescript": "~5.0.0",
    "webpack": "^5.88.0",
    "webpack-cli": "^5.1.0",
    "webpack-dev-server": "^4.15.0"
  }
}
```

### webpack.config.js

```javascript
const path = require('path');
const { ModuleFederationPlugin } = require('webpack').container;

module.exports = {
  entry: './src/main.ts',
  mode: 'development',
  
  devServer: {
    port: 3002,
    historyApiFallback: true,
    hot: false, // Disable HMR for Angular
    headers: {
      'Access-Control-Allow-Origin': '*'
    }
  },
  
  output: {
    path: path.resolve(__dirname, 'dist'),
    filename: '[name].[contenthash].js',
    publicPath: 'http://localhost:3002/',
    uniqueName: 'checkout',
    clean: true
  },
  
  resolve: {
    extensions: ['.ts', '.js']
  },
  
  optimization: {
    runtimeChunk: false,
    minimize: false
  },
  
  module: {
    rules: [
      {
        test: /\.ts$/,
        use: [
          {
            loader: 'ts-loader',
            options: {
              transpileOnly: true
            }
          }
        ],
        exclude: /node_modules/
      },
      {
        test: /\.html$/,
        use: 'html-loader'
      },
      {
        test: /\.css$/,
        use: ['style-loader', 'css-loader']
      }
    ]
  },
  
  plugins: [
    new ModuleFederationPlugin({
      name: 'checkout',
      filename: 'remoteEntry.js',
      exposes: {
        './App': './src/main.ts'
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

### tsconfig.json

```json
{
  "compileOnSave": false,
  "compilerOptions": {
    "baseUrl": "./",
    "outDir": "./dist/out-tsc",
    "forceConsistentCasingInFileNames": true,
    "strict": true,
    "noImplicitOverride": true,
    "noPropertyAccessFromIndexSignature": true,
    "noImplicitReturns": true,
    "noFallthroughCasesInSwitch": true,
    "sourceMap": true,
    "declaration": false,
    "downlevelIteration": true,
    "experimentalDecorators": true,
    "moduleResolution": "node",
    "importHelpers": true,
    "target": "ES2022",
    "module": "ES2022",
    "useDefineForClassFields": false,
    "lib": ["ES2022", "dom"]
  },
  "angularCompilerOptions": {
    "enableI18nLegacyMessageIdFormat": false,
    "strictInjectionParameters": true,
    "strictInputAccessModifiers": true,
    "strictTemplates": true
  }
}
```

## Source Files

### src/main.ts

```typescript
import { platformBrowserDynamic } from '@angular/platform-browser-dynamic';
import { AppModule } from './app/app.module';
import { ApplicationRef } from '@angular/core';

let appRef: ApplicationRef | null = null;

/**
 * Mount function called by shell
 */
export async function mount(containerId: string, props: any = {}) {
  console.log('🔧 Mounting Checkout MFE', { containerId, props });
  
  const container = document.getElementById(containerId);
  
  if (!container) {
    throw new Error(`Container #${containerId} not found`);
  }

  // Create app element
  const appRoot = document.createElement('app-root');
  container.appendChild(appRoot);

  // Provide props through global object (Angular can access via injection)
  (window as any).__SHELL_PROPS__ = props;
  (window as any).__SHELL_MODE__ = true;

  try {
    // Bootstrap Angular
    const moduleRef = await platformBrowserDynamic().bootstrapModule(AppModule);
    appRef = moduleRef.injector.get(ApplicationRef);
    
    console.log('✅ Checkout MFE mounted');
  } catch (error) {
    console.error('❌ Failed to mount Checkout MFE:', error);
    throw error;
  }

  return {
    update(newProps: any) {
      console.log('🔄 Updating Checkout MFE props', newProps);
      // Update global props
      (window as any).__SHELL_PROPS__ = newProps;
      // Emit event that Angular app subscribes to
      window.dispatchEvent(
        new CustomEvent('shell:props:update', { detail: newProps })
      );
    }
  };
}

/**
 * Unmount function called by shell
 */
export async function unmount(containerId: string) {
  console.log('🔧 Unmounting Checkout MFE');
  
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
  delete (window as any).__SHELL_MODE__;
  
  console.log('✅ Checkout MFE unmounted');
}

/**
 * For standalone development
 */
if (!(window as any).__SHELL_MODE__) {
  console.log('🚀 Running in standalone mode');
  
  (window as any).__SHELL_PROPS__ = {
    basePath: '/checkout',
    user: { id: 1, name: 'Dev User' },
    token: 'dev-token',
    navigate: (path: string) => console.log('Navigate:', path),
    eventBus: {
      emit: (event: string, data: any) => console.log('Event:', event, data),
      on: (event: string, handler: Function) => console.log('Subscribe:', event),
      off: (event: string, handler: Function) => console.log('Unsubscribe:', event)
    }
  };
  
  mount('root', (window as any).__SHELL_PROPS__);
}
```

### src/index.html

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Checkout MFE - Standalone</title>
  <style>
    body {
      margin: 0;
      font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
    }
  </style>
</head>
<body>
  <div id="root"></div>
</body>
</html>
```

### src/app/app.module.ts

```typescript
import { NgModule, APP_INITIALIZER } from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';
import { RouterModule, Routes } from '@angular/router';
import { FormsModule, ReactiveFormsModule } from '@angular/forms';

import { AppComponent } from './app.component';
import { CartSummaryComponent } from './components/cart-summary/cart-summary.component';
import { CheckoutFormComponent } from './components/checkout-form/checkout-form.component';
import { OrderConfirmationComponent } from './components/order-confirmation/order-confirmation.component';
import { ShellService } from './services/shell.service';

const routes: Routes = [
  { path: '', component: CartSummaryComponent },
  { path: 'form', component: CheckoutFormComponent },
  { path: 'confirmation', component: OrderConfirmationComponent }
];

function initializeApp(shellService: ShellService) {
  return () => shellService.initialize();
}

@NgModule({
  declarations: [
    AppComponent,
    CartSummaryComponent,
    CheckoutFormComponent,
    OrderConfirmationComponent
  ],
  imports: [
    BrowserModule,
    FormsModule,
    ReactiveFormsModule,
    RouterModule.forRoot(routes, { useHash: false })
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

### src/app/services/shell.service.ts

```typescript
import { Injectable } from '@angular/core';
import { Router } from '@angular/router';
import { BehaviorSubject, fromEvent } from 'rxjs';

interface ShellProps {
  basePath?: string;
  user?: any;
  token?: string;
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
    console.log('🔧 Initializing Shell Service');
    
    // Load initial props from global
    const initialProps = (window as any).__SHELL_PROPS__ || {};
    this.propsSubject.next(initialProps);

    // Listen for prop updates
    fromEvent(window, 'shell:props:update').subscribe((event: any) => {
      console.log('📥 Props update received', event.detail);
      this.propsSubject.next(event.detail);
    });

    // Listen for shell events
    if (initialProps.eventBus) {
      // Auth events
      initialProps.eventBus.on('auth:login', (data: any) => {
        console.log('🔐 Auth login event received', data);
        this.propsSubject.next({
          ...this.propsSubject.value,
          user: data.user,
          token: data.token
        });
      });

      initialProps.eventBus.on('auth:logout', () => {
        console.log('🔐 Auth logout event received');
        this.propsSubject.next({
          ...this.propsSubject.value,
          user: null,
          token: null
        });
      });

      // Route events
      initialProps.eventBus.on('route:change', (data: any) => {
        console.log('📍 Route change event received', data);
        const newPath = data.path.replace('/checkout', '');
        this.router.navigateByUrl(newPath || '/');
      });
    }
    
    console.log('✅ Shell Service initialized');
  }

  getProps(): ShellProps {
    return this.propsSubject.value;
  }

  navigate(path: string) {
    const props = this.propsSubject.value;
    
    if (path.startsWith('/checkout')) {
      // Internal navigation
      const relativePath = path.replace('/checkout', '');
      this.router.navigateByUrl(relativePath || '/');
    } else if (props.navigate) {
      // External navigation via shell
      console.log('🔗 External navigation:', path);
      props.navigate(path);
    } else {
      // Fallback
      window.location.href = path;
    }
  }

  emit(event: string, data: any) {
    const props = this.propsSubject.value;
    console.log('📤 Emitting event:', event, data);
    props.eventBus?.emit(event, data);
  }
}
```

### src/app/app.component.ts

```typescript
import { Component, OnInit } from '@angular/core';
import { ShellService } from './services/shell.service';

@Component({
  selector: 'app-root',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.css']
})
export class AppComponent implements OnInit {
  user: any = null;

  constructor(private shellService: ShellService) {}

  ngOnInit() {
    console.log('🎨 Checkout App mounted');
    
    this.shellService.props$.subscribe(props => {
      this.user = props.user;
      console.log('👤 User updated:', this.user);
    });
  }
}
```

### src/app/app.component.html

```html
<div class="checkout-app">
  <div class="checkout-header">
    <h1>Checkout (Angular MFE)</h1>
    <p class="user-info" *ngIf="user">
      Welcome, {{ user.name }}! 👋
    </p>
  </div>
  
  <div class="checkout-content">
    <router-outlet></router-outlet>
  </div>
</div>
```

### src/app/app.component.css

```css
.checkout-app {
  max-width: 1200px;
  margin: 0 auto;
  padding: 2rem 1rem;
}

.checkout-header {
  text-align: center;
  margin-bottom: 2rem;
}

.checkout-header h1 {
  color: #2c3e50;
  margin-bottom: 0.5rem;
}

.user-info {
  color: #666;
  font-size: 1.1rem;
}

.checkout-content {
  background: white;
  border-radius: 8px;
  padding: 2rem;
  box-shadow: 0 2px 8px rgba(0,0,0,0.1);
}
```

### src/app/components/cart-summary/cart-summary.component.ts

```typescript
import { Component, OnInit } from '@angular/core';
import { Router } from '@angular/router';
import { ShellService } from '../../services/shell.service';

interface CartItem {
  id: number;
  name: string;
  price: number;
  quantity: number;
  image: string;
}

@Component({
  selector: 'app-cart-summary',
  templateUrl: './cart-summary.component.html',
  styleUrls: ['./cart-summary.component.css']
})
export class CartSummaryComponent implements OnInit {
  items: CartItem[] = [
    {
      id: 1,
      name: 'Laptop Pro',
      price: 1299.99,
      quantity: 1,
      image: '💻'
    },
    {
      id: 2,
      name: 'Wireless Mouse',
      price: 29.99,
      quantity: 2,
      image: '🖱️'
    }
  ];

  constructor(
    private router: Router,
    private shellService: ShellService
  ) {}

  ngOnInit() {
    console.log('🛒 Cart Summary component loaded');
  }

  get subtotal(): number {
    return this.items.reduce((sum, item) => sum + (item.price * item.quantity), 0);
  }

  get tax(): number {
    return this.subtotal * 0.1; // 10% tax
  }

  get total(): number {
    return this.subtotal + this.tax;
  }

  removeItem(id: number) {
    this.items = this.items.filter(item => item.id !== id);
    this.shellService.emit('cart:updated', {
      items: this.items,
      total: this.total
    });
  }

  updateQuantity(id: number, quantity: number) {
    const item = this.items.find(i => i.id === id);
    if (item) {
      item.quantity = Math.max(1, quantity);
      this.shellService.emit('cart:updated', {
        items: this.items,
        total: this.total
      });
    }
  }

  continueShopping() {
    this.shellService.navigate('/products');
  }

  proceedToCheckout() {
    this.router.navigate(['/form']);
  }
}
```

### src/app/components/cart-summary/cart-summary.component.html

```html
<div class="cart-summary">
  <h2>Your Cart</h2>

  <div *ngIf="items.length === 0" class="empty-cart">
    <p>🛒 Your cart is empty</p>
    <button class="btn btn-primary" (click)="continueShopping()">
      Start Shopping
    </button>
  </div>

  <div *ngIf="items.length > 0">
    <div class="cart-items">
      <div *ngFor="let item of items" class="cart-item">
        <div class="item-image">{{ item.image }}</div>
        
        <div class="item-details">
          <h3>{{ item.name }}</h3>
          <p class="item-price">${{ item.price.toFixed(2) }}</p>
        </div>
        
        <div class="item-quantity">
          <label>Qty:</label>
          <input
            type="number"
            [value]="item.quantity"
            min="1"
            (change)="updateQuantity(item.id, $any($event.target).value)"
          />
        </div>
        
        <div class="item-total">
          <p>${{ (item.price * item.quantity).toFixed(2) }}</p>
        </div>
        
        <button class="btn-remove" (click)="removeItem(item.id)">
          ❌
        </button>
      </div>
    </div>

    <div class="cart-totals">
      <div class="total-row">
        <span>Subtotal:</span>
        <span>${{ subtotal.toFixed(2) }}</span>
      </div>
      <div class="total-row">
        <span>Tax (10%):</span>
        <span>${{ tax.toFixed(2) }}</span>
      </div>
      <div class="total-row total-final">
        <span>Total:</span>
        <span>${{ total.toFixed(2) }}</span>
      </div>
    </div>

    <div class="cart-actions">
      <button class="btn btn-secondary" (click)="continueShopping()">
        ← Continue Shopping
      </button>
      <button class="btn btn-primary" (click)="proceedToCheckout()">
        Proceed to Checkout →
      </button>
    </div>
  </div>
</div>
```

### src/app/components/cart-summary/cart-summary.component.css

```css
.cart-summary {
  padding: 1rem;
}

.cart-summary h2 {
  margin-bottom: 1.5rem;
}

.empty-cart {
  text-align: center;
  padding: 3rem;
}

.cart-items {
  display: flex;
  flex-direction: column;
  gap: 1rem;
  margin-bottom: 2rem;
}

.cart-item {
  display: flex;
  align-items: center;
  gap: 1rem;
  padding: 1rem;
  background: #f5f5f5;
  border-radius: 8px;
}

.item-image {
  font-size: 3rem;
}

.item-details {
  flex: 1;
}

.item-details h3 {
  margin: 0 0 0.5rem 0;
}

.item-price {
  color: #666;
  margin: 0;
}

.item-quantity {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.item-quantity input {
  width: 60px;
  padding: 0.5rem;
  border: 1px solid #ddd;
  border-radius: 4px;
}

.item-total {
  font-size: 1.2rem;
  font-weight: bold;
  min-width: 100px;
  text-align: right;
}

.btn-remove {
  background: none;
  border: none;
  cursor: pointer;
  font-size: 1.2rem;
}

.cart-totals {
  border-top: 2px solid #e0e0e0;
  padding: 1rem 0;
  margin-bottom: 1.5rem;
}

.total-row {
  display: flex;
  justify-content: space-between;
  padding: 0.5rem 0;
  font-size: 1.1rem;
}

.total-final {
  font-size: 1.3rem;
  font-weight: bold;
  border-top: 1px solid #e0e0e0;
  padding-top: 1rem;
  margin-top: 0.5rem;
}

.cart-actions {
  display: flex;
  gap: 1rem;
}

.btn {
  flex: 1;
  padding: 0.75rem 1.5rem;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 1rem;
  transition: all 0.2s;
}

.btn-primary {
  background: #42b983;
  color: white;
}

.btn-primary:hover {
  background: #35a372;
}

.btn-secondary {
  background: #f0f0f0;
  color: #2c3e50;
}

.btn-secondary:hover {
  background: #e0e0e0;
}
```

### src/app/components/checkout-form/checkout-form.component.ts

```typescript
import { Component, OnInit } from '@angular/core';
import { FormBuilder, FormGroup, Validators } from '@angular/forms';
import { Router } from '@angular/router';
import { ShellService } from '../../services/shell.service';

@Component({
  selector: 'app-checkout-form',
  templateUrl: './checkout-form.component.html',
  styleUrls: ['./checkout-form.component.css']
})
export class CheckoutFormComponent implements OnInit {
  checkoutForm!: FormGroup;
  submitting = false;

  constructor(
    private fb: FormBuilder,
    private router: Router,
    private shellService: ShellService
  ) {}

  ngOnInit() {
    console.log('📝 Checkout Form component loaded');
    
    this.checkoutForm = this.fb.group({
      email: ['', [Validators.required, Validators.email]],
      fullName: ['', Validators.required],
      address: ['', Validators.required],
      city: ['', Validators.required],
      zipCode: ['', Validators.required],
      cardNumber: ['', [Validators.required, Validators.pattern(/^\d{16}$/)]],
      expiryDate: ['', [Validators.required, Validators.pattern(/^\d{2}\/\d{2}$/)]],
      cvv: ['', [Validators.required, Validators.pattern(/^\d{3}$/)]]
    });

    // Pre-fill user email if available
    const props = this.shellService.getProps();
    if (props.user?.email) {
      this.checkoutForm.patchValue({
        email: props.user.email
      });
    }
  }

  async onSubmit() {
    if (this.checkoutForm.invalid) {
      Object.keys(this.checkoutForm.controls).forEach(key => {
        this.checkoutForm.get(key)?.markAsTouched();
      });
      return;
    }

    this.submitting = true;
    
    // Simulate API call
    await new Promise(resolve => setTimeout(resolve, 1500));
    
    // Emit order placed event
    this.shellService.emit('order:placed', {
      orderNumber: Math.floor(Math.random() * 1000000),
      ...this.checkoutForm.value
    });
    
    this.submitting = false;
    this.router.navigate(['/confirmation']);
  }

  goBack() {
    this.router.navigate(['/']);
  }
}
```

### src/app/components/checkout-form/checkout-form.component.html

```html
<div class="checkout-form">
  <h2>Checkout Information</h2>

  <form [formGroup]="checkoutForm" (ngSubmit)="onSubmit()">
    <div class="form-section">
      <h3>Contact Information</h3>
      
      <div class="form-group">
        <label>Email *</label>
        <input 
          type="email" 
          formControlName="email"
          [class.error]="checkoutForm.get('email')?.invalid && checkoutForm.get('email')?.touched"
        />
        <span class="error-message" *ngIf="checkoutForm.get('email')?.invalid && checkoutForm.get('email')?.touched">
          Please enter a valid email
        </span>
      </div>
      
      <div class="form-group">
        <label>Full Name *</label>
        <input 
          type="text" 
          formControlName="fullName"
          [class.error]="checkoutForm.get('fullName')?.invalid && checkoutForm.get('fullName')?.touched"
        />
        <span class="error-message" *ngIf="checkoutForm.get('fullName')?.invalid && checkoutForm.get('fullName')?.touched">
          Full name is required
        </span>
      </div>
    </div>

    <div class="form-section">
      <h3>Shipping Address</h3>
      
      <div class="form-group">
        <label>Address *</label>
        <input 
          type="text" 
          formControlName="address"
          [class.error]="checkoutForm.get('address')?.invalid && checkoutForm.get('address')?.touched"
        />
      </div>
      
      <div class="form-row">
        <div class="form-group">
          <label>City *</label>
          <input 
            type="text" 
            formControlName="city"
            [class.error]="checkoutForm.get('city')?.invalid && checkoutForm.get('city')?.touched"
          />
        </div>
        
        <div class="form-group">
          <label>Zip Code *</label>
          <input 
            type="text" 
            formControlName="zipCode"
            [class.error]="checkoutForm.get('zipCode')?.invalid && checkoutForm.get('zipCode')?.touched"
          />
        </div>
      </div>
    </div>

    <div class="form-section">
      <h3>Payment Information</h3>
      
      <div class="form-group">
        <label>Card Number *</label>
        <input 
          type="text" 
          formControlName="cardNumber"
          placeholder="1234567890123456"
          maxlength="16"
          [class.error]="checkoutForm.get('cardNumber')?.invalid && checkoutForm.get('cardNumber')?.touched"
        />
        <span class="error-message" *ngIf="checkoutForm.get('cardNumber')?.invalid && checkoutForm.get('cardNumber')?.touched">
          Please enter 16-digit card number
        </span>
      </div>
      
      <div class="form-row">
        <div class="form-group">
          <label>Expiry Date *</label>
          <input 
            type="text" 
            formControlName="expiryDate"
            placeholder="MM/YY"
            maxlength="5"
            [class.error]="checkoutForm.get('expiryDate')?.invalid && checkoutForm.get('expiryDate')?.touched"
          />
        </div>
        
        <div class="form-group">
          <label>CVV *</label>
          <input 
            type="text" 
            formControlName="cvv"
            placeholder="123"
            maxlength="3"
            [class.error]="checkoutForm.get('cvv')?.invalid && checkoutForm.get('cvv')?.touched"
          />
        </div>
      </div>
    </div>

    <div class="form-actions">
      <button type="button" class="btn btn-secondary" (click)="goBack()">
        ← Back to Cart
      </button>
      <button type="submit" class="btn btn-primary" [disabled]="submitting">
        {{ submitting ? '⏳ Processing...' : '💳 Place Order' }}
      </button>
    </div>
  </form>
</div>
```

### src/app/components/checkout-form/checkout-form.component.css

```css
.checkout-form {
  max-width: 600px;
  margin: 0 auto;
  padding: 1rem;
}

.checkout-form h2 {
  margin-bottom: 2rem;
  text-align: center;
}

.form-section {
  margin-bottom: 2rem;
  padding-bottom: 2rem;
  border-bottom: 1px solid #e0e0e0;
}

.form-section:last-of-type {
  border-bottom: none;
}

.form-section h3 {
  margin-bottom: 1rem;
  color: #2c3e50;
}

.form-group {
  margin-bottom: 1rem;
}

.form-group label {
  display: block;
  margin-bottom: 0.5rem;
  font-weight: 500;
  color: #333;
}

.form-group input {
  width: 100%;
  padding: 0.75rem;
  border: 2px solid #e0e0e0;
  border-radius: 4px;
  font-size: 1rem;
  transition: border-color 0.2s;
}

.form-group input:focus {
  outline: none;
  border-color: #42b983;
}

.form-group input.error {
  border-color: #dc3545;
}

.error-message {
  display: block;
  color: #dc3545;
  font-size: 0.875rem;
  margin-top: 0.25rem;
}

.form-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1rem;
}

.form-actions {
  display: flex;
  gap: 1rem;
  margin-top: 2rem;
}

.btn {
  flex: 1;
  padding: 0.75rem 1.5rem;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 1rem;
  transition: all 0.2s;
}

.btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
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

@media (max-width: 600px) {
  .form-row {
    grid-template-columns: 1fr;
  }
}
```

### src/app/components/order-confirmation/order-confirmation.component.ts

```typescript
import { Component, OnInit } from '@angular/core';
import { ShellService } from '../../services/shell.service';

@Component({
  selector: 'app-order-confirmation',
  templateUrl: './order-confirmation.component.html',
  styleUrls: ['./order-confirmation.component.css']
})
export class OrderConfirmationComponent implements OnInit {
  orderNumber = Math.floor(Math.random() * 1000000);

  constructor(private shellService: ShellService) {}

  ngOnInit() {
    console.log('✅ Order Confirmation component loaded');
  }

  continueShopping() {
    this.shellService.navigate('/products');
  }

  viewAccount() {
    this.shellService.navigate('/account');
  }
}
```

### src/app/components/order-confirmation/order-confirmation.component.html

```html
<div class="order-confirmation">
  <div class="success-icon">✅</div>
  <h2>Order Confirmed!</h2>
  <p class="order-number">Order #{{ orderNumber }}</p>
  
  <div class="confirmation-message">
    <p>Thank you for your order!</p>
    <p>We've sent a confirmation email with your order details.</p>
  </div>
  
  <div class="next-steps">
    <h3>What's Next?</h3>
    <ul>
      <li>📧 Check your email for order confirmation</li>
      <li>📦 Track your shipment</li>
      <li>🚚 Estimated delivery: 3-5 business days</li>
    </ul>
  </div>
  
  <div class="actions">
    <button class="btn btn-primary" (click)="continueShopping()">
      Continue Shopping
    </button>
    <button class="btn btn-secondary" (click)="viewAccount()">
      View Account
    </button>
  </div>
</div>
```

### src/app/components/order-confirmation/order-confirmation.component.css

```css
.order-confirmation {
  text-align: center;
  padding: 3rem 1rem;
  max-width: 600px;
  margin: 0 auto;
}

.success-icon {
  font-size: 5rem;
  margin-bottom: 1rem;
}

.order-confirmation h2 {
  color: #42b983;
  margin-bottom: 0.5rem;
}

.order-number {
  font-size: 1.2rem;
  color: #666;
  margin-bottom: 2rem;
}

.confirmation-message {
  background: #f5f5f5;
  padding: 1.5rem;
  border-radius: 8px;
  margin-bottom: 2rem;
}

.confirmation-message p {
  margin: 0.5rem 0;
}

.next-steps {
  text-align: left;
  margin-bottom: 2rem;
}

.next-steps h3 {
  margin-bottom: 1rem;
}

.next-steps ul {
  list-style-position: inside;
  line-height: 2;
}

.actions {
  display: flex;
  gap: 1rem;
}

.btn {
  flex: 1;
  padding: 0.75rem 1.5rem;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 1rem;
  transition: all 0.2s;
}

.btn-primary {
  background: #42b983;
  color: white;
}

.btn-primary:hover {
  background: #35a372;
}

.btn-secondary {
  background: #f0f0f0;
  color: #2c3e50;
}

.btn-secondary:hover {
  background: #e0e0e0;
}
```

## Running the Angular MFE

```bash
# Install dependencies
npm install

# Start development server (standalone mode)
npm start

# Build for production
npm run build
```

The Checkout MFE will be available at:
- Standalone: `http://localhost:3002`
- Remote entry: `http://localhost:3002/remoteEntry.js`

## Testing Integration with Shell

1. Start the Angular MFE: `npm start`
2. Start the Vue shell (in separate terminal)
3. Navigate to `http://localhost:3000/checkout`
4. The Vue shell should load and mount the Angular Checkout MFE

## Key Integration Points

- **mount()**: Called by shell to initialize Angular app
- **unmount()**: Called by shell to cleanup
- **Props from Shell**: user, token, basePath, onNavigate, eventBus
- **Shell Service**: Manages communication with shell
- **Event Communication**: Listen for auth:login, auth:logout, route:change
- **Navigation**: Internal Angular Router + external shell navigation via service

---

This completes the micro frontend study guide with Vue shell orchestrating React and Angular micro frontends!

