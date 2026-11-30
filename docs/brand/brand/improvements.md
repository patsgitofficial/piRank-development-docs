# Brand — Improvements

## Frontend (`apps/web`)

1. **Show Which Tab Holds Pending Drafts — Implemented**
    - `Brand.tsx`, `fill.tsx`: `BrandPage` and `FillStatus` append `· in <Tab(s)>` (e.g., `· in Profile, Offerings`) to the `"N drafts to review"` banner.
2. **Clarify Workspace-Level Free-Read Cooldown — Implemented**
    - `fill.tsx`: `FillDialog` copy now explicitly states "one free read every N days across your workspace".
3. **Graceful Retry During Post-Create Brand Sync — Implemented**
    - `strategy/data.tsx`: `useStrategy` retries (`count < 3`, `retryDelay: 1000`) when a transient `404` from `ApiError` follows `POST /brands`, so the UI resolves automatically instead of erroring.
4. **Stabilize `fill.test.tsx` Timeout — Implemented**
    - Split the 4-mount `BL-004` test into focused single-mount tests and replaced the `findByText(...).catch(() => null)` wait with `queryByText(...)`, so the suite passes consistently (`10/10`).

## Backend (`account-service` & `strategy-service`)

1. **Reduce `account.brand.created` Sync Latency — Implemented**
    - `scripts/relay.ts`: Reduced local outbox relay poll interval from `1000ms` to `250ms` so new brands propagate to `strategy.brands` and `site.brands` ~4× faster.
2. **Partial Index for `nextFreeRead` — Implemented**
    - `0036_free_read_idx.sql`: Added `profile_fills_free_read_idx` on `strategy.profile_fills (workspace_id, finished_at DESC) WHERE grade = 0 AND voided_at IS NULL`.
3. **Clarify Brand-Sync vs Missing-Brand `404`s — Implemented**
    - `strategy-service/src/application/brand.ts`, `site-analysis-service/src/application/common.ts`: `assertBrand` and `brandOf` throw `NotFound('Brand not found or still syncing')` while preserving `404` / `not_found` tenant-isolation semantics.
4. **Sync Local Test Accounts Doc — Implemented**
    - Removed the unseeded `marcus.vance@apexbank.example` / `Apex Commercial Bank` entries from `docs/local-test-accounts.md` to match `scripts/local-sample.ts`.
