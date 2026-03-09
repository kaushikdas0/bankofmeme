# Technology Stack

**Project:** Bank of Meme
**Researched:** 2026-03-10
**Overall Confidence:** HIGH

## Recommended Stack

### Core Framework

| Technology | Version | Purpose | Why | Confidence |
|------------|---------|---------|-----|------------|
| React | ^19.2 | UI framework | Stable, mature, the project spec requires it. React 19 brings improved hooks and concurrent rendering. | HIGH |
| Vite | ^7.3 | Build tool / dev server | Project spec requires it. Sub-millisecond HMR, native ESM, fastest DX in the ecosystem. | HIGH |
| TypeScript | ~5.9 | Type safety | Use the latest stable (5.9.3). TS 6.0 is RC-only as of today -- not production-ready yet. Strict mode enabled. | HIGH |

### Styling

| Technology | Version | Purpose | Why | Confidence |
|------------|---------|---------|-----|------------|
| Tailwind CSS | ^4.2 | Utility-first CSS | v4 is stable, up to 5x faster builds, zero-config with Vite, CSS-native with `@property` and cascade layers. Perfect for the gradient-heavy, vibrant aesthetic this project needs. | HIGH |
| tailwind-merge | ^3.0 | Tailwind class conflict resolution | Prevents class conflicts when composing component variants. Essential for any reusable component system with Tailwind. | HIGH |
| clsx | ^2.1 | Conditional className joining | 239B, industry standard. Combine with tailwind-merge in a `cn()` utility function. | HIGH |

### Animation

| Technology | Version | Purpose | Why | Confidence |
|------------|---------|---------|-----|------------|
| Motion (formerly Framer Motion) | ^12.35 | Micro-interactions, transitions, layout animations | The "fun meme" aesthetic demands buttery animations -- hover effects, number counters, card transitions. Motion uses Web Animations API for 120fps performance. Install as `motion`, import from `motion/react`. | HIGH |

### Data Visualization

| Technology | Version | Purpose | Why | Confidence |
|------------|---------|---------|-----|------------|
| Recharts | ^3.8 | Charts for spending insights | React-native component API (not a wrapper around a non-React lib). SVG-based so it's easy to style with the meme aesthetic. Simpler API than Nivo, lighter bundle. Perfect for the dashboard's bar/pie/line charts. | HIGH |

### Icons

| Technology | Version | Purpose | Why | Confidence |
|------------|---------|---------|-----|------------|
| Lucide React | latest | Icon system | 29M+ weekly downloads, tree-shakeable, lightest at scale, clean consistent stroke style. Dominant in the React ecosystem. Do NOT use react-icons (bloated bundle) or heroicons (smaller set). | HIGH |

### Routing

| Technology | Version | Purpose | Why | Confidence |
|------------|---------|---------|-----|------------|
| React Router | ^7.9 | Client-side routing | Even for a dashboard-only v1, routing provides clean URL structure for future pages. v7 simplified imports (just `react-router`, no `-dom` package). Lightweight for SPA use. | MEDIUM |

**Note:** For a single-page dashboard, routing is optional in v1. Include it because the cost is near-zero and the project spec mentions deferred pages (transactions, cards, etc.) that will need it.

### State Management

| Technology | Version | Purpose | Why | Confidence |
|------------|---------|---------|-----|------------|
| Zustand | ^5.0 | Global client state | 1KB minified. Dead-simple API. No boilerplate. Perfect for a frontend-only app managing theme state, filter state, mock user preferences. Overkill to use Redux for this scope. | HIGH |

**Note:** Since all data comes from JSON objects (no server), TanStack Query is unnecessary. Zustand + React's built-in `useState` covers everything.

### Testing

| Technology | Version | Purpose | Why | Confidence |
|------------|---------|---------|-----|------------|
| Vitest | ^4.0 | Unit / component testing | Native Vite integration, same config, same transform pipeline. No reason to use Jest with a Vite project. | HIGH |
| @testing-library/react | latest | Component testing utilities | Industry standard for testing React components by user behavior, not implementation details. | HIGH |

### Code Quality

| Technology | Version | Purpose | Why | Confidence |
|------------|---------|---------|-----|------------|
| ESLint | ^9.0 | Linting | Flat config format is now standard. Use with `eslint-plugin-react-hooks` and `eslint-plugin-react-refresh` (included in Vite template). | HIGH |
| Prettier | ^3.0 | Code formatting | Consistent formatting. Use `prettier-plugin-tailwindcss` to auto-sort Tailwind classes. | HIGH |

### Supporting Libraries

| Library | Version | Purpose | When to Use |
|---------|---------|---------|-------------|
| date-fns | ^4.0 | Date formatting | Transaction dates, "time ago" displays. Tree-shakeable, no moment.js. |
| @fontsource/* | latest | Self-hosted fonts | Load playful fonts (e.g., Inter, Space Grotesk) without Google Fonts GDPR concerns. |

## Alternatives Considered

| Category | Recommended | Alternative | Why Not |
|----------|-------------|-------------|---------|
| Styling | Tailwind CSS v4 | styled-components / CSS Modules | Tailwind is faster to build with, better DX with AI tools, CSS-in-JS has runtime overhead, CSS Modules lack the utility-first speed |
| Styling | Tailwind CSS v4 | shadcn/ui | shadcn is great but adds Radix UI dependency; this project needs custom meme-aesthetic components, not a design system. Can adopt specific shadcn patterns later if needed. |
| Charts | Recharts | Nivo | Nivo is more powerful but heavier bundle and steeper learning curve. Recharts covers bar/pie/line/area which is all a spending dashboard needs. |
| Charts | Recharts | Chart.js (react-chartjs-2) | Canvas-based, harder to style individual elements with the custom meme aesthetic. SVG (Recharts) is more flexible for custom theming. |
| State | Zustand | Redux Toolkit | Massive overkill for a frontend-only dashboard with JSON data. Zustand does the same job in 1/10th the code. |
| State | Zustand | Jotai | Both are excellent. Zustand's store pattern is more intuitive for dashboard-wide state (active filters, selected account, theme). Jotai's atomic model is better for form-heavy apps. |
| State | No TanStack Query | TanStack Query | No server/API calls. All data is JSON. Adding Query would be ceremony with no benefit. Add it when a real API exists. |
| Routing | React Router v7 | TanStack Router | React Router is more established, simpler for basic SPA routing. TanStack Router's type-safe advantages shine in larger apps with complex nested routes. |
| Icons | Lucide React | react-icons | react-icons bundles multiple icon packs, leading to bundle bloat. Lucide is lighter per-icon at scale and has a consistent visual style. |
| Animation | Motion | CSS animations only | CSS handles simple transitions fine, but the "meme personality" demands orchestrated animations (staggered lists, layout transitions, spring physics) that CSS alone cannot do cleanly. |
| Testing | Vitest | Jest | Jest requires separate configuration for Vite projects and has slower execution. Vitest shares Vite's config and transform pipeline natively. |

## What NOT to Use

| Technology | Why Not |
|------------|---------|
| Next.js | No SSR needed, no SEO requirements, adds server complexity for a frontend-only dashboard |
| create-react-app | Officially deprecated by React team as of Feb 2025 |
| Redux / Redux Toolkit | Boilerplate overhead for a simple dashboard with JSON data |
| Moment.js | Deprecated, massive bundle. Use date-fns instead |
| Sass/SCSS | Unnecessary with Tailwind v4's CSS-native approach |
| Emotion / styled-components | Runtime CSS-in-JS adds overhead, Tailwind is faster to develop with |
| Ant Design / Material UI | These impose their own design language. The meme aesthetic requires full custom control. |
| react-icons | Bundle size issues at scale. Lucide is lighter and more consistent. |
| TypeScript 6.0 RC | Not stable yet. Use 5.9.x for production reliability. |

## Project Scaffolding

```bash
# Scaffold the project
npm create vite@latest bankofmeme -- --template react-swc-ts

# Core dependencies
npm install react-router motion recharts zustand lucide-react tailwind-merge clsx date-fns

# Tailwind CSS v4 (Vite plugin)
npm install tailwindcss @tailwindcss/vite

# Dev dependencies
npm install -D vitest @testing-library/react @testing-library/jest-dom jsdom
npm install -D eslint prettier prettier-plugin-tailwindcss
```

**Why `react-swc-ts`?** SWC is a Rust-based compiler that's 20x faster than Babel for JSX transforms. Vite's SWC template gives you TypeScript + fast refresh out of the box.

## Key Configuration Notes

### Tailwind v4 with Vite
Tailwind v4 uses a Vite plugin instead of PostCSS. Add to `vite.config.ts`:
```typescript
import tailwindcss from '@tailwindcss/vite'

export default defineConfig({
  plugins: [react(), tailwindcss()],
})
```

Then in your CSS entry point, just:
```css
@import "tailwindcss";
```

No `tailwind.config.js` needed -- v4 uses CSS-native configuration with `@theme`.

### The `cn()` Utility
Create early -- used everywhere:
```typescript
// src/lib/utils.ts
import { type ClassValue, clsx } from 'clsx'
import { twMerge } from 'tailwind-merge'

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
```

### Zustand Store Pattern
```typescript
// src/stores/dashboard.ts
import { create } from 'zustand'

interface DashboardState {
  selectedPeriod: 'week' | 'month' | 'year'
  setSelectedPeriod: (period: 'week' | 'month' | 'year') => void
}

export const useDashboardStore = create<DashboardState>((set) => ({
  selectedPeriod: 'month',
  setSelectedPeriod: (period) => set({ selectedPeriod: period }),
}))
```

## Sources

- [React v19.2 Release](https://react.dev/blog/2025/10/01/react-19-2) -- React 19.2.4 is current stable
- [Vite Official Docs](https://vite.dev/guide/) -- Vite 7.3.x is current
- [TypeScript 6.0 RC Announcement](https://devblogs.microsoft.com/typescript/announcing-typescript-6-0-rc/) -- confirms 5.9.x is latest stable
- [Tailwind CSS v4.0 Announcement](https://tailwindcss.com/blog/tailwindcss-v4) -- v4.2.1 is current
- [Tailwind CSS v4 Guide 2026](https://devtoolbox.dedyn.io/blog/tailwind-css-v4-complete-guide)
- [Motion (Framer Motion) Docs](https://motion.dev/docs/react) -- v12.35.x is current
- [Recharts npm](https://www.npmjs.com/package/recharts) -- v3.8.0 is current
- [Zustand GitHub](https://github.com/pmndrs/zustand) -- v5.0.11 is current
- [Vitest 4.0 Release](https://vitest.dev/blog/vitest-4) -- v4.0.18 is current
- [Lucide React Bundle Cost Analysis](https://medium.com/codetodeploy/the-hidden-bundle-cost-of-react-icons-why-lucide-wins-in-2026-1ddb74c1a86c) -- 29M+ weekly downloads
- [React Libraries for 2025](https://www.robinwieruch.de/react-libraries/)
- [Best React Chart Libraries 2025](https://blog.logrocket.com/best-react-chart-libraries-2025/)
- [React Router v7 Changelog](https://reactrouter.com/changelog)
