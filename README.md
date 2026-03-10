# Bank of Meme 🏦

A meme-inspired banking dashboard built for Gen-Z. Full meme mode — emoji, internet culture, fun spending categories like "Drip Budget" and "Adulting Tax." Frontend-only, all data from JSON, designed mobile-first.

This isn't your parents' banking app. It's what happens when internet culture meets fintech.

---

## What We're Building

A single-screen banking dashboard where Gen-Z users can:

- **See their money** — Balance hero card with animated counters
- **Track spending** — Recent transactions with meme-inspired categories and custom icons
- **Understand habits** — Spending breakdown donut chart with gradient colors
- **Stay motivated** — Savings streak tracker with visual rewards
- **Feel the vibe** — Spring animations, celebratory effects, dynamic gradient backgrounds

All powered by JSON data — no backend, no auth, just pure frontend craft.

### Design Philosophy

| Principle | What it means |
|-----------|--------------|
| **Trust hierarchy** | Financial numbers always look professional. Meme energy lives in copy, categories, and decorative elements — never in the numbers. |
| **Atomic design** | Atoms → Molecules → Organisms. Custom component library with design tokens. |
| **Mobile-only** | One layout, max-width centered on desktop. No responsive breakpoint complexity. |
| **Full meme mode** | Not a skin applied later — the personality is baked into category names, copy, and health indicators from day one. |

### Tech Stack

| Layer | Choice | Why |
|-------|--------|-----|
| Framework | React 19 + Vite | Fast builds, no SSR needed |
| Language | TypeScript | Type safety across the entire data layer |
| Styling | Tailwind CSS v4 | Utility-first, gradient-native, zero config with Vite plugin |
| Animation | Motion (Framer Motion) | Spring physics, layout animations, 120fps via Web Animations API |
| Charts | Recharts | SVG-based, React-native API, easy to theme with meme colors |
| State | Zustand | 1KB, zero boilerplate (if needed) |
| Testing | Playwright | Functional, visual regression, accessibility, performance |
| Data | JSON fixtures | Service layer abstraction — ready for API migration later |

---

## How We're Building It

This project is an example of a **fully MCP-driven SDLC** — every phase of development is powered by specialized tools that automate planning, design, validation, and shipping.

### The Powerups

We use [Claude Code](https://docs.anthropic.com/en/docs/claude-code) with the [GSD workflow](https://github.com/get-shit-done-ai/gsd) and layer on MCP (Model Context Protocol) servers that plug into every stage of development:

#### 1. GSD — Project Orchestration

The backbone. Handles the full lifecycle from idea to shipped code:

```
/gsd:new-project    → Deep questioning, research, requirements, roadmap
/gsd:plan-phase N   → Break phase into executable plans
/gsd:execute-phase N → Build with atomic commits and state tracking
/gsd:verify-work    → Validate features against success criteria
```

Every phase produces artifacts in `.planning/` — research docs, requirements with traceability, roadmaps with success criteria, and verification reports.

#### 2. GitHub Issues — Requirements as Code

All functional requirements live as GitHub Issues, not just docs.

```bash
# Planning reads the backlog
gh issue list --label "phase-1"

# Commits close issues automatically
git commit -m "feat: balance hero card (fixes #12)"

# Phase completion = all issues closed
gh issue list --state closed --label "phase-1"
```

Labels: `phase-1`, `phase-2`, `phase-3`, `feature`, `bug`, `design-system`, `polish`

#### 3. Stitch MCP — AI Screen Design

Before building any new screen, we use Stitch to ideate structure and explore layouts:

```
Stitch MCP → Generate screen structure from text description
           → Generate layout variants to compare
           → Pick best → Build with our own component library
```

Stitch informs structure. We build with our atoms, molecules, and tokens. No copy-paste.

#### 4. IDE Diagnostics MCP — Continuous Type Safety

After every TypeScript file edit, IDE diagnostics run automatically:

```
Edit file → mcp__ide__getDiagnostics → Fix errors immediately
```

Zero TypeScript errors at all times. Errors compound — we catch them at the source.

#### 5. Playwright — Four-Layer Validation

Every feature goes through four automated checks before human UAT:

| Layer | What it checks | Tool |
|-------|---------------|------|
| **Functional** | Features work as specified | Playwright tests |
| **Visual Regression** | UI looks correct, no unexpected changes | Screenshot comparison |
| **Accessibility** | WCAG AA compliance, keyboard nav, color contrast | axe-core via Playwright |
| **Performance** | FCP < 1.5s, LCP < 2.5s, bundle < 500KB, CLS < 0.1 | Lighthouse via Playwright |

```bash
# Run all tests
npx playwright test

# Mobile viewport (390x844 — iPhone 14 Pro)
# Desktop viewport (1280x800 with max-width)
```

#### 6. Context7 MCP — Live Documentation

Never trust training data for library APIs. Context7 looks up the actual current docs:

```
Using Tailwind v4 API? → Context7 verifies the correct syntax
Using Recharts v3?     → Context7 confirms the component props
Using Motion v12?      → Context7 checks the animation API
```

#### 7. GitHub PRs & Releases — Phase Gates

Each phase ships through a PR with full context:

```bash
# Phase completion creates a PR
gh pr create --title "Phase 1: Foundation" --body "..."

# After UAT approval, create a release
gh release create v0.1.0 --notes "..."
```

PRs include: summary, closed issues, test results, performance metrics, and UI screenshots.

### The Full Flow

```
┌─────────────────────────────────────────────────────────┐
│                    PHASE LIFECYCLE                       │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  PLAN                                                   │
│  ├─ gh issue list → consolidate backlog                 │
│  ├─ Context7 → research library APIs                    │
│  └─ Create missing GitHub Issues                        │
│                                                         │
│  DESIGN (new screens only)                              │
│  ├─ Stitch MCP → generate screen structure              │
│  ├─ Stitch MCP → generate variants                      │
│  └─ Pick best layout → build with our components        │
│                                                         │
│  BUILD                                                  │
│  ├─ Write code                                          │
│  ├─ IDE Diagnostics → fix TS errors immediately         │
│  ├─ Commit with issue refs (fixes #N)                   │
│  ├─ Update README.md features table                     │
│  └─ Repeat                                              │
│                                                         │
│  VALIDATE                                               │
│  ├─ Playwright → functional tests                       │
│  ├─ Playwright → visual regression screenshots          │
│  ├─ Playwright → accessibility audit (axe-core)         │
│  ├─ Playwright → performance budget (Lighthouse)        │
│  └─ All green → ready for human UAT                     │
│                                                         │
│  SHIP                                                   │
│  ├─ gh pr create → phase PR with full summary           │
│  ├─ Human UAT → final sign-off                          │
│  ├─ Merge PR                                            │
│  └─ gh release create → changelog from closed issues    │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

---

## Project Structure

```
bankofmeme/
├── src/
│   ├── components/
│   │   ├── atoms/          # Button, Badge, Avatar, Tag
│   │   ├── molecules/      # Card, StatCard, ListItem, ChartContainer
│   │   └── organisms/      # BalanceCard, TransactionFeed, SpendingChart
│   ├── hooks/              # useAccounts, useTransactions, useCategories
│   ├── data/
│   │   ├── fixtures/       # JSON mock data
│   │   ├── types/          # TypeScript interfaces
│   │   └── services/       # Data service abstraction
│   ├── theme/              # Design tokens, gradients, typography
│   ├── icons/              # Custom meme category icons
│   ├── utils/              # Currency formatter, helpers
│   └── App.tsx             # Dashboard layout
├── tests/                  # Playwright test suites
│   ├── screenshots/        # Visual regression baselines
│   └── *.spec.ts           # Feature tests
├── .planning/              # GSD planning artifacts
│   ├── PROJECT.md
│   ├── REQUIREMENTS.md
│   ├── ROADMAP.md
│   ├── STATE.md
│   └── research/
├── CLAUDE.md               # AI workflow conventions
└── README.md               # You are here
```

---

## Features

<!-- This table is updated automatically as features are built. -->

| Feature | Description | Phase |
|---------|-------------|-------|
| *Nothing shipped yet* | *Building Phase 1...* | — |

---

## Roadmap

| Phase | What | Requirements |
|-------|------|-------------|
| **1. Foundation** | Design system, data layer, mobile layout shell | 15 requirements |
| **2. Dashboard** | Balance card, transactions, spending insights, streaks | 10 requirements |
| **3. Polish** | Spring animations, celebrations, dynamic gradients | 4 requirements |

**29 total requirements** tracked as GitHub Issues with full traceability.

---

## Getting Started

```bash
# Install dependencies
npm install

# Start dev server
npm run dev

# Run tests
npx playwright test

# Check open issues
gh issue list
```

---

## License

MIT

---

*Built with Claude Code + GSD + MCP. An example of AI-native software development.*
