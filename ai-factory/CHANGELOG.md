# AI Factory — Changelog

All significant changes to the factory's skills, agents, rules, and templates are documented here.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

---

## [Unreleased]

### Added
- `phase-1/README.md` — Phase 1 package index
- `phase-1/01_north_star.md` — Finalized north star and operating principles
- `phase-1/02_product_directions.md` — 90-day direction priorities and proving-ground scope lock
- `phase-1/03_kpi_slo_budget.md` — KPI, SLA/SLO, and budget baseline
- `phase-1/04_risk_and_compliance.md` — Risk pre-alerts and compliance gates
- `phase-1/05_definition_of_done.md` — Phase 1 DoD checklist
- `phase-1/06_signoff.md` — Phase 1 sign-off decision and conditions
- `phase-1/07_handover_to_phase2.md` — Phase 2 handover checklist
- `skills/api-design.md` — REST API contract and consistency standards
- `agents/security-reviewer.md` — Security and compliance review gate agent
- `phase-2/README.md` — Phase 2 package index
- `phase-2/01_gap-report.md` — Baseline gap audit and closure summary
- `phase-2/02_skill-agent-matrix.md` — Coverage map across layers and phases
- `phase-2/03_rules-validation-report.md` — Rule behavior validation evidence
- `phase-2/04_platform-connectivity-checklist.md` — Non-production connectivity checklist
- `phase-2/05_signoff.md` — Phase 2 sign-off and Phase 3 entry decision
- `projects/README.md` — Project integration policy
- `projects/obm-recfind/README.md` — Proving-ground integration placeholder
- `templates/fastapi-starter/README.md` — Starter scaffold placeholder

### Changed
- `README.md` — Added Phase 1 governance pack and updated phase status labels
- `README.md` — Added Phase 2 package and marked Phase 2 as completed

## [1.0.0] — 2026-03-02 — Phase 2 Baseline

### Added
- `README.md` — repo overview and usage guide
- `.cursor/rules/base-rules.md` — Cursor auto-loaded coding standards and AI behavior rules
- `skills/cost-aware-llm-pipeline.md` — LLM cost optimization patterns and Python template
- `skills/tdd-workflow.md` — Test-driven development standard with FastAPI + Expo examples
- `skills/backend-patterns.md` — FastAPI project structure, route/service separation, Render deployment
- `skills/security-review.md` — Security checklist, vulnerability patterns, compliance pre-alerts
- `skills/market-research.md` — 5-layer market research framework and templates
- `skills/continuous-learning-v2.md` — Sprint retro, bug post-mortem, and skill update protocol
- `agents/planner.md` — Requirements-to-roadmap agent system prompt
- `agents/architect.md` — System design agent with AI Factory patterns
- `agents/code-reviewer.md` — Pre-commit code quality and security review agent
- `agents/doc-updater.md` — Documentation sync and knowledge capture agent
- `templates/prd-template.md` — Standard PRD template for new products
- `CHANGELOG.md` — This file

### Projects
- `projects/` folder created — ready for `obm-recfind` submodule

---

*Next: Phase 3 — Product Intelligence Layer (market research, PRD v1 for OBM RecFind)*
