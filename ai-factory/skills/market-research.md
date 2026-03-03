# Skill: market-research
# Purpose: Structured market and competitive research workflow for AI product decisions.
# Apply when: Evaluating a new product direction, writing PRD, defining positioning.
# Last updated: March 2026

---

## Research Framework (5-Layer)

```
Layer 1: Problem Space     → Who has the pain? How bad? How often?
Layer 2: Market Size       → TAM / SAM / SOM (rough, not precise)
Layer 3: Competitive Map   → Who exists? What do they miss?
Layer 4: Differentiator    → What can Emma build that others can't easily copy?
Layer 5: Go-to-Market     → How does the first 100 users find it?
```

---

## Layer 1: Problem Space Template

```markdown
## Problem Definition

**Problem Statement (1 sentence):**
[Target user] struggles to [do X] because [root cause], 
causing them to [negative consequence].

**Evidence of Pain:**
- [ ] Observed behavior (people doing workarounds)
- [ ] Search volume (Google Trends, SEMrush)
- [ ] Reddit/Forum complaints
- [ ] App Store reviews of competitors

**Pain Frequency:** Daily / Weekly / Monthly / Occasional
**Pain Intensity (1-5):** ___  (5 = willing to pay to solve it)

**Emma's Personal Experience with This Pain:** Yes / No
(If yes — strong signal. If no — validate harder before building.)
```

---

## Layer 2: Market Size (Back-of-Envelope)

```markdown
## Market Size Estimate

**TAM (Total Addressable Market):**
Everyone who theoretically has this problem.
Example: All adults in Oakville/Burlington/Mississauga = ~500,000 people

**SAM (Serviceable Addressable Market):**
People we can realistically reach with our go-to-market.
Example: Adults who do recreational sports AND use smartphones = ~150,000

**SOM (Serviceable Obtainable Market — 12 months):**
Realistic capture in first year. Typically 0.5-2% of SAM for a new product.
Example: 150,000 × 1% = 1,500 users

**Revenue Potential (SOM × ARPU):**
Example: 1,500 users × $3.99/mo × 12 months × 10% premium conversion = $718/year

**Verdict:** Is this big enough to justify building? Yes / No / Maybe
```

---

## Layer 3: Competitive Analysis Template

```markdown
## Competitive Map

| Competitor | What They Do | Pricing | Weakness | Our Edge |
|------------|-------------|---------|----------|----------|
| [Name]     | [1 line]    | [Price] | [Gap]    | [How we win] |

**Direct Competitors:** (same target user, same job-to-be-done)
- 

**Indirect Competitors:** (different solution to same problem)
- 

**"Do Nothing" Option:** (what users do today without any product)
- 

**Key Takeaway:** The market is [crowded / fragmented / underserved] because...
```

---

## Layer 4: Differentiator — Emma's Unfair Advantages

For each product, evaluate against Emma's specific advantages:

```markdown
## Differentiation Analysis

**Emma's Unique Assets:**
1. Telecom RF + systems architecture background → strong in infra, reliability, data pipelines
2. AI Engineering skills (RAG, voice AI, LangChain, FastAPI) → can build AI features quickly
3. Solo = lean = can ship faster than a startup team with process overhead
4. Cursor Pro + Claude Pro at $40/mo = near-zero AI cost base

**Does this product leverage ≥2 of the above?**  Yes / No

**Can a well-funded startup easily copy this in 6 months?**  Yes / No
(If yes — need stronger moat or faster execution)

**Sustainable Differentiation:**
- Data moat: (unique data source others can't easily get)
- Network effect: (more users = more value)
- Switching cost: (users would lose something by leaving)
- Brand/trust: (especially for financial analysis products)
```

---

## Layer 5: Go-to-Market (First 100 Users)

```markdown
## GTM Plan — First 100 Users

**Target User Persona (1 specific person):**
Name: [Sarah], Age: [34], Lives: [Oakville], 
Behavior: [Checks city website weekly for swim schedules]
Frustration: [Can't easily see all drop-ins across cities in one place]

**Channel Priority:**
1. [Primary channel] — why this works for this product
2. [Secondary channel] — backup
3. [Avoid] — why not (cost, mismatch)

**First 100 Users Plan:**
- Week 1-2: [Specific action, e.g., "Post in Oakville Facebook community groups"]
- Week 3-4: [Specific action]
- Success metric: 100 installs OR 10 paying users by end of Month 1

**Cost to Acquire First 100 Users:** $0 (organic only) / ~$X (paid)
```

---

## Research Output Format

After completing all 5 layers, produce a **1-page Research Summary**:

```markdown
# Market Research Summary: [Product Name]
Date: | Researcher: Emma Wang

## TL;DR (3 bullet points max)
- 
- 
- 

## Go / No-Go Recommendation
☐ GO — Build MVP, target market test by [date]
☐ PIVOT — Core idea valid but change [X]
☐ NO-GO — [reason]

## Key Assumptions to Validate
1. [Assumption] → Validate by [method] by [date]
2. 

## Next Action
[Single next step with owner and deadline]
```

---

## Research Tools (Free Tier Only)

| Tool | Use | Cost |
|------|-----|------|
| Google Trends | Search volume, seasonality | Free |
| Reddit (r/[city]) | Real user complaints, needs | Free |
| App Store reviews (competitors) | Product gaps | Free |
| Product Hunt | Competitor launches | Free |
| LinkedIn (manual search) | Market sizing, competitor employees | Free |
| Claude (this window) | Synthesize findings, draft analysis | Included in Pro |
