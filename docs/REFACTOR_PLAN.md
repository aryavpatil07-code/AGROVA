# Agrova — Codebase Audit and Refactor Plan

## Existing repository snapshot
- React 18 + Vite frontend.
- Capacitor Android project.
- Python script for price prediction/data processing.
- UI components for mandi rates, forecasting, buyer marketplace, quality grading, warehouse, transport, payments and assistant.
- Static market and supporting data under `src/data/`.
- A very large `src/App.css` file (about 125 KB).
- Empty placeholder files named `model` and `price predictor`.

## Findings and cleanup priorities
1. Split the large stylesheet by feature after establishing visual regression coverage.
2. Break down large feature components into page, presentation, hooks and service modules where responsibilities are mixed.
3. Move static sample records into clearly named demo fixtures and mark their provenance.
4. Remove empty placeholders only after confirming they are not expected by an external workflow.
5. Consolidate duplicated market-rate structures and define one documented schema.
6. Add linting, formatting, unit tests and a production build check.
7. Add dependency review and lockfile update policy.
8. Separate frontend, backend and ML runtime boundaries; do not import server secrets into client code.

## Current execution branch
`agrova/rebuild-foundation`

## Changes made on this branch
- Added the missing `import os` in `mandi_ml_predictor.py`, required by its existing environment-variable lookup.
- Updated `.gitignore` to allow a safe `.env.example` template while continuing to ignore real `.env*` files.
- Added architecture and security/audit documentation.

## Proposed sequence
- Phase 0: baseline build, dependency audit, secret/history scan and backup.
- Phase 1: frontend reliability, accessible farmer-first navigation, clear demo/live labels.
- Phase 2: server API, database schema and real authentication.
- Phase 3: verified mandi ingestion with provenance and freshness.
- Phase 4: procurement listings, buyer workflow and enquiries.
- Phase 5: storage, quality and transport workflows.
- Phase 6: model service, walk-forward validation, forecast uncertainty and monitoring.
- Phase 7: statewide rollout with district/market onboarding.

## Acceptance criteria before merging
- Frontend production build passes.
- Python predictor imports and runs its test mode without exceptions.
- No credentials in browser bundles or repository history.
- Demo values are visibly marked and cannot be mistaken for live official rates.
- Authenticated server endpoints enforce role permissions.
- Core workflows have automated tests.
- Deployment and rollback instructions are documented.
