# Architecture Patterns

**Domain:** Frontend-only Gen-Z banking dashboard (meme-themed)
**Researched:** 2026-03-10

## Recommended Architecture

A **feature-based SPA** with a flat component hierarchy optimized for a single-page dashboard. Since this is frontend-only with JSON data (no backend, no auth, no routing beyond a single view in v1), the architecture is deliberately simple: a data layer feeds a component tree through React context/hooks.

```
+------------------------------------------------------------------+
|  App Shell                                                        |
|  (Theme Provider, Layout, Global State)                          |
|                                                                   |
|  +---------------------------+  +------------------------------+  |
|  |  Sidebar / Nav            |  |  Dashboard Content Area      |  |
|  |  - Logo / Brand           |  |                              |  |
|  |  - Nav Items (future)     |  |  +------------------------+  |  |
|  |  - Meme of the Day        |  |  | Balance Card           |  |  |
|  |                           |  |  +------------------------+  |  |
|  |                           |  |                              |  |
|  |                           |  |  +------------------------+  |  |
|  |                           |  |  | Spending Insights       |  |  |
|  |                           |  |  | (Charts / Graphs)       |  |  |
|  |                           |  |  +------------------------+  |  |
|  |                           |  |                              |  |
|  |                           |  |  +------------------------+  |  |
|  |                           |  |  | Transaction Feed        |  |  |
|  |                           |  |  | (Recent Activity)       |  |  |
|  |                           |  |  +------------------------+  |  |
|  |                           |  |                              |  |
|  +---------------------------+  +------------------------------+  |
+------------------------------------------------------------------+
```

### Component Boundaries

| Component | Responsibility | Communicates With | Data Source |
|-----------|---------------|-------------------|-------------|
| **App Shell** | Theme provider, layout grid, global error boundary | All children | Theme config JSON |
| **Sidebar** | Navigation chrome, branding, meme personality elements | App Shell (layout) | Static config |
| **Balance Card** | Display account balance, account name, trend indicator | Data layer (hooks) | `accounts.json` |
| **Transaction Feed** | Scrollable list of recent transactions with meme categories | Data layer (hooks), filter state | `transactions.json` |
| **Spending Insights** | Charts/graphs for spending by category | Data layer (hooks) | Derived from `transactions.json` |
| **UI Primitives** | Buttons, cards, badges, gradients, emoji elements | Any parent component | Props only |

### Data Flow

```
JSON Files (static data)
    |
    v
Data Layer (src/data/)
  - accounts.json
  - transactions.json
  - categories.json (meme category definitions)
    |
    v
Custom Hooks (src/hooks/)
  - useAccounts()      --> returns account data
  - useTransactions()   --> returns transactions, filters, sorting
  - useSpendingByCategory() --> derives spending aggregates
  - useTheme()          --> gradient/meme theme config
    |
    v
Feature Components (src/features/)
  - BalanceCard reads from useAccounts()
  - TransactionFeed reads from useTransactions()
  - SpendingInsights reads from useSpendingByCategory()
    |
    v
UI Primitives (src/components/ui/)
  - Card, Badge, GradientText, EmojiReaction, Chart
  - Pure presentational, receive data via props
```

**Data flows one direction: JSON --> Hooks --> Features --> UI.**

No state management library needed for v1. React's built-in useState and useContext cover everything. The JSON data is static and read-once, so there is no server state to synchronize.

## Recommended Folder Structure

```
src/
  app/
    App.tsx              # Root component, providers, layout
    theme.ts             # Theme tokens (gradients, colors, spacing)
  components/
    ui/                  # Reusable primitives
      Card.tsx
      Badge.tsx
      GradientText.tsx
      EmojiReaction.tsx
      Button.tsx
    layout/              # Structural components
      Sidebar.tsx
      DashboardGrid.tsx
      Header.tsx
  features/
    balance/
      BalanceCard.tsx     # Account balance display
      BalanceCard.css     # or .module.css
    transactions/
      TransactionFeed.tsx # Transaction list
      TransactionItem.tsx # Single transaction row
      TransactionFilters.tsx # Category/date filters (future)
    insights/
      SpendingInsights.tsx # Chart container
      CategoryBreakdown.tsx # Per-category spending
      SpendingChart.tsx   # Chart visualization
  data/
    accounts.json        # Account balances, names
    transactions.json    # Transaction history
    categories.json      # Meme category definitions (emoji, label, color)
  hooks/
    useAccounts.ts
    useTransactions.ts
    useSpendingByCategory.ts
  utils/
    formatCurrency.ts    # Money formatting
    formatDate.ts        # Date formatting
    categoryHelpers.ts   # Category lookups
  types/
    account.ts
    transaction.ts
    category.ts
```

## Patterns to Follow

### Pattern 1: JSON Data as Single Source of Truth

All application data lives in `src/data/` as importable JSON files. Custom hooks wrap these imports and provide derived/computed data. This keeps data access centralized and makes the future migration to a real API a single-point change (swap JSON import for fetch call in the hook).

**Example:**
```typescript
// src/data/transactions.json
[
  {
    "id": "tx-001",
    "amount": -42.69,
    "category": "drip-budget",
    "merchant": "Supreme",
    "date": "2026-03-08",
    "emoji": "fire"
  }
]

// src/hooks/useTransactions.ts
import transactionsData from '../data/transactions.json';
import type { Transaction } from '../types/transaction';

export function useTransactions() {
  const transactions = transactionsData as Transaction[];

  const sorted = [...transactions].sort(
    (a, b) => new Date(b.date).getTime() - new Date(a.date).getTime()
  );

  return { transactions: sorted, total: sorted.length };
}
```

### Pattern 2: Presentational / Container Split

Feature components (containers) own data and logic. UI primitives own rendering. This makes the meme-themed UI skinnable and testable in isolation.

```typescript
// Feature component -- owns data
function BalanceCard() {
  const { balance, accountName } = useAccounts();
  return (
    <Card gradient="primary">
      <GradientText>{accountName}</GradientText>
      <CurrencyDisplay amount={balance} />
    </Card>
  );
}

// UI primitive -- pure presentation
function Card({ gradient, children }: CardProps) {
  return <div className={`card card--${gradient}`}>{children}</div>;
}
```

### Pattern 3: Theme Tokens for Meme Aesthetic

Define all visual personality (gradients, emoji mappings, fun copy) as theme tokens. This prevents meme-culture details from scattering across components and allows consistent personality.

```typescript
// src/app/theme.ts
export const theme = {
  gradients: {
    primary: 'linear-gradient(135deg, #667eea 0%, #764ba2 100%)',
    money: 'linear-gradient(135deg, #11998e 0%, #38ef7d 100%)',
    fire: 'linear-gradient(135deg, #f093fb 0%, #f5576c 100%)',
  },
  categories: {
    'drip-budget': { emoji: 'fire', label: 'Drip Budget', color: '#f5576c' },
    'food-coma': { emoji: 'pizza', label: 'Food Coma', color: '#38ef7d' },
    'main-character': { emoji: 'sparkles', label: 'Main Character Energy', color: '#667eea' },
  },
};
```

### Pattern 4: Responsive Layout with CSS Grid

Use CSS Grid for the dashboard layout. Mobile-first: single column that expands to sidebar + grid on desktop. No layout library needed for this scope.

```css
/* Mobile: single column */
.dashboard-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 1rem;
  padding: 1rem;
}

/* Desktop: sidebar + content */
@media (min-width: 768px) {
  .app-layout {
    display: grid;
    grid-template-columns: 260px 1fr;
  }
  .dashboard-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}
```

## Anti-Patterns to Avoid

### Anti-Pattern 1: Global State Store for Static Data
**What:** Using Redux/Zustand/Jotai to manage JSON data that never changes at runtime.
**Why bad:** Massive over-engineering. Adds complexity, boilerplate, and dependencies for data that is literally static imports.
**Instead:** Use custom hooks that import JSON directly. If you need derived state, compute it in the hook with useMemo.

### Anti-Pattern 2: Deeply Nested Component Trees
**What:** BalanceCard > BalanceWrapper > BalanceContent > BalanceAmount > BalanceText.
**Why bad:** Prop drilling hell, hard to debug, unnecessary re-renders, and makes the meme personality hard to maintain.
**Instead:** Keep component trees shallow (max 2-3 levels deep within a feature). Flatten where possible.

### Anti-Pattern 3: Mixing Data Shape with Presentation
**What:** Transaction components that directly reference JSON field names and transform data inline.
**Why bad:** When JSON shape changes (or you add a real API later), you fix it in 15 places.
**Instead:** Transform data once in the hook layer. Components receive clean, typed props.

### Anti-Pattern 4: CSS-in-JS for a Small Dashboard
**What:** Adding styled-components or Emotion for a single-page dashboard.
**Why bad:** Runtime overhead, bundle size, complexity -- all for a project that CSS Modules or vanilla CSS handles perfectly.
**Instead:** CSS Modules (`.module.css`) or plain CSS with BEM-style naming. Vite supports both out of the box with zero config.

## Build Order (Dependencies)

The architecture has clear dependency layers that dictate build order:

```
Phase 1: Foundation (no dependencies)
  |- Types (transaction.ts, account.ts, category.ts)
  |- JSON data files (accounts, transactions, categories)
  |- Theme tokens (gradients, colors, category config)
  |- UI primitives (Card, Badge, GradientText)

Phase 2: Data Layer (depends on Phase 1)
  |- Custom hooks (useAccounts, useTransactions, useSpendingByCategory)
  |- Utility functions (formatCurrency, formatDate)

Phase 3: Features (depends on Phase 2)
  |- BalanceCard (simplest -- one hook, one card)
  |- TransactionFeed (medium -- list rendering, categories)
  |- SpendingInsights (hardest -- needs chart library, data derivation)

Phase 4: Shell & Layout (depends on Phase 3)
  |- Dashboard grid layout
  |- Sidebar / navigation chrome
  |- Responsive breakpoints
  |- App-level composition (putting it all together)

Phase 5: Polish (depends on Phase 4)
  |- Micro-interactions / animations
  |- Meme personality layer (reactions, witty copy, easter eggs)
  |- Mobile refinement
```

**Why this order:**
- Types and data come first because everything depends on them
- UI primitives are independent of data, so they can be built in parallel with the data layer
- BalanceCard is the simplest feature (one data point, one component) -- build it first to validate the data-to-UI pipeline
- SpendingInsights comes last among features because it requires a charting solution, which is the most complex integration
- Layout comes after features because you need real content to design the grid around
- Polish is last because animations and personality enhancements layer on top of working features

## Scalability Considerations

| Concern | v1 (Dashboard only) | Future (Multi-page) | Notes |
|---------|---------------------|---------------------|-------|
| Routing | Not needed | Add React Router | App Shell already isolates content area |
| Data | JSON imports | Swap hooks to use fetch/React Query | Hook abstraction makes this a single-file change per entity |
| State | useState/useContext | Add Zustand if cross-page state needed | Only if multiple pages share mutable state |
| Auth | None | Add auth context + protected routes | App Shell is the right place for auth provider |
| Testing | Manual | Add Vitest + Testing Library | Feature/UI split makes unit testing straightforward |

## Sources

- [React Folder Structure in 5 Steps (2025) - Robin Wieruch](https://www.robinwieruch.de/react-folder-structure/)
- [Recommended Folder Structure for React 2025 - DEV Community](https://dev.to/pramod_boda/recommended-folder-structure-for-react-2025-48mc)
- [React Architecture Pattern and Best Practices in 2025 - GeeksforGeeks](https://www.geeksforgeeks.org/reactjs/react-architecture-pattern-and-best-practices/)
- [Let's Build a Financial Dashboard with React - Telerik](https://www.telerik.com/blogs/lets-build-a-financial-dashboard-with-react)
- [React Financial Dashboard Design Patterns - Oliver Triunfo](https://olivertriunfo.com/react-financial-dashboard-design-patterns/)
- [How to Structure a React Project in 2025 - DEV Community](https://dev.to/algo_sync/how-to-structure-a-react-project-in-2025-clean-scalable-and-practical-15j6)
- [Fintech Design Guide with Patterns that Build Trust (2026) - Eleken](https://www.eleken.co/blog-posts/modern-fintech-design-guide)
