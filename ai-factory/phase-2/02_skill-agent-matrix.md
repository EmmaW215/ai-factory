# Phase 2 - Skill and Agent Matrix

## Skill Coverage

| Skill | Purpose | Primary Layer | Phase Use |
|---|---|---|---|
| `cost-aware-llm-pipeline` | Token and model cost control | L3/L4 | 1, 2, 5, 7 |
| `tdd-workflow` | Test-first engineering | L3 | 5 |
| `backend-patterns` | Backend architecture and standards | L2/L3 | 2, 4, 5 |
| `api-design` | API contract and interface consistency | L2/L3 | 2, 4, 5 |
| `security-review` | Security baseline and pre-release checklist | L3/L4 | 2, 5, 6, 7 |
| `market-research` | Structured market and demand analysis | L1 | 3 |
| `continuous-learning-v2` | Learning loop and skill evolution | L1-L4 | 8 |

## Agent Coverage

| Agent | Responsibility | Primary Layer | Phase Use |
|---|---|---|---|
| `planner` | Requirement to roadmap planning | L1/L2 | 1, 3, 4 |
| `architect` | System architecture and boundaries | L2 | 2, 4, 6 |
| `code-reviewer` | Quality and maintainability gate | L3 | 5, 7 |
| `security-reviewer` | Security and compliance gate | L3/L4 | 5, 6, 7 |
| `doc-updater` | Documentation and codemap synchronization | L2/L4 | 2, 6, 8 |

## Coverage Assessment

- L1: Covered by `market-research`, `planner`
- L2: Covered by `architect`, `api-design`, `backend-patterns`
- L3: Covered by `tdd-workflow`, `code-reviewer`, `security-reviewer`
- L4: Covered by `deployment/security patterns`, `doc-updater`, cost and verification workflows

Result: Minimal viable skill/agent coverage baseline is complete.
