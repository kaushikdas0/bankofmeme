# Requirements: Bank of Meme

**Defined:** 2026-03-10
**Core Value:** Gen-Z users see their money in a way that's actually fun — a dashboard that feels like scrolling their favorite app, not visiting a boring bank.

## v1 Requirements

Requirements for initial release. Each maps to roadmap phases.

### Design System

- [ ] **DS-01**: App uses a custom display font that matches meme/Gen-Z personality
- [ ] **DS-02**: Color theme with gradient token system (primary, secondary, accent, semantic colors)
- [ ] **DS-03**: Design tokens following atomic design (atoms, molecules, organisms)
- [ ] **DS-04**: Custom icon library with meme-inspired icons for spending categories
- [ ] **DS-05**: Typography scale with consistent heading/body/caption sizes
- [ ] **DS-06**: Reusable atom components (Button, Badge, Avatar, Tag)
- [ ] **DS-07**: Reusable molecule components (Card, StatCard, ListItem, ChartContainer)
- [ ] **DS-08**: Gradient theme system with dynamic color-shifting capability

### Data Layer

- [ ] **DATA-01**: TypeScript types/interfaces for all data models (accounts, transactions, categories)
- [ ] **DATA-02**: JSON data fixtures with realistic mock banking data
- [ ] **DATA-03**: Data service abstraction layer (hooks, not direct JSON imports)
- [ ] **DATA-04**: Currency formatting utility using Intl.NumberFormat with integer-cents storage

### Dashboard — Balance

- [ ] **DASH-01**: Balance hero card showing total account balance with currency formatting
- [ ] **DASH-02**: Animated counter effect when balance value loads or changes
- [ ] **DASH-03**: Income vs expenses summary with visual comparison

### Dashboard — Transactions

- [ ] **TXN-01**: Recent transactions list showing last 10 transactions
- [ ] **TXN-02**: Each transaction shows amount, merchant, date, and meme category
- [ ] **TXN-03**: Meme-inspired spending categories with fun names ("Drip Budget", "Adulting Tax", etc.)
- [ ] **TXN-04**: Category icons from custom icon library for each transaction type

### Dashboard — Insights

- [ ] **INS-01**: Spending breakdown donut/pie chart by category
- [ ] **INS-02**: Chart uses meme category names and gradient colors from theme
- [ ] **INS-03**: Streak tracker showing savings goal progress with visual rewards

### Polish & Animation

- [ ] **POL-01**: Spring physics micro-animations on interactive elements
- [ ] **POL-02**: Celebratory micro-animations for positive financial events
- [ ] **POL-03**: Dynamic gradient backgrounds that shift colors
- [ ] **POL-04**: Smooth page load animations with staggered entry

### Layout & Responsive

- [ ] **LAY-01**: Mobile-only layout with max-width container (centers on desktop, no responsive breakpoints)
- [ ] **LAY-02**: Dashboard shell/layout with app header and navigation placeholder
- [ ] **LAY-03**: Trust hierarchy — financial numbers always render with professional clarity

## v2 Requirements

Deferred to future release. Tracked but not in current roadmap.

### Meme Personality

- **MEME-01**: Vibe-based financial health indicator ("Thriving" to "Down Bad")
- **MEME-02**: Roast/hype commentary on spending patterns
- **MEME-03**: Emoji reactions on individual transactions

### Extended Dashboard

- **EXT-01**: Full transaction history page with search and filters
- **EXT-02**: Card management (virtual/physical cards)
- **EXT-03**: Quick actions (send money, add funds, pay bills)
- **EXT-04**: Profile and settings page
- **EXT-05**: Notifications system

## Out of Scope

| Feature | Reason |
|---------|--------|
| Backend / API integration | Frontend-only with JSON data for now |
| Authentication / login | No user accounts in v1 |
| Real payments / transfers | Frontend prototype, no real banking |
| Dark mode | Would dilute the vibrant gradient brand identity |
| Server-side rendering | React + Vite, no SSR needed |

## Traceability

Which phases cover which requirements. Updated during roadmap creation.

| Requirement | Phase | Status |
|-------------|-------|--------|
| DS-01 | Phase 1 | Pending |
| DS-02 | Phase 1 | Pending |
| DS-03 | Phase 1 | Pending |
| DS-04 | Phase 1 | Pending |
| DS-05 | Phase 1 | Pending |
| DS-06 | Phase 1 | Pending |
| DS-07 | Phase 1 | Pending |
| DS-08 | Phase 1 | Pending |
| DATA-01 | Phase 1 | Pending |
| DATA-02 | Phase 1 | Pending |
| DATA-03 | Phase 1 | Pending |
| DATA-04 | Phase 1 | Pending |
| LAY-01 | Phase 1 | Pending |
| LAY-02 | Phase 1 | Pending |
| LAY-03 | Phase 1 | Pending |
| DASH-01 | Phase 2 | Pending |
| DASH-02 | Phase 2 | Pending |
| DASH-03 | Phase 2 | Pending |
| TXN-01 | Phase 2 | Pending |
| TXN-02 | Phase 2 | Pending |
| TXN-03 | Phase 2 | Pending |
| TXN-04 | Phase 2 | Pending |
| INS-01 | Phase 2 | Pending |
| INS-02 | Phase 2 | Pending |
| INS-03 | Phase 2 | Pending |
| POL-01 | Phase 3 | Pending |
| POL-02 | Phase 3 | Pending |
| POL-03 | Phase 3 | Pending |
| POL-04 | Phase 3 | Pending |

**Coverage:**
- v1 requirements: 29 total
- Mapped to phases: 29
- Unmapped: 0

---
*Requirements defined: 2026-03-10*
*Last updated: 2026-03-10 after roadmap creation*
