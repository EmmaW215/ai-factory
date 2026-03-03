# Phase 1 - KPI, SLA/SLO, and Budget Baseline

## KPI by Product Direction

## P1 - Deployable AI Tools

| Metric | Target | Measurement |
|---|---|---|
| Deployment success | Live URL within 2-week cycle | Vercel or Render deployment log |
| Fault rate | < 5% on core user flows | Error monitoring |
| Modularity score | Features remain independently removable | Code review checklist |
| Token cost per interaction | < $0.01 using Sonnet | Usage dashboard |
| DAU growth (Month 2+) | > 10% week-over-week | Product analytics |

## P2 - Strategy and Financial Analysis

| Metric | Target | Measurement |
|---|---|---|
| Analysis accuracy | Aligns with public verifiable data | Manual spot-check (3 data points/report) |
| Reusability | Template reused in 3+ scenarios | Commit history |
| Turnaround time | < 30 minutes from brief to report | Workflow timer |
| Forward-looking value | At least 1 non-obvious insight | Qualitative review |

## P3 - Automation Workflows

| Metric | Target | Measurement |
|---|---|---|
| Reliability | > 95% successful runs | Automated test log |
| Token efficiency | < 2000 tokens/workflow on average | Usage tracking |
| Reusability | Reused in 2+ projects | References across projects |
| Modification time | < 15 minutes for future edits | Timed modification test |

## P4 - DTC E-Commerce (Future Cycle Baseline)

| Metric | Target | Measurement |
|---|---|---|
| DAU | > 100 unique visitors/day by month 2 | Analytics |
| Conversion rate | > 2% visitor-to-purchase | Commerce analytics |
| Checkout fault rate | < 1% failure | Error monitoring |
| AI searchability | Product pages indexed in AI-searchable format | Structured data audit |

## SLA/SLO Baseline

| Layer | Metric | Threshold | Priority |
|---|---|---|---|
| Functional | Core feature end-to-end | 100% | P0 |
| Accuracy | AI output consistency on test cases | > 90% | P0 |
| Availability | Service uptime monthly | > 99% | P1 |
| Performance | API P95 response time | < 2s (excluding cold start) | P1 |
| UX smoothness | Mobile readability and transitions | Pass visual checklist | P1 |
| Error rate | 4xx and 5xx on core flows | < 5% | P1 |
| Token cost | Per-user interaction cost | < $0.01 Sonnet or < $0.003 Haiku | P2 |

## Budget Baseline

## Existing Paid Baseline (already covered)

| Tool | Plan | Monthly Cost | Role |
|---|---|---|---|
| Cursor | Pro | ~$20 | IDE + AI coding workflow |
| Claude | Pro | ~$20 | Analysis and generation |
| Vercel | Hobby | $0 | Frontend deploy |
| Render | Free tier | $0 | Backend deploy |
| GitHub | Free | $0 | Source control and CI |

Baseline monthly spend remains approximately $40 with no new paid services.

## Cost Decision Rules

1. No Claude pay-per-token API for development or testing by default.
2. Any new paid tool requires explicit cost/benefit approval.
3. Free tiers are default until bottlenecks are proven.
4. Token optimization is an engineering requirement.
5. Render paid upgrade can be evaluated only when cold-start pain is confirmed.
