# Phase 1: Foundation - Context

**Gathered:** 2026-03-10
**Status:** Ready for planning

<domain>
## Phase Boundary

Design system (gradient theming, typography, icons, reusable atoms/molecules), typed data layer with mock banking data and hooks, and mobile-only layout shell (max-width centered on desktop). This phase builds everything needed for Phase 2 to assemble dashboard features on top of.

</domain>

<decisions>
## Implementation Decisions

### Visual Identity & Gradients
- Sunset gradient palette: warm oranges, magentas, deep purples on a deep purple base
- Gradients used on background only — UI elements (cards, buttons) are frosted glass or solid
- Frosted glass surface treatment: semi-transparent cards/elements with backdrop blur, gradient shows through subtly
- 3 gradient mood variants as tokens: default sunset (orange→magenta→purple), cooler night (purple→blue), warm glow (orange→gold) — Phase 3 will animate transitions between them

### Meme Category System
- 6 spending categories with internet culture names:
  - Drip Budget 👑 — Fashion & shopping
  - Vibe Tax 🎵 — Entertainment & subscriptions
  - Adulting Tax 💸 — Bills, rent, boring stuff
  - Munch Fund 🍕 — Food & dining
  - Touch Grass 🌿 — Travel & outdoors
  - Main Character ✨ — Self-care & personal
- Custom SVG icons for each category (not emoji) — bespoke, matches gradient theme
- Each category gets a unique accent color from a curated set (distinct from each other for chart/list scannability)

### Typography & Trust Hierarchy
- Display font: Quicksand — geometric, playful, very rounded, matches the bubbly/fun personality
- Financial numbers font: Inter — clean, professional, excellent number rendering
- Trust hierarchy enforced: Quicksand for headings, labels, copy, category names; Inter for all currency values, amounts, balances
- This contrast is intentional — meme personality in the copy, professional clarity in the money

### Component Density & Style
- Very rounded corners throughout: 16-20px radius on cards/containers, fully rounded buttons/badges
- Spacious layout: generous padding, breathing room between elements — premium feel, easy to scan
- Buttons: frosted glass style (semi-transparent with backdrop blur) — consistent with card surface treatment
- Category badges in transaction lists: colored circles with category accent color background (subtle opacity) and SVG icon inside
- Category name shown as small text label below merchant name

### Claude's Discretion
- Exact color hex values for each category accent color
- Typography scale sizes (heading/body/caption)
- Spacing scale values
- SVG icon design style (line vs fill, weight)
- Empty state and loading state designs
- Navigation placeholder style in app shell

</decisions>

<specifics>
## Specific Ideas

- The app should feel like "golden hour vibes" — warm, aspirational, sunset energy
- Category names use internet culture that's recognizable but not too absurd — wink not shout
- Frosted glass should let the gradient show through enough to feel layered, not just "gray cards"
- Financial numbers in Inter should feel grounded and trustworthy against Quicksand's playfulness — the contrast IS the brand

</specifics>

<code_context>
## Existing Code Insights

### Reusable Assets
- None — blank slate, no existing components or utilities

### Established Patterns
- None yet — Phase 1 establishes all patterns (atomic design, hooks-only data access, cents-based currency)

### Integration Points
- Project has a `next-env.d.ts` but CLAUDE.md specifies React + Vite — project initialization (Vite setup) is part of this phase
- `src/` directory exists but is empty (only empty `app/` subfolder)

</code_context>

<deferred>
## Deferred Ideas

None — discussion stayed within phase scope

</deferred>

---

*Phase: 01-foundation*
*Context gathered: 2026-03-10*
