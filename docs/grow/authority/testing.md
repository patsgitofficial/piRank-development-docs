# Authority — API Testing

**Status:** Passed
**Date:** 2026-12-01

## Test Suites Executed

- **Backend Integration Tests** (Node `v26.13.1`, PostgreSQL, run via `pnpm vitest run`):
    - `services/integration-service/test/offpage.int.test.ts` — backlinks, link-gap, link-audit, link-audit/review
    - `services/integration-service/test/outreach.int.test.ts` — outreach records, decisions, drafts, communities, listing kit/targets, press releases
    - `services/integration-service/test/ai-links.int.test.ts` — AI backlink check & link-gap suggestions
    - **Result:** 3 files, **38/38 tests passed** (10.0s)
- **Frontend Component Tests** (Node `v26.13.1`, run via `pnpm vitest run`):
    - `apps/web/src/features/integrations/authority.test.tsx`
    - `apps/web/src/features/integrations/outreach.test.tsx`
    - `apps/web/src/features/integrations/strength.test.tsx`
    - `apps/web/src/features/integrations/p8.test.tsx`
    - **Result:** 4 files, **part of 5 files / 35 tests passed** (18.9s) together with Local's `local.test.tsx` in the same run
- **TypeScript Typecheck:** `@acme/web`, `@acme/integration-service` — 0 errors
- **Playwright E2E:** No `authority`-specific spec exists yet (`e2e/` has no `authority*.spec.ts`); not run.
