# Keywords — API Testing

**Status:** Passed  
**Date:** 2026-11-30

## Test Suites Executed

- **Web Unit & Component Tests:**
    - `apps/web/src/features/research/keywords.test.tsx` (5 tests passed)
    - `apps/web/src/features/research/lookups.test.tsx`
    - `apps/web/src/features/research/serp-groups.test.tsx`
    - `apps/web/src/features/research/wizard.test.tsx`
- **Backend Integration Tests (PostgreSQL 19):**
    - `services/strategy-service/test/research.int.test.ts` (including keyword pagination and cluster `If-Match` `412` checks)
    - `services/strategy-service/test/keywords-align.int.test.ts`
    - `services/strategy-service/test/serp-groups.int.test.ts`
    - `services/strategy-service/test/ai-suggestions.int.test.ts`
    - `services/integration-service/test/integration.int.test.ts`
- **TypeScript Typecheck:**
    - `@acme/web`, `@acme/strategy-service`, `@acme/integration-service` — 0 errors
