# Phase 1 - Product Directions and Priority

## 90-Day Product Directions

| Priority | Direction | One-Line Definition | 90-Day Target |
|---|---|---|---|
| P1 | Deployable AI Tools | AI-powered web/mobile tools with modular design and live deployment | 1 tool live on Vercel or Render by Week 8 |
| P2 | Strategy and Financial Analysis | AI-assisted market, technology, and financial modeling workflows | Reusable analysis template + 1 demo report by Week 10 |
| P3 | Automation Workflows | Reusable scene-specific low-token-cost automations | 3 validated workflows committed by Week 12 |
| P4 | DTC E-Commerce Platform | AI-searchable direct-to-consumer storefront | Architecture plan only in this cycle |

Execution order is strict: P1 must reach market-test stage before P2 starts.

## First Proving Ground

- Project: `obm-recfind-dropin`
- Type: Local recreation drop-in program finder
- Stack: FastAPI backend + Expo mobile app
- Model: Freemium, with premium features for subscriptions
- Current stage: Early prototype

## Scope Lock for v1 (Pre-Phase 2 Constraint)

### Keep

- City filter with free and premium city boundaries
- Basic list view and date-range filter
- Existing FastAPI + Expo architecture

### Remove (defer to v2)

- Calendar view
- Favorites
- Push notifications
- In-app payment flow (use external subscription link for v1)

### Add

- AI-readable data structure for future AI indexing readiness
