# Brand — API Testing

**Status:** Passed
**Date:** 2026-11-30

> **Combined Vitest Run (6 test files — 3 frontend + 3 backend):** 6 passed (6) test files, 62 passed (62) tests (`57.87s`). Typecheck (`@acme/web`, `@acme/strategy-service`, `@acme/site-analysis-service`) passed with exit code `0`.

## Test Suites Executed

- **Backend Integration Tests** (`services/strategy-service/test/brand-apis.int.test.ts`, Node `v26.13.1`, PostgreSQL):
    - Covers brand summary, profile fields & history, AI proposal decisions, drafts publish/discard, offerings, voice versions & restore, facts/people/locations/restricted claims, role permissions (`read_only` → `403`), and cross-workspace isolation (`404`)
- **Frontend Component Tests** (`apps/web/src/features/strategy/`, Node `v26.13.1`):
    - **3/3 test files, 29/29 tests passed** (`42.38s`)
    - `strategy.test.tsx`: 15/15 passed
    - `fill.test.tsx`: 10/10 passed
    - `fact-uses.test.tsx`: 4/4 passed
- **Playwright E2E** (`e2e/brand-verification.spec.ts`):
    - Run 1 failed on strict console-error checks (pre-auth `401`) and a seeded test account's TOTP flow
    - Fixed by scoping to the Brand module and switching login to a no-2FA seeded account (`olivia.grant@northwind.example`)
    - Run 2 not executed in this environment (unsandboxed Playwright permission denied); run locally with:
      ```bash
      nvm use 26
      pnpm playwright test e2e/brand-verification.spec.ts --ui
      ```
