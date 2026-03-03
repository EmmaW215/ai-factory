# PRD Template — AI Factory
# Use for: Any new product or major feature
# Fill in all sections before starting Phase 4 (Architecture)
# Last updated: March 2026

---

# Product Requirements Document (PRD)
**Product:** [Name]  
**Author:** Emma Wang  
**Date:** [YYYY-MM-DD]  
**Status:** Draft / Review / Approved  
**2-Week Cycle Target:** Cycle #[N] — [Date range]

---

## 1. Problem Statement

**One-sentence summary:**
[Target user] can't [do X] because [root cause], causing [negative consequence].

**Why now:**
[What changed in the market/technology/user behavior that makes this the right time to build?]

**Emma's conviction level (1-5):** ___
*(1 = gut feel, 5 = validated with real users)*

---

## 2. Target User

**Primary persona:**
- Who: [1 sentence description]
- Location: [Geographic constraint if applicable]
- Behavior: [What they currently do instead of using our product]
- Motivation: [Why they would switch]

**Non-users (explicitly excluded):**
- [Who this is NOT for, and why]

---

## 3. Goals & Success Metrics

| Goal | Metric | Target | Timeframe |
|------|--------|--------|-----------|
| [Goal 1] | [Measurable metric] | [Number] | [By when] |
| [Goal 2] | | | |

**North Star Metric (single most important):**
[One metric that best captures user value]

---

## 4. Scope

### In Scope (this cycle)
- [Feature 1]
- [Feature 2]

### Out of Scope (explicitly deferred)
- [Feature A] — deferred to Cycle #[N+1] because [reason]
- [Feature B] — deferred indefinitely because [reason]

### Open Questions (must resolve before coding)
- [ ] [Question 1] → Owner: Emma | Deadline: [Date]
- [ ] [Question 2]

---

## 5. User Stories

```
As a [user type],
I want to [do something],
So that [I get this benefit].

Acceptance Criteria:
- [ ] [Specific, testable condition]
- [ ] [Specific, testable condition]
```

*(List 3-5 stories for MVP scope)*

---

## 6. Non-Functional Requirements

| Category | Requirement | Priority |
|----------|-------------|----------|
| Performance | API P95 response < 2s | P1 |
| Availability | > 99% uptime monthly | P1 |
| Cost | Token cost < $0.01/user interaction | P1 |
| Security | All inputs validated | P0 |
| Mobile | Works on iOS 16+ and Android 12+ | P1 |

---

## 7. Technical Constraints

- **Deployment:** Vercel (frontend) / Render free tier (backend)
- **Budget:** $0 incremental — Cursor Pro + Claude Pro only
- **Timeline:** 2-week cycle
- **Solo developer** — no parallel workstreams

---

## 8. Risks

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| [Risk 1] | H/M/L | H/M/L | [Action] |
| [Risk 2] | | | |

---

## 9. Launch Checklist

- [ ] Security review completed (see skills/security-review.md)
- [ ] All tests passing (pytest + jest)
- [ ] Performance check: P95 < 2s
- [ ] README updated
- [ ] CHANGELOG entry added
- [ ] Legal/compliance flags reviewed
- [ ] Monitoring/health check confirmed working
- [ ] Emma sign-off ✅

---

## 10. Appendix

**Competitive reference:**
**Design references:**
**Related ADRs:**
