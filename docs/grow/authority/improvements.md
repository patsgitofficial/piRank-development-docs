# Authority — Improvements

1. **Unordered cache key on `link-gap` lets the same competitor set be charged twice — Needs fix**
    - `services/integration-service/src/application/data.ts` (`linkGap`, ~line 596): the cache key is built as `` `gap|${comps.join(',')}` `` from `comps`, which keeps the caller's order. The sibling function `domainOverview`'s gap key (same file, ~line 572) sorts its competitor list first (`[...comps].sort().join(',')`), and the Keywords module's `keywordGap` was fixed for exactly this reason (see [Keywords — Improvements](../../research/keywords/improvements.md)). Here the fix was never applied: picking competitors A then B produces a different cache key than B then A, so the same lookup is billed again instead of reusing the cached result.
    - **Suggested fix:** sort `comps` before building the key, mirroring `domainOverview`.
2. **No optimistic concurrency on outreach writes — Needs fix**
    - `services/integration-service/src/api/routes.ts`: `PATCH …/outreach/:id` and `PATCH …/outreach/drafts/:id` accept no `If-Match`/version check (`integration-service` imports no `versionFromIfMatch` anywhere). Brand and Keywords `PATCH` routes in the rest of the app require `If-Match` and return `412` on a stale version; here two people changing the same outreach record's stage/relationship at once silently overwrite each other with no conflict signal.
    - **Suggested fix:** add a `version` column + `If-Match` check to `outreach_records` and `outreach_drafts`, consistent with the rest of the app.
