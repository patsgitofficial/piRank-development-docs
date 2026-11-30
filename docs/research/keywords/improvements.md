# Keywords — Improvements

1. **Normalized Cache Keys for `keyword-gap` — Implemented**
    - `services/integration-service/src/application/data.ts`: `keywordGap` sorts `competitors` and `seeds` before building cache keys, preventing duplicate credit charges when inputs are reordered.
2. **PostgreSQL JSONB Filtering for `keywordMetrics` Cache — Implemented**
    - `services/integration-service/src/application/data.ts`: `keywordMetrics` filters `data_cache` rows in SQL via `jsonb_array_elements(payload)` instead of loading all unexpired brand/market rows into Node memory.
3. **Optional `If-Match` Optimistic Concurrency on `PATCH /clusters/:id` — Implemented**
    - `services/strategy-service/src/application/research.ts` & `routes.ts`: Validates `If-Match` when provided (returning `412 Precondition Failed` on stale versions), and `Keywords.tsx` sends `If-Match`.
4. **Pagination on `GET /keywords` — Implemented**
    - Added optional `limit` (1..5000) and `offset` query parameters in `strategy-service` without breaking the `{ data: [...] }` response contract.
5. **UI Actions for List Rename & Delete — Implemented**
    - `apps/web/src/features/research/Keywords.tsx`: Added "Rename list" and "Delete list" with confirmation dialog in `ListsTab` (`PATCH`/`DELETE /keyword-lists/:id`).
