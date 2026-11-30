# Rankings — Improvements

1. **Optional `If-Match` Optimistic Concurrency on `PATCH /rank-projects/:id` — Implemented**
    - `services/visibility-service/src/application/rankings.ts` & `routes.ts`: Validates `If-Match` when provided (returning `412 Precondition Failed` on stale versions), and `Rankings.tsx` sends `If-Match` on pause/resume, pin, and schedule updates.
2. **Pagination on `GET /alerts` and `GET /rank-projects/:id/history` — Implemented**
    - Added optional `limit` (1..200) / `offset` on `GET /alerts` and `limit` (1..400) on `GET /rank-projects/:id/history`.
3. **UTC Date Consistency in `checkNow` — Implemented**
    - `services/visibility-service/src/application/rankings.ts`: Updated `manual_day` writes and single-keyword daily check queries to use `(now() AT TIME ZONE 'UTC')::date` so daily limits match Node's UTC date check regardless of database timezone.
4. **UI Action for Deleting a Rank Project — Implemented**
    - `apps/web/src/features/visibility/Rankings.tsx`: Added "Delete project" with confirmation dialog in `ProjectView` (`DELETE /rank-projects/:id`).
