# 🏭 AI Product Factory

> A personal AI-powered development system for shipping reliable products fast — solo, lean, and cost-optimized.

**Owner:** Emma Wang  
**Started:** March 2026  
**Stack:** Python · FastAPI · Expo/React Native · Vercel · Render  
**AI Layer:** Cursor Pro + Claude Pro (Sonnet) — zero marginal API cost  

---

## Repository Structure

```
ai-factory/
├── .cursor/
│   └── rules/
│       └── base-rules.md          ← Cursor loads this automatically
├── skills/                        ← Reusable skill prompts (used in Cursor/Claude)
│   ├── cost-aware-llm-pipeline.md
│   ├── tdd-workflow.md
│   ├── backend-patterns.md
│   ├── api-design.md
│   ├── security-review.md
│   ├── market-research.md
│   └── continuous-learning-v2.md
├── agents/                        ← Agent system prompts
│   ├── planner.md
│   ├── architect.md
│   ├── code-reviewer.md
│   ├── security-reviewer.md
│   └── doc-updater.md
├── templates/                     ← Reusable project scaffolds
│   ├── fastapi-starter/
│   └── prd-template.md
├── phase-1/                       ← Frozen Phase 1 strategy and governance package
│   ├── 01_north_star.md
│   ├── 02_product_directions.md
│   ├── 03_kpi_slo_budget.md
│   ├── 04_risk_and_compliance.md
│   ├── 05_definition_of_done.md
│   ├── 06_signoff.md
│   └── 07_handover_to_phase2.md
├── phase-2/                       ← Completed Phase 2 baseline package
│   ├── 01_gap-report.md
│   ├── 02_skill-agent-matrix.md
│   ├── 03_rules-validation-report.md
│   ├── 04_platform-connectivity-checklist.md
│   └── 05_signoff.md
├── projects/                      ← Submodules or symlinks to active projects
│   └── obm-recfind/               ← git submodule
└── CHANGELOG.md
```

---

## Phase Progress

| Phase | Status | Completed |
|-------|--------|-----------|
| Phase 1 — North Star & Constraints | ✅ Done (Frozen) | March 2026 |
| Phase 2 — Baseline & Standards | ✅ Done | March 2026 |
| Phase 3 — Product Intelligence Layer | ⬜ | — |
| Phase 4 — Architecture Planning | ⬜ | — |
| Phase 5 — Dev Execution Factory | ⬜ | — |
| Phase 6 — Delivery & Deployment Automation | ⬜ | — |
| Phase 7 — Monitoring & Quality Ops | ⬜ | — |
| Phase 8 — Continuous Learning | ⬜ | — |

---

## How to Use Skills & Agents

### In Cursor
Skills in `.cursor/rules/` are auto-loaded. For other skills, reference them directly:
```
@skills/cost-aware-llm-pipeline.md  Please review this LLM call for cost optimization.
```

### In Claude.ai
Copy-paste the relevant skill/agent markdown as a system prompt or prefix your message with:
```
[Apply skill: tdd-workflow] Write tests for this FastAPI endpoint...
```

---

## Core Principles

1. **$0 incremental cost** — Use Cursor Pro + Claude Pro only; no raw API calls during dev
2. **2-week cycles** — Every product direction ships something testable in 2 weeks
3. **Modularity first** — Every component must be independently replaceable
4. **Token discipline** — Cost-awareness is a first-class engineering requirement
5. **Git is the source of truth** — All skills, agents, rules are versioned here

---

## Phase 1 Governance Pack

Use `phase-1/` as the single source of truth for:

- Scope lock for P1 proving-ground delivery
- KPI/SLO and cost constraints
- Compliance and risk gates
- Phase 2 entry conditions

## Phase 2 Baseline Pack

Use `phase-2/` as the source of truth for:

- Baseline gap closure evidence
- Skill/agent coverage mapping
- Rules validation outcomes
- Platform connectivity checklist
- Phase 3 entry decision

---

## Reusing This Factory in Future Projects

`Cursor_Claude_Agent_01/ai-factory` is designed as a reusable factory baseline.

## What You Can Reuse Directly

- `skills/` - Method frameworks and execution templates (market, API, security, TDD, cost, retros)
- `agents/` - Role-based collaboration prompts (`planner`, `architect`, `reviewer`, `doc-updater`)
- `.cursor/rules/base-rules.md` - Unified engineering constraints (cost, security, quality)
- `templates/prd-template.md` - New-project PRD starter
- `phase-1/` and `phase-2/` - Stage governance and sign-off framework
- `CHANGELOG.md` and `README.md` - Standardized project operation model

## Reuse Pattern A (Recommended): Template Repository

For each new project:

1. Copy `ai-factory` into the new project root (or as a monorepo subdirectory).
2. Keep these baseline assets unchanged:
   - `skills/`
   - `agents/`
   - `.cursor/rules/`
3. Create project-specific paths:
   - `projects/<new-project>/`
   - `phase-1/` (rewrite business goals, KPI, and constraints)
4. Add a README note:
   - "This project inherits AI Factory vX.X."

Best for multi-project continuous iteration.

## Reuse Pattern B: Selective Lightweight Reuse

For lightweight PoCs, copy only:

- `.cursor/rules/base-rules.md`
- `skills/tdd-workflow.md`
- `skills/security-review.md`
- `skills/cost-aware-llm-pipeline.md`
- `agents/planner.md`
- `agents/architect.md`
- `agents/code-reviewer.md`
- `templates/prd-template.md`

Best for rapid validation projects.

## Minimum Edits Required Per New Project

- `phase-1/01_north_star.md` - Replace with new project mission and north star.
- `phase-1/02_product_directions.md` - Update priorities and scope lock.
- `phase-1/03_kpi_slo_budget.md` - Update KPI, SLO, and budget constraints.
- `projects/<project>/README.md` - Add project integration details.
- `README.md` - Update structure and phase progress.

## When Not to Reuse As-Is

Use a trimmed version (not a full copy) when:

- The project is a one-off utility script.
- The project is non Web/API centric (for example offline data science workflows).
- The project is in a high-compliance domain requiring stricter governance extensions.

In those cases, reuse the core rules and review skills, then add domain-specific controls.
