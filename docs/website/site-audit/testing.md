# Site Audit — API Testing

**Status:** Passed
**Date:** 2026-12-01

> **Backend + Frontend Vitest Run (19 test files):** 19 passed (19), 226 passed (226) tests. Typecheck (`@acme/web`, `@acme/site-analysis-service`, `@acme/strategy-service`, `@acme/integration-service`, `@acme/visibility-service`) passed with exit code `0`.

## Test Suites Executed

- **Backend Integration Tests** (`services/site-analysis-service/test/`, Node `v26.13.1`, PostgreSQL), `pnpm vitest run`:
    - `audit-v4.int.test.ts`, `leaving.int.test.ts` (URL move assistant), `preview.int.test.ts`, `site-access.int.test.ts`, `site.int.test.ts`, `site-read.int.test.ts`, `ownership.int.test.ts`, `crawler.test.ts`, `fact-scan.int.test.ts`, `competitor-watch.int.test.ts`, `security.int.test.ts`
    - **11/11 files passed, 162/162 tests passed** (`71.75s` test time)
    - Covers audit runs/issues/pages/link-map/compare/fix-first, findings (wont-fix, explain/explanation), test-site previews, site access & signatures, ownership checks, the public crawler endpoint, and tenant-isolation/security checks
- **Page Speed Integration Test** (`services/integration-service/test/vitals.int.test.ts`, Node `v26.13.1`, PostgreSQL):
    - **1/1 file passed, 17/17 tests passed** (`1.62s` test time)
- **Review Cycles:** covered by `services/strategy-service/test/pages.int.test.ts` (already counted in [Pages — API Testing](../pages/testing.md)) — not a separate file.
- **Frontend Component Tests** (`apps/web/src/features/site/`, Node `v26.13.1`), `pnpm vitest run`:
    - `site.test.tsx`, `crawler.test.tsx`, `links.test.tsx`, `moves.test.tsx`, `speed.test.tsx`, `testsite.test.tsx`, `audit-v4.test.tsx`
    - **7/7 files passed, 47/47 tests passed** (`25.14s` test time)
- **Playwright E2E** (`e2e/p6-site.spec.ts` — "site audit, live-page re-check, review cycle"):
    - Not executed in this environment: same cause as the Pages E2E spec — no running web dev server / backend stack in this sandbox. Run locally with:
      ```bash
      nvm use 26
      pnpm --filter @acme/web dev   # and the backend services
      pnpm playwright test e2e/p6-site.spec.ts --ui
      ```
