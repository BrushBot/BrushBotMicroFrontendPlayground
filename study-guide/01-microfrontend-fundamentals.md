# Micro Frontend Fundamentals

## What are Micro Frontends?

**Definition**: Micro frontends extend the microservices concept to the frontend, decomposing a frontend application into smaller, semi-independent applications that can be developed, tested, and deployed independently.

### Core Principles

1. **Technology Agnostic**: Teams choose their own tech stack
2. **Team Autonomy**: Independent development and deployment
3. **Isolated Code**: No shared runtime dependencies (ideally)
4. **Native Browser Features**: Leverage web standards
5. **Resilient**: Failure in one micro frontend shouldn't crash others

## The Monolith Problem

### Traditional Frontend Monolith Challenges

```
┌─────────────────────────────────────┐
│     Single Large Application        │
│  - One repo, one deploy              │
│  - Tight coupling                    │
│  - Coordinated releases              │
│  - Single tech stack                 │
│  - Growing complexity                │
└─────────────────────────────────────┘
```

**Issues**:
- Long build times
- Difficult coordination between teams
- Tech stack lock-in
- Risky deployments
- Scaling challenges (both code and team)

## Micro Frontend Architecture

```
┌─────────────────────────────────────────────┐
│            Shell Application (Vue)          │
│  ┌────────────┐ ┌────────────┐ ┌─────────┐│
│  │  Header    │ │  Products  │ │ Profile ││
│  │  (React)   │ │  (Angular) │ │ (Vue)   ││
│  └────────────┘ └────────────┘ └─────────┘│
└─────────────────────────────────────────────┘
```

## When to Use Micro Frontends

### Good Use Cases ✅

1. **Large Organizations**: Multiple teams working on same product
2. **Legacy Migration**: Gradually modernize large applications
3. **Different Update Cycles**: Features need independent deployment
4. **Team Autonomy**: Teams want control over their tech choices
5. **Scalability**: Growing codebase becoming unmanageable

### Not Recommended ❌

1. **Small Teams**: Overhead exceeds benefits (< 2-3 teams)
2. **Simple Applications**: Complexity not justified
3. **Tight Coupling Required**: Features heavily interdependent
4. **Limited Resources**: Lack infrastructure/DevOps capability
5. **Prototype/MVP**: Need speed over architecture

## Benefits

### Technical Benefits
- **Independent Deployability**: Deploy features without full regression
- **Technology Flexibility**: Choose best tool for the job
- **Incremental Upgrades**: Update frameworks gradually
- **Smaller Codebases**: Easier to understand and maintain
- **Build Performance**: Parallel builds, smaller bundles

### Organizational Benefits
- **Team Autonomy**: Own the full stack of a feature
- **Parallel Development**: Multiple teams work independently
- **Clear Ownership**: Boundaries match organizational structure
- **Easier Onboarding**: Smaller codebase per team
- **Scalability**: Add teams without coordination overhead

## Challenges

### Technical Challenges
- **Performance**: More JavaScript to download
- **Consistency**: Maintaining UX coherence across teams
- **Shared Dependencies**: Managing common libraries
- **Testing**: Integration testing complexity
- **Debugging**: Harder to trace issues across boundaries

### Organizational Challenges
- **Governance**: Need clear standards and guidelines
- **Communication**: Still need coordination between teams
- **Tooling**: More complex build and deployment pipelines
- **Learning Curve**: Team needs to understand architecture
- **Monitoring**: Distributed observability

## Types of Micro Frontend Integration

### 1. Build-Time Integration
```javascript
// Compile multiple apps into one bundle at build time
import { HeaderComponent } from '@team-a/header';
import { ProductList } from '@team-b/products';
```
**Pros**: Simple, optimized bundle
**Cons**: Not truly independent, coordinated releases

### 2. Server-Side Integration (SSI)
```html
<!-- Server assembles HTML from different services -->
<html>
  <!--#include virtual="/header" -->
  <!--#include virtual="/products" -->
</html>
```
**Pros**: Good SEO, fast initial render
**Cons**: Complex backend, limited interactivity

### 3. Runtime Integration (Client-Side)
```javascript
// Load micro frontends dynamically in browser
loadMicroFrontend('header', 'https://cdn.com/header.js');
loadMicroFrontend('products', 'https://cdn.com/products.js');
```
**Pros**: True independence, flexible
**Cons**: Performance considerations, complexity

### 4. Edge-Side Integration (CDN)
```
CDN assembles response from multiple origins
```
**Pros**: Performance, scalability
**Cons**: Limited logic, CDN lock-in

## Composition Strategies

### Horizontal Split (by Page/Route)
```
/home       → Home Micro Frontend (React)
/products   → Products Micro Frontend (Angular)
/checkout   → Checkout Micro Frontend (Vue)
```
**Use When**: Features are independent, different pages

### Vertical Split (by Component)
```
┌──────────────────────────────┐
│  Header (Team A - React)     │
├──────────────────────────────┤
│  Product Grid (Team B - Ang) │
├──────────────────────────────┤
│  Footer (Team C - Vue)       │
└──────────────────────────────┘
```
**Use When**: Single page with team ownership by section

## Key Terminology (Rappl's Book)

- **Shell/App Shell**: The container application that loads micro frontends
- **Micro Frontend/Fragment**: Individual application loaded by shell
- **Feed Service/Discovery**: Service that tells shell what's available
- **Pilet**: Rappl's term for a micro frontend module (used in Piral)
- **Orchestrator**: Component responsible for loading and composing MFEs
- **Contract**: API agreement between shell and micro frontends

## The Role of the Shell Application

The shell (in your case, Vue) is responsible for:

1. **Routing**: Determine which micro frontend to load
2. **Loading**: Fetch and initialize micro frontends
3. **Layout**: Provide overall page structure
4. **Communication**: Facilitate cross-MFE interaction
5. **Shared Services**: Authentication, analytics, etc.
6. **Error Handling**: Graceful degradation

```javascript
// Conceptual Shell Responsibilities
class ShellApp {
  router;           // Route to correct MFE
  registry;         // Track available MFEs
  loader;           // Fetch and mount MFEs
  eventBus;         // Cross-MFE communication
  sharedServices;   // Auth, API client, etc.
}
```

## Conway's Law and Micro Frontends

> "Organizations design systems that mirror their communication structure"
> — Melvin Conway

Micro frontends align technical architecture with team structure:
- Each team owns a business domain
- Technical boundaries match organizational boundaries
- Reduces cross-team dependencies
- Enables autonomous decision-making

## Interview Questions Preview

💼 **Be ready to discuss**:
1. What problems do micro frontends solve?
2. When would you NOT use micro frontends?
3. How do you handle shared dependencies?
4. What are the performance implications?
5. How does this affect team organization?

---

**Next**: [02-architecture-patterns.md](./02-architecture-patterns.md) - Dive into specific architectural patterns and composition strategies.

