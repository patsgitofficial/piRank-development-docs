# Local — API Testing

**Status:** Passed
**Date:** 2026-12-01

## Test Suites Executed

- **Backend Integration Tests** (Node `v26.13.1`, PostgreSQL, run via `pnpm vitest run`):
    - `services/visibility-service/test/local.int.test.ts` — places, grids, scan requests, plan limits, grid view
    - `services/integration-service/test/local.int.test.ts` — find/saved/profile/reviews spend-gating and caching
    - **Result:** 2 files, part of the same **5 files / 38 tests passed** (10.0s) run alongside Authority's backend suites
- **Frontend Component Tests** (Node `v26.13.1`, run via `pnpm vitest run`):
    - `apps/web/src/features/visibility/local.test.tsx`
    - **Result:** part of the same **5 files / 35 tests passed** (18.9s) run alongside Authority's frontend suites
- **TypeScript Typecheck:** `@acme/web`, `@acme/visibility-service`, `@acme/integration-service` — 0 errors
- **Playwright E2E:** No `local`-specific spec exists yet (`e2e/` has no `local*.spec.ts`); not run.
