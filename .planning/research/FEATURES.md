# Feature Landscape

**Domain:** Gen-Z meme-inspired banking dashboard (frontend-only, JSON data)
**Researched:** 2026-03-10

## Table Stakes

Features users expect from any banking dashboard. Missing any of these and the product feels broken or unfinished.

| Feature | Why Expected | Complexity | Notes |
|---------|--------------|------------|-------|
| **Account balance hero card** | First thing every user looks for. Big, prominent, unmissable. | Low | Single JSON field, large typography, gradient background. This IS the dashboard. |
| **Recent transactions list** | Users need to verify "did that charge go through?" Every banking app has this. | Low | Scrollable list from JSON array. 5-10 items visible, category icons, amounts, dates. |
| **Spending category breakdown** | Users expect to see WHERE their money goes. Donut/pie chart is the standard pattern. | Medium | Donut chart with 5-6 categories max (more than 5 segments = use a bar chart instead). Color-coded segments matching category icons. |
| **Income vs. expenses summary** | "Am I spending more than I make?" is the fundamental question. | Low | Two numbers or a simple bar comparison. Can be part of the balance hero card area. |
| **Responsive / mobile-first layout** | 89% of Gen-Z interact with banking via smartphone. Desktop is secondary. | Medium | CSS grid/flexbox responsive layout. Mobile breakpoint is the primary design target. |
| **Visual hierarchy with clear typography** | Gen-Z expects clean, scannable interfaces. Cognitive load = bounce. | Low | Large balance number, medium transaction amounts, small metadata. Standard fintech pattern. |
| **Time period context** | Users need to know "this month" vs "last month" vs "all time" for any numbers shown. | Low | Label or toggle showing the active time period for displayed data. |

## Differentiators

Features that make Bank of Meme feel distinctly different from Revolut, Cash App, or any other fintech dashboard. These are where the meme identity lives.

| Feature | Value Proposition | Complexity | Notes |
|---------|-------------------|------------|-------|
| **Meme spending categories** | Instead of "Food & Drink" use "Drip Budget", "Treat Yo Self", "Adulting Tax", "Side Quest Funding". This IS the brand. | Low | Rename standard categories in JSON data. Custom icons/emoji for each. Zero technical complexity, massive personality impact. |
| **Emoji reactions on transactions** | Let users react to their own spending with emoji. "Oof", fire emoji, skull emoji on transactions. Feels like scrolling social media. | Medium | Emoji picker per transaction item, stored in local state or JSON. Micro-interaction animations on select. |
| **Vibe-based financial health indicator** | Instead of a boring "financial health score", show a meme-scale mood: "Thriving", "Vibing", "Surviving", "Down Bad". Visual character or emoji changes with status. | Medium | Map a calculated score from JSON data to 4-5 mood tiers. Each tier gets a unique illustration/emoji/gradient. |
| **Celebratory micro-animations** | Confetti when savings go up, dramatic screen shake on big purchases, sparkles on positive balance. Dopamine banking in action. | Medium | CSS/Framer Motion animations triggered by data conditions. Lightweight but high-impact. |
| **Roast / hype transaction commentary** | Auto-generated witty one-liners on transactions: "Another coffee? At this point you're funding their retirement." or "Savings up 12%? Main character energy." | Medium | Pre-written copy mapped to transaction categories and amounts in JSON. No AI needed -- template strings with thresholds. |
| **Streak tracker** | "You've saved money 5 weeks in a row -- streak mode!" with fire emoji. Gamification that Gen-Z already understands from Snapchat/Duolingo. | Low | Calculate consecutive positive weeks from JSON data. Display as a badge/counter with flame icon. |
| **Gradient theme that shifts with balance** | Warm/vibrant gradients when finances are healthy, cooler/muted when spending is high. The dashboard literally reflects your financial mood. | Medium | CSS custom properties driven by a balance-to-threshold calculation. Smooth transitions between states. |
| **Meme-of-the-day or quote rotation** | Rotating meme references or financial wisdom in meme format. "Compound interest is just money having babies" etc. | Low | Array of strings in JSON, random or daily rotation. Simple but adds personality on every visit. |
| **Spending leaderboard (mock)** | "You spent less on food than 73% of users your age." Even with mock data, the social comparison format feels native to Gen-Z. | Low | Static percentile values in JSON. No real backend needed -- it's a dashboard display element. |

## Anti-Features

Features to deliberately NOT build. These would bloat scope, break the meme identity, or duplicate what's explicitly out of scope.

| Anti-Feature | Why Avoid | What to Do Instead |
|--------------|-----------|-------------------|
| **Real authentication / login** | Out of scope per PROJECT.md. Adds massive complexity (auth flows, security, state management) for zero dashboard value. | Show a mock user profile in the header. Hard-coded "user" in JSON. |
| **Transaction search / filtering** | This is a Transactions Page feature, explicitly deferred. Dashboard shows recent activity only. | Show the 5-8 most recent transactions. A "View All" button can exist but go nowhere in v1. |
| **Settings / preferences panel** | Out of scope. Settings pages are utility, not personality. | Hard-code all preferences. If theme variants exist, make them data-driven in JSON. |
| **Real-time data updates / WebSocket** | No backend exists. Simulating real-time adds complexity with no payoff for a JSON-driven prototype. | Static JSON data that looks current. Use realistic dates relative to "today". |
| **Complex chart interactions** | Zoomable/pannable/drillable charts add charting library weight and interaction complexity. Overkill for a dashboard. | Simple donut chart and maybe one bar/line chart. Tooltips on hover are enough interactivity. |
| **Notification system** | Notifications require state management, a bell icon with badge counts, read/unread tracking. Feature creep for dashboard-only scope. | The "roast commentary" on transactions serves the same engagement purpose without notification infrastructure. |
| **Onboarding / tutorial flow** | No auth means no "first time" detection. The dashboard should be self-explanatory through good design. | Make the UI intuitive enough that no tutorial is needed. Meme copy serves as implicit guidance. |
| **Dark mode toggle** | Adds CSS complexity and a settings mechanism. Pick one theme and commit to it. | Design one strong gradient-based theme. If the brand is vibrant gradients, dark mode dilutes the identity. |
| **Card management / virtual cards** | Explicitly out of scope. Entire feature domain with its own UX patterns. | Maybe show a mock card visual as a decorative element, not a functional feature. |
| **Send money / P2P payments** | Explicitly out of scope. Requires forms, validation, confirmation flows. | Not even a mock. This is a v2+ concern. |

## Feature Dependencies

```
Account Balance Hero Card (standalone -- no dependencies)
    |
    v
Recent Transactions List (needs: transaction JSON data structure)
    |
    +---> Emoji Reactions (needs: transactions rendered first)
    +---> Roast/Hype Commentary (needs: transactions rendered first)
    +---> Meme Spending Categories (needs: category field in transaction data)

Spending Category Breakdown Chart (needs: category data from transactions JSON)
    |
    +---> Gradient Theme Shift (needs: calculated spending totals)

Vibe-Based Health Indicator (needs: balance + spending calculations)
    |
    +---> Celebratory Micro-Animations (needs: health state to trigger)

Streak Tracker (needs: weekly savings data in JSON)

Spending Leaderboard Mock (standalone -- static JSON)

Meme-of-the-Day (standalone -- string array)

Income vs. Expenses Summary (needs: income + expense totals from JSON)
```

## MVP Recommendation

**Build first (table stakes + highest-impact differentiators):**

1. **Account balance hero card** -- the anchor of the entire dashboard, zero complexity
2. **Recent transactions list with meme categories** -- table stakes meets brand identity in one feature
3. **Spending category breakdown (donut chart)** -- visual proof the dashboard is useful, not just fun
4. **Vibe-based financial health indicator** -- the single most "Bank of Meme" feature, replaces boring score with personality
5. **Income vs. expenses summary** -- answers the fundamental money question
6. **Roast/hype transaction commentary** -- low-effort, high-personality feature that makes every transaction entertaining

**Build second (enhance after core works):**

7. Emoji reactions on transactions
8. Celebratory micro-animations
9. Streak tracker
10. Gradient theme shift based on balance

**Defer (nice-to-have, not critical for v1 impact):**

- Spending leaderboard mock -- fun but not core
- Meme-of-the-day rotation -- trivial to add anytime, doesn't affect architecture

## Sources

- [Top 5 Digital Banking Features for Generation Z - Netguru](https://www.netguru.com/blog/top-banking-features-genz)
- [How Gen Z is reshaping digital banking expectations - Mastercard](https://www.mastercard.com/us/en/news-and-trends/stories/2025/gen-z-innovation-banking.html)
- [Dopamine Banking: How Fintechs Redefine Customer Experience - UXDA](https://www.theuxda.com/blog/rise-dopamine-banking-how-fintechs-and-neobanks-are-redefining-customer-experience)
- [Gamification in Banking: Case Studies 2025 - Medium](https://medium.com/@dumouchelantonin/gamification-in-banking-bonuses-for-payments-savings-and-learning-case-studies-2025-edf5c9e19b26)
- [Fintech dashboard design - Merge Rocks](https://merge.rocks/blog/fintech-dashboard-design-or-how-to-make-data-look-pretty)
- [How neobanks are winning Gen Z with fun banking - Twimbit](https://twimbit.com/about/blogs/how-neobanks-are-winning-gen-z-over-with-fun-banking)
- [Gamification in Banking: 2025 insights - Pragmatic Coders](https://www.pragmaticcoders.com/blog/gamification-in-banking)
- [Data Visualization Design Tips for Fintech - Telerik](https://www.telerik.com/blogs/data-visualization-design-tips-fintech-products)
- [Fintech App Features 2026 - The Next Tech](https://www.the-next-tech.com/finance/fintech-app-features/)
