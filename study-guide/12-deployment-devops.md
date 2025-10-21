# Deployment and DevOps

## Overview

Deploying micro frontends requires careful orchestration of multiple independently deployable applications. This section covers deployment strategies, CI/CD pipelines, versioning, and operational concerns.

## Deployment Strategies

### 1. Independent Deployment

**Each MFE deploys independently**

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Products  │     │  Checkout   │     │   Account   │
│     MFE     │     │     MFE     │     │     MFE     │
└──────┬──────┘     └──────┬──────┘     └──────┬──────┘
       │                   │                   │
       ↓                   ↓                   ↓
   Deploy to           Deploy to           Deploy to
   CDN/S3              CDN/S3              CDN/S3
       │                   │                   │
       └───────────────────┴───────────────────┘
                         │
                  Shell references
                  latest versions
```

**Advantages**:
- True team autonomy
- Fast iteration cycles
- Reduced deployment risk
- Parallel development

**Challenges**:
- Integration testing complexity
- Version compatibility
- Coordination for breaking changes

### 2. Coordinated Deployment

**Deploy all MFEs together after integration testing**

```
┌─────────────────────────────────────┐
│   Integration Environment           │
│  ┌─────────┐ ┌─────────┐ ┌────────┐│
│  │Products │ │Checkout │ │Account ││
│  └─────────┘ └─────────┘ └────────┘│
└───────────────┬─────────────────────┘
                │
         Run E2E Tests
                │
         ✓ Tests Pass
                │
        Deploy All Together
```

**Advantages**:
- Known working combinations
- Reduced integration issues
- Easier rollback

**Challenges**:
- Slower deployment cycles
- Coordination overhead
- Blocks independent releases

### 3. Progressive Deployment (Recommended)

**Deploy with gradual rollout and monitoring**

```
Deploy Products MFE v2.0
  ↓
10% of traffic → v2.0
90% of traffic → v1.9
  ↓
Monitor metrics
  ↓
✓ No issues
  ↓
50% of traffic → v2.0
  ↓
Monitor metrics
  ↓
✓ No issues
  ↓
100% of traffic → v2.0
```

**Advantages**:
- Risk mitigation
- Early issue detection
- Easy rollback
- A/B testing capability

## CI/CD Pipeline

### MFE CI/CD Pipeline

```yaml
# .github/workflows/deploy-products-mfe.yml
name: Deploy Products MFE

on:
  push:
    branches: [main]
    paths:
      - 'products-mfe/**'

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Node
        uses: actions/setup-node@v3
        with:
          node-version: '18'
      
      - name: Install dependencies
        working-directory: ./products-mfe
        run: npm ci
      
      - name: Run linting
        working-directory: ./products-mfe
        run: npm run lint
      
      - name: Run unit tests
        working-directory: ./products-mfe
        run: npm test -- --coverage
      
      - name: Upload coverage
        uses: codecov/codecov-action@v3

  build:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Node
        uses: actions/setup-node@v3
        with:
          node-version: '18'
      
      - name: Install dependencies
        working-directory: ./products-mfe
        run: npm ci
      
      - name: Build
        working-directory: ./products-mfe
        run: npm run build
        env:
          REACT_APP_API_URL: ${{ secrets.API_URL }}
          REACT_APP_ENV: production
      
      - name: Bundle size check
        working-directory: ./products-mfe
        run: npm run bundlesize
      
      - name: Upload artifacts
        uses: actions/upload-artifact@v3
        with:
          name: products-dist
          path: products-mfe/dist

  deploy-staging:
    needs: build
    runs-on: ubuntu-latest
    environment: staging
    steps:
      - name: Download artifacts
        uses: actions/download-artifact@v3
        with:
          name: products-dist
          path: dist
      
      - name: Deploy to S3 Staging
        uses: aws-actions/configure-aws-credentials@v1
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: us-east-1
      
      - run: |
          aws s3 sync dist/ s3://mfe-products-staging/ \
            --delete \
            --cache-control max-age=31536000
      
      - name: Invalidate CloudFront cache
        run: |
          aws cloudfront create-invalidation \
            --distribution-id ${{ secrets.CLOUDFRONT_DIST_ID_STAGING }} \
            --paths "/*"

  integration-tests:
    needs: deploy-staging
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Install Playwright
        run: |
          npm install -g playwright
          playwright install
      
      - name: Run E2E tests
        working-directory: ./e2e-tests
        run: npm run test:staging
      
      - name: Upload test results
        if: always()
        uses: actions/upload-artifact@v3
        with:
          name: playwright-results
          path: e2e-tests/test-results

  deploy-production:
    needs: integration-tests
    runs-on: ubuntu-latest
    environment: production
    steps:
      - name: Download artifacts
        uses: actions/download-artifact@v3
        with:
          name: products-dist
          path: dist
      
      - name: Deploy to S3 Production
        uses: aws-actions/configure-aws-credentials@v1
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: us-east-1
      
      # Upload with version in path
      - name: Upload versioned files
        run: |
          VERSION=$(cat dist/version.txt)
          aws s3 sync dist/ s3://mfe-products-prod/v${VERSION}/ \
            --cache-control max-age=31536000,immutable
      
      # Upload latest (pointer)
      - name: Update latest pointer
        run: |
          VERSION=$(cat dist/version.txt)
          echo "{\"version\": \"${VERSION}\"}" | \
            aws s3 cp - s3://mfe-products-prod/latest.json \
            --cache-control max-age=60
      
      - name: Invalidate CloudFront cache
        run: |
          aws cloudfront create-invalidation \
            --distribution-id ${{ secrets.CLOUDFRONT_DIST_ID_PROD }} \
            --paths "/latest.json"
```

### Shell CI/CD Pipeline

```yaml
# .github/workflows/deploy-shell.yml
name: Deploy Shell

on:
  push:
    branches: [main]
    paths:
      - 'shell/**'

jobs:
  test-and-build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
      
      - name: Install dependencies
        working-directory: ./shell
        run: npm ci
      
      - name: Test
        working-directory: ./shell
        run: npm test
      
      - name: Build
        working-directory: ./shell
        run: npm run build
      
      - name: Upload artifacts
        uses: actions/upload-artifact@v3
        with:
          name: shell-dist
          path: shell/dist

  deploy:
    needs: test-and-build
    runs-on: ubuntu-latest
    environment: production
    steps:
      - name: Download artifacts
        uses: actions/download-artifact@v3
      
      - name: Deploy to S3
        uses: aws-actions/configure-aws-credentials@v1
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: us-east-1
      
      - run: |
          aws s3 sync shell-dist/ s3://mfe-shell-prod/ \
            --delete \
            --cache-control "no-cache"
      
      - name: Invalidate CloudFront
        run: |
          aws cloudfront create-invalidation \
            --distribution-id ${{ secrets.CLOUDFRONT_DIST_ID_SHELL }} \
            --paths "/*"
```

## Versioning Strategies

### 1. Semantic Versioning

**Track breaking changes explicitly**

```json
// package.json
{
  "name": "@company/products-mfe",
  "version": "2.3.1"
  // MAJOR.MINOR.PATCH
  // 2 = Breaking changes
  // 3 = New features (backward compatible)
  // 1 = Bug fixes
}
```

**Version Compatibility Matrix**

```javascript
// mfe-versions.json
{
  "shell": "1.5.0",
  "products": "2.3.1",
  "checkout": "1.8.2",
  "compatibility": {
    "shell@1.x": {
      "products": "^2.0.0",
      "checkout": "^1.5.0"
    }
  }
}
```

### 2. Git SHA-Based Versioning

**Use commit hash as version**

```javascript
// webpack.config.js
const { execSync } = require('child_process');
const gitSha = execSync('git rev-parse --short HEAD').toString().trim();

module.exports = {
  output: {
    filename: `[name].${gitSha}.js`
  }
};
```

### 3. Date-Based Versioning

**Version by deployment date**

```javascript
// version: YYYY.MM.DD.BUILD
// Example: 2025.10.21.3
const version = `${new Date().toISOString().slice(0, 10).replace(/-/g, '.')}.${process.env.BUILD_NUMBER}`;
```

### 4. Feature Flags for Versions

**Deploy multiple versions, control with flags**

```javascript
// Shell loads different MFE versions based on feature flags
const mfeVersion = featureFlags.get('products-mfe-version') || 'stable';

const mfeUrl = {
  stable: 'https://cdn.com/products/v2.3.1/remoteEntry.js',
  beta: 'https://cdn.com/products/v2.4.0-beta/remoteEntry.js',
  canary: 'https://cdn.com/products/latest/remoteEntry.js'
}[mfeVersion];
```

## Deployment Targets

### AWS S3 + CloudFront

```bash
# Build MFE
npm run build

# Upload to S3
aws s3 sync dist/ s3://my-bucket/products-mfe/ \
  --delete \
  --cache-control "public, max-age=31536000, immutable"

# Update latest pointer (short cache)
echo '{"version": "2.3.1"}' | \
  aws s3 cp - s3://my-bucket/products-mfe/latest.json \
  --cache-control "public, max-age=60"

# Invalidate CloudFront cache
aws cloudfront create-invalidation \
  --distribution-id E1234567890ABC \
  --paths "/products-mfe/latest.json"
```

### Vercel

```bash
# vercel.json
{
  "version": 2,
  "builds": [
    {
      "src": "package.json",
      "use": "@vercel/static-build",
      "config": {
        "distDir": "dist"
      }
    }
  ],
  "headers": [
    {
      "source": "/static/(.*)",
      "headers": [
        {
          "key": "Cache-Control",
          "value": "public, max-age=31536000, immutable"
        }
      ]
    }
  ]
}

# Deploy
vercel --prod
```

### Netlify

```toml
# netlify.toml
[build]
  command = "npm run build"
  publish = "dist"

[[headers]]
  for = "/static/*"
  [headers.values]
    Cache-Control = "public, max-age=31536000, immutable"

[[headers]]
  for = "/index.html"
  [headers.values]
    Cache-Control = "no-cache"
```

### Docker + Kubernetes

```dockerfile
# Dockerfile for Products MFE
FROM node:18-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginx:alpine
COPY --from=builder /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

```yaml
# kubernetes deployment
apiVersion: apps/v1
kind: Deployment
metadata:
  name: products-mfe
spec:
  replicas: 3
  selector:
    matchLabels:
      app: products-mfe
  template:
    metadata:
      labels:
        app: products-mfe
    spec:
      containers:
      - name: products-mfe
        image: company/products-mfe:2.3.1
        ports:
        - containerPort: 80
        env:
        - name: API_URL
          valueFrom:
            configMapKeyRef:
              name: app-config
              key: api-url
---
apiVersion: v1
kind: Service
metadata:
  name: products-mfe-service
spec:
  selector:
    app: products-mfe
  ports:
  - port: 80
    targetPort: 80
  type: LoadBalancer
```

## Environment Management

### Environment-Specific Builds

```javascript
// webpack.config.js
const environment = process.env.NODE_ENV || 'development';

const apiUrls = {
  development: 'http://localhost:3000',
  staging: 'https://api-staging.example.com',
  production: 'https://api.example.com'
};

module.exports = {
  plugins: [
    new webpack.DefinePlugin({
      'process.env.API_URL': JSON.stringify(apiUrls[environment])
    })
  ]
};
```

### Runtime Configuration

```javascript
// config.json served from S3
{
  "apiUrl": "https://api.example.com",
  "features": {
    "newCheckout": true,
    "recommendationsEngine": false
  },
  "mfes": {
    "products": "https://cdn.com/products/v2.3.1/remoteEntry.js",
    "checkout": "https://cdn.com/checkout/v1.8.2/remoteEntry.js"
  }
}

// Shell fetches config at runtime
async function loadConfig() {
  const response = await fetch('/config.json');
  const config = await response.json();
  window.__APP_CONFIG__ = config;
}
```

## Monitoring and Observability

### Deployment Tracking

```javascript
// Send deployment event to analytics
fetch('https://analytics.example.com/events', {
  method: 'POST',
  body: JSON.stringify({
    event: 'deployment',
    mfe: 'products',
    version: '2.3.1',
    timestamp: Date.now(),
    environment: 'production'
  })
});
```

### Error Tracking

```javascript
// Sentry integration
import * as Sentry from '@sentry/react';

Sentry.init({
  dsn: 'https://...@sentry.io/...',
  environment: process.env.NODE_ENV,
  release: `products-mfe@${process.env.VERSION}`,
  integrations: [
    new Sentry.BrowserTracing(),
    new Sentry.Replay()
  ],
  tracesSampleRate: 1.0
});

// Tag errors with MFE info
Sentry.setTag('mfe', 'products');
Sentry.setTag('mfe_version', '2.3.1');
```

### Performance Monitoring

```javascript
// Send performance metrics
const observer = new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    if (entry.entryType === 'measure') {
      sendMetric({
        name: entry.name,
        duration: entry.duration,
        mfe: 'products',
        version: '2.3.1'
      });
    }
  }
});

observer.observe({ entryTypes: ['measure'] });

// Measure MFE load time
performance.mark('mfe-load-start');
await loadMFE('products');
performance.mark('mfe-load-end');
performance.measure('mfe-load', 'mfe-load-start', 'mfe-load-end');
```

## Rollback Strategy

### Quick Rollback

```bash
# Method 1: Revert to previous version
aws s3 cp \
  s3://mfe-products-prod/v2.3.0/remoteEntry.js \
  s3://mfe-products-prod/latest/remoteEntry.js

# Method 2: Update version pointer
echo '{"version": "2.3.0"}' | \
  aws s3 cp - s3://mfe-products-prod/latest.json

# Invalidate cache
aws cloudfront create-invalidation \
  --distribution-id E1234567890ABC \
  --paths "/latest.json" "/latest/*"
```

### Blue-Green Deployment

```
Blue (current): v2.3.0 → 100% traffic
Green (new): v2.3.1 → 0% traffic
  ↓
Switch DNS/LB to Green
  ↓
Green: v2.3.1 → 100% traffic
Blue: v2.3.0 → 0% (kept for rollback)
  ↓
Monitor for issues
  ↓
✓ No issues: Decommission Blue
✗ Issues: Switch back to Blue
```

### Canary Deployment

```javascript
// Load Balancer / CDN routing
const userBucket = getUserBucket(userId); // 0-99

const mfeUrl = userBucket < 10
  ? 'https://cdn.com/products/canary/remoteEntry.js'  // 10%
  : 'https://cdn.com/products/stable/remoteEntry.js'; // 90%
```

## Best Practices

1. **Immutable Deployments**: Never overwrite files, always create new versions
2. **Automated Testing**: Run tests before deploying
3. **Gradual Rollouts**: Deploy to small percentage first
4. **Monitor Metrics**: Track errors, performance after deployment
5. **Quick Rollback**: Have rollback plan and test it
6. **Version Compatibility**: Document version requirements
7. **Cache Strategy**: Long cache for assets, short for manifests
8. **CDN Invalidation**: Clear CDN cache after deployment
9. **Health Checks**: Verify MFE is accessible after deployment
10. **Deployment Notifications**: Alert team of deployments

---

**Next**: [13-interview-questions.md](./13-interview-questions.md) - Common interview questions and answers.

