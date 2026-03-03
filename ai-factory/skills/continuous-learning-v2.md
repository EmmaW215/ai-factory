# Skill: continuous-learning-v2
# Purpose: Structured retrospective and knowledge capture system for the AI Factory.
# Apply when: End of each 2-week cycle, after a major bug, after a successful feature ship.
# Last updated: March 2026

---

## The Learning Loop (Run Every 2 Weeks)

```
Build → Ship → Observe → Retrospect → Update Skills → Next Cycle
```

---

## Sprint Retrospective Template (15 min max)

```markdown
# Sprint Retro — Week [N] | [Date]
Project: [OBM RecFind / AI Tool / etc.]

## ✅ What Worked Well (keep doing this)
1. 
2. 

## ❌ What Didn't Work (fix or stop)
1. 
2. 

## 💡 Surprising Discovery (unexpected insight)
1. 

## 🔧 Skills/Rules Updated This Sprint
- [ ] Updated: [skill name] → [what changed and why]
- [ ] New skill created: [skill name]
- [ ] Rule added to base-rules.md: [rule]

## 📊 Metrics This Sprint
- Features shipped: 
- Bugs found in testing vs production: 
- Estimated token cost: 
- Time from idea to PR: 

## 🎯 Next Sprint Priority (1 thing only)

## ⚠️ Debt Logged (don't fix now, but track)
- 
```

---

## Pattern Extraction — When to Create a New Skill

Create a new skill file when you notice **any of the following 3+ times**:

| Signal | Example | Action |
|--------|---------|--------|
| Rewriting the same prompt structure | "Always asking Claude to format as JSON with these keys..." | Create a prompt-pattern skill |
| Same bug type recurring | "Forgot to validate city input again" | Add to base-rules.md |
| Same architecture decision | "Every service needs a health endpoint" | Update backend-patterns.md |
| Same research question | "How do I estimate TAM quickly?" | Update market-research.md |

---

## Skill Update Protocol

When updating an existing skill:

```markdown
# HOW TO UPDATE A SKILL FILE:

1. Add a `## Changelog` section at the bottom of the skill file
2. Add entry: `[Date] — [What changed] — [Why] — [Emma]`
3. Commit with message: `skill(tdd-workflow): add async test pattern — learned from OBM RecFind sprint 3`
4. If the change is breaking (removes guidance that was relied on), note: ⚠️ BREAKING CHANGE
```

```markdown
## Changelog
| Date | Change | Reason |
|------|--------|--------|
| 2026-03 | Initial version | Phase 2 baseline |
| YYYY-MM | [description] | [what prompted this] |
```

---

## Bug Post-Mortem Template (for any P0/P1 bug in production)

```markdown
# Bug Post-Mortem | [Date]
Severity: P0 / P1
Product: [Name]
Time to Detect: [X hours/days]
Time to Fix: [X hours]

## What Happened (5 sentences max)

## Root Cause (the real cause, not the symptom)

## Why Our Tests Didn't Catch It

## Fix Applied

## Prevention (what changes to rules/skills/tests prevent recurrence)
- [ ] Test case added: [describe]
- [ ] Rule added to base-rules.md: [rule text]
- [ ] Skill updated: [skill name + change]
```

---

## Knowledge Asset Inventory (update quarterly)

```markdown
# AI Factory Knowledge Inventory
Last updated: March 2026

## Skills (production-ready)
| Skill | Version | Last Used | Confidence |
|-------|---------|-----------|------------|
| cost-aware-llm-pipeline | v1.0 | 2026-03 | Medium |
| tdd-workflow | v1.0 | 2026-03 | Medium |
| backend-patterns | v1.0 | 2026-03 | Medium |
| security-review | v1.0 | 2026-03 | Low — needs real project validation |
| market-research | v1.0 | 2026-03 | Low — needs real project validation |

## Agents (production-ready)
| Agent | Version | Last Used | Confidence |
|-------|---------|-----------|------------|
| planner | v1.0 | — | Not yet tested |
| architect | v1.0 | — | Not yet tested |

## Lessons Learned (running list)
1. [Date] [Lesson] — [Project that taught it]
```
