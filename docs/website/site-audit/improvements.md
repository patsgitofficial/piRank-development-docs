# Site Audit — Improvements

1. **`crawledPages` Has an O(n²) Correlated Subquery and No Pagination — Suggested**
    - `services/site-analysis-service/src/application/views.ts:90-100` (`crawledPages`, backs `GET …/audits/:id/pages`): for every crawled snapshot row it runs a correlated subquery (`SELECT count(*) FROM snapshots o WHERE o.run_id = s.run_id AND s.url = ANY(o.internal_links)`) to compute inbound-link counts, and returns every row with no `limit`/cursor. On a large site (thousands of crawled pages) this is a quadratic scan per audit view, and the full, unpaginated row set is shipped to the browser every time.
    - Suggested fix: precompute inbound counts once per run (a single aggregated query or a `GROUP BY` join) instead of per-row, and add cursor pagination matching `…/moves/:id/rows` (`?cursor&limit`, already implemented a few lines away in `moves.ts`).
2. **`linkMap` Returns the Full Internal Link Graph Unpaginated — Suggested**
    - `services/site-analysis-service/src/application/views.ts:107-118` (`linkMap`, backs `GET …/audits/:id/link-map`): four full-run queries (`pages`, `links`, `main`, `checks`) with no row limit; a `sources` array per target page is capped at 500 (line 115) but the top-level page/link lists are not. Same risk profile as `crawledPages` on large sites.
3. **`listIssues` Loads All Findings for a Run in One Query — Pre-existing, low risk**
    - `services/site-analysis-service/src/application/views.ts:64-75`: no `LIMIT`, but findings are bounded by `catalog checks × crawled pages`, so this scales with site size similarly to the two items above — worth revisiting alongside them rather than fixing in isolation.
