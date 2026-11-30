# Audiences & Markets — API Testing

**Status:** Passed
**Date:** 2026-11-30

## Test Suites Executed

- **Backend Integration Tests** (`services/strategy-service/test/brand-apis.int.test.ts`, Node `v26.13.1`, PostgreSQL):
    - Covers `GET/POST/DELETE …/markets`, `POST …/markets/:id/primary`, `GET/POST/PATCH …/audiences`, `reorder`, `merge`, `split`, `enabled`
    - Role permissions (`read_only` → `403` on writes) and cross-workspace isolation (`404`) checked alongside the other Brand-module routes in the same suite
- **Playwright E2E** (`e2e/brand-verification.spec.ts`):
    - Scoped to include the "Audiences & markets" menu alongside Brand; verifies the `/audiences` route loads and survives refresh with 0 `pageerror`s and 0 `5xx` responses
    - Run 2 not executed in this environment (unsandboxed Playwright permission denied); run locally with:
      ```bash
      nvm use 26
      pnpm playwright test e2e/brand-verification.spec.ts --ui
      ```
