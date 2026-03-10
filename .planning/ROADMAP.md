# Roadmap: Bank of Meme

## Overview

Bank of Meme ships in three phases: first a design system, data layer, and mobile-only layout shell (max-width on desktop); then the three core dashboard features (balance, transactions, insights) built on that foundation; and finally a polish pass that adds micro-animations and visual delight. Each phase delivers a coherent, verifiable capability.

## Phases

**Phase Numbering:**
- Integer phases (1, 2, 3): Planned milestone work
- Decimal phases (2.1, 2.2): Urgent insertions (marked with INSERTED)

Decimal phases appear between their surrounding integers in numeric order.

- [ ] **Phase 1: Foundation** - Design system, data layer, and mobile-only layout shell
- [ ] **Phase 2: Dashboard** - Balance card, transaction feed, and spending insights
- [ ] **Phase 3: Polish** - Micro-animations, celebratory effects, and gradient dynamics

## Phase Details

### Phase 1: Foundation
**Goal**: The app has a complete design system with gradient theming, a typed data layer with mock banking data, reusable UI components, and a mobile-only layout shell (max-width centered on desktop) -- everything needed to build features on top of
**Depends on**: Nothing (first phase)
**Requirements**: DS-01, DS-02, DS-03, DS-04, DS-05, DS-06, DS-07, DS-08, DATA-01, DATA-02, DATA-03, DATA-04, LAY-01, LAY-02, LAY-03
**Success Criteria** (what must be TRUE):
  1. Running `npm run dev` opens a mobile-only app shell with header and navigation placeholder, max-width centered on desktop
  2. Reusable atom components (Button, Badge, Avatar, Tag) and molecule components (Card, StatCard, ListItem, ChartContainer) render with gradient theme colors and consistent typography
  3. Custom hooks (e.g., useAccounts, useTransactions) return typed mock banking data -- no component imports JSON directly
  4. Currency values format correctly via a shared utility (e.g., $1,234.56) and financial numbers render with professional clarity distinct from decorative text
  5. Custom meme-inspired category icons exist for all spending categories and the app uses a display font matching Gen-Z personality
**Plans**: TBD

Plans:
- [ ] 01-01: TBD
- [ ] 01-02: TBD
- [ ] 01-03: TBD

### Phase 2: Dashboard
**Goal**: Users see a complete banking dashboard with their account balance, recent transactions with meme categories, and spending insights with visual charts
**Depends on**: Phase 1
**Requirements**: DASH-01, DASH-02, DASH-03, TXN-01, TXN-02, TXN-03, TXN-04, INS-01, INS-02, INS-03
**Success Criteria** (what must be TRUE):
  1. A balance hero card displays the total account balance with proper currency formatting and an animated counter effect on load
  2. An income vs. expenses summary is visible on the dashboard showing a visual comparison of the two
  3. A list of the 10 most recent transactions is visible, each showing amount, merchant, date, meme category name (e.g., "Drip Budget"), and a category icon from the custom icon library
  4. A donut/pie chart breaks down spending by meme category, using gradient colors from the theme
  5. A streak tracker shows savings goal progress with visual rewards
**Plans**: TBD

Plans:
- [ ] 02-01: TBD
- [ ] 02-02: TBD

### Phase 3: Polish
**Goal**: The dashboard feels alive and delightful with spring-physics animations, celebratory effects, and dynamic gradient backgrounds
**Depends on**: Phase 2
**Requirements**: POL-01, POL-02, POL-03, POL-04
**Success Criteria** (what must be TRUE):
  1. Interactive elements (buttons, cards, list items) respond to interaction with spring-physics micro-animations
  2. Positive financial events (e.g., savings streak milestone) trigger celebratory animations (confetti, sparkle, etc.)
  3. Background gradients shift colors dynamically rather than being static
  4. Page load shows a smooth staggered entry animation where dashboard sections appear sequentially
**Plans**: TBD

Plans:
- [ ] 03-01: TBD

## Progress

**Execution Order:**
Phases execute in numeric order: 1 -> 2 -> 3

| Phase | Plans Complete | Status | Completed |
|-------|----------------|--------|-----------|
| 1. Foundation | 0/3 | Not started | - |
| 2. Dashboard | 0/2 | Not started | - |
| 3. Polish | 0/1 | Not started | - |
