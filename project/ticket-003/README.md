# Ticket 003: Fix dsl-manifest.json ownedPaths

- **ID**: ticket-003
- **Owner**: agent:antigravity
- **Status**: IN_PROGRESS
- **Workflow state**: EDIT
- **Created**: 2026-12-26

## Goal and scope

Cover `dsl-manifest.json`, `README.md`, `schemas/**`, `examples/**`, and `docs/**` in `ownedPaths` (fixing all 8 `dsl_check.py` errors).

## Acceptance criteria

- [x] AC-01: `dsl_check.py validate --root . dsl-manifest.json` reports `DSL-PASS (0 errors)`.
- [x] AC-02: `./project/governance-check.sh` passes cleanly (`GOV-PASS`).
