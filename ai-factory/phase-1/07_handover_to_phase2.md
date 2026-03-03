# Handover to Phase 2 (Planning Checklist Only)

This file defines the kickoff checklist for Phase 2 baseline setup.

## Phase 2 Kickoff Steps

1. Create `ai-factory` GitHub repository baseline if not already managed as canonical remote.
2. Define project workspace structure:
   - `skills/`
   - `agents/`
   - `rules/`
   - `.cursor/rules/`
   - `templates/`
   - `projects/`
3. Connect `obm-recfind-dropin` as the first proving-ground project (submodule or mirrored folder).
4. Validate core standards load path in Cursor.
5. Validate deployment baseline with minimal hello-world checks on Vercel and Render.

## Entry Criteria from Phase 1

- North star, KPI, budget, SLO, and risk gates are frozen in `phase-1/`.
- P1 v1 scope lock is accepted and unchanged.
- Cost decision rules remain mandatory.

## Exit Criteria for Phase 2

- Baseline repository structure is operational.
- Core skill and agent set is available and referenceable from the workspace.
- Toolchain validation checks complete for Cursor, Claude, Vercel, and Render.
