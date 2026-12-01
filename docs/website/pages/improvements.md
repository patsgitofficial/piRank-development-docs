# Pages — Improvements

1. **Unpaginated Board & Task Lists — Suggested**
    - `services/strategy-service/src/application/pages.ts:62-71` (`listPages`), `:339-348` (`listBoard`), `:350-358` (`myTasks`): each is a flat `ORDER BY ... LIMIT 2000` (or `500` for `myTasks`) with no `offset`/cursor, so a brand or person past that row count silently loses the tail of their list.
    - `listPages` already carries the author's own `ponytail:` note (`pages.ts:68`): *"2000-page cap without paging; keyset paging arrives with the crawler (P6) when inventories grow."* `GET /keywords` in the RESEARCH module was since given real `limit`/`offset` pagination (see [Keywords — Improvements](../../research/keywords/improvements.md)) — the same pattern is the natural next step for `listPages`/`listBoard`/`myTasks` once a brand's page count approaches the cap.
2. **`GET /notices` Loads All Candidates Server-Side — Suggested**
    - `services/strategy-service/src/application/notices.ts:187`: `notice_candidates` query has a flat `LIMIT 3000`, no cursor; same shape as the board/task lists above.
