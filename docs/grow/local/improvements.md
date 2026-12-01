# Local — Improvements

1. **No optimistic concurrency on `PATCH .../local/places/:id` and `PATCH .../local/grids/:id` — Needs fix**
    - `services/visibility-service/src/api/routes.ts`: these two routes take a plain body (`{ lat, lng }` / `{ frequency }`) with no `If-Match` check, even though the same file already imports `versionFromIfMatch` and uses it for the sibling `PATCH .../rankings/projects/:id` route (line 38). Two people moving a business pin or changing a grid's schedule at the same time get silent last-write-wins instead of a `412 Precondition Failed`.
    - **Suggested fix:** add a `version` column to `local_places`/`local_grids` and check `If-Match` on these two `PATCH` routes, the same way `updateProject` already does in this file.
2. **`GET …/local/places` and `GET …/outreach` have no pagination — Low priority**
    - Both list routes return every row for the brand with no `limit`/`offset`. Low risk today (places and outreach lists are naturally small per brand), but `outreach` already caps at `LIMIT 500` server-side with no way for the client to page past it — worth adding `limit`/`offset` if any brand's outreach list approaches that cap, mirroring the pagination already added to `GET /keywords` (see [Keywords — Improvements](../../research/keywords/improvements.md)).
