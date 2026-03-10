# Bank of Meme

## Project Overview

Meme-inspired Gen-Z banking dashboard. Frontend-only (React + Vite), all data from JSON objects. Mobile-only layout with max-width on desktop.

## MCP-Driven SDLC

This project uses a full MCP-driven software development lifecycle. Each phase of development has specific tools that MUST be used at the right moments.

### 1. GitHub Issues — Requirements & Tracking

All functional requirements MUST be tracked as GitHub Issues via `gh` CLI.

**When planning any phase:**
- Run `gh issue list` to check for open issues before planning
- Consolidate existing issues into the plan — never ignore open issues
- If REQUIREMENTS.md has items not yet in GitHub Issues, create them
- Label issues by phase: `phase-1`, `phase-2`, `phase-3`
- Label issues by type: `feature`, `bug`, `design-system`, `polish`

**When executing:**
- Reference issue numbers in commit messages (e.g., `feat: balance card (#12)`)
- Close issues via commits when the requirement is met (`fixes #12`)
- If new work is discovered during execution, create a GitHub Issue for it

**When a phase completes:**
- Verify all phase-related issues are closed
- Any remaining open issues should be noted in verification
- Create a GitHub Release via `gh release create` with changelog from closed issues

### 2. Stitch MCP — Screen Design & Ideation

Before building any NEW screen or major UI section:

1. Use Stitch MCP (`mcp__stitch__generate_screen_from_text`) to generate screen structure/layout ideation
2. Reference our existing component library (atoms/molecules from `/src/components/`)
3. Reference our design tokens and theme from the codebase
4. Use `mcp__stitch__generate_variants` to explore alternative layouts
5. Use Stitch output as structural guidance — actual implementation uses our own components and tokens
6. Do NOT copy Stitch output verbatim — it informs structure, we build with our system

**When to use Stitch:**
- New screens or pages
- Major layout changes to existing screens
- New complex component compositions (organisms)
- Exploring multiple layout options before committing to one

**When NOT to use Stitch:**
- Bug fixes, animation/polish work, minor layout tweaks

### 3. IDE Diagnostics — Continuous Type Safety

After writing or editing any TypeScript file:

1. Run `mcp__ide__getDiagnostics` on the changed file
2. Fix ALL TypeScript errors before moving to the next task
3. Zero diagnostics = green light to continue

**This is non-negotiable.** TypeScript errors compound. Catch them at the source.

### 4. Playwright — Automated Testing & Validation

After any feature is built and before human UAT:

**Functional Testing:**
1. Write Playwright tests that validate the feature's success criteria
2. Run tests on mobile viewport (390x844 — iPhone 14 Pro)
3. Test on desktop viewport (1280x800 with max-width container)
4. Only mark feature as ready for UAT after all tests pass

**Visual Regression:**
1. Capture baseline screenshots for every major component/screen state
2. Store screenshots in `tests/screenshots/` as reference
3. On any UI change, capture new screenshots and compare
4. Flag visual differences for review

**Accessibility Audit:**
1. Run axe-core accessibility checks via Playwright on every screen
2. Zero critical/serious violations required before UAT
3. Test keyboard navigation on interactive elements
4. Verify color contrast meets WCAG AA (especially important with gradients)

**Performance Budget:**
1. After each phase, run Lighthouse via Playwright
2. Performance targets:
   - First Contentful Paint: < 1.5s
   - Largest Contentful Paint: < 2.5s
   - Total Bundle Size: < 500KB gzipped
   - No layout shifts (CLS < 0.1)
3. Fail the phase if targets are missed

**Test naming:** `tests/[feature].spec.ts` (e.g., `tests/balance-card.spec.ts`)

### 5. Context7 — Library Documentation

When using any library API for the first time or when unsure about usage:

1. Look up current docs via Context7 MCP before writing code
2. Never rely on training data for library APIs — always verify
3. Especially important for: Tailwind v4, Motion v12, Recharts v3

### 6. README — Living Feature Log

After any feature is built and committed, update `README.md`:

1. Add the feature to the `## Features` table in README.md
2. Format: `| Feature Name | One-liner description | Phase |`
3. Keep features in build order (oldest first)
4. This happens BEFORE the phase PR — the README is always current

The README features table is the public-facing record of what the app can do right now.

### 7. GitHub PRs — Code Review Gates

At the end of each phase:

1. Create a feature branch for the phase work (if not already on one)
2. Create a PR via `gh pr create` with:
   - Summary of what was built
   - List of issues closed
   - Playwright test results summary
   - Performance metrics
   - Screenshots of the UI
3. PR serves as the phase completion record

### SDLC Flow Summary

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

## Tech Stack

- React 19 + Vite + TypeScript
- Tailwind CSS v4
- Motion (Framer Motion) for animations
- Recharts for charts
- Zustand for state (if needed)
- Playwright for testing
- No backend — all data from JSON

## Code Conventions

- Mobile-only layout, max-width container centered on desktop
- Atomic design: atoms → molecules → organisms
- Data access through custom hooks only (never import JSON directly in components)
- Currency values stored as integer cents, formatted via shared utility
- Trust hierarchy: financial numbers always render with professional clarity
- Meme personality lives in copy, categories, and decorative elements — never in the numbers
