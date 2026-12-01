# Pages APIs

**Route:** `/w/:wid/b/:bid/pages`
**Base Path:** `…` = `/v1/workspaces/:workspaceId/brands/:brandId` (`strategy-service`, `:4002`, except Page Score & Recheck Results which live in `site-analysis-service`, `:4005`)

**Cookie / CSRF rule:** Browser `POST`/`PATCH`/`PUT`/`DELETE` requests require `x-csrf-token` matching the `acme_csrf` cookie.
**Optimistic locking:** `PATCH` routes require `If-Match: "v<version>"` (returned in `ETag` or `version`).
**Role note:** `implementer` sees only pages/tasks with a brief item assigned to them (`loadPage`/`listPages`/`listBoard` filter server-side).

---

## 1. Page Inventory (`strategy-service`)

| Method | Path | Permission | Body / Query | Description |
|---|---|---|---|---|
| `GET` | `…/pages` | `pages.read` | — | List pages (`ORDER BY path LIMIT 2000`, no pagination) |
| `POST` | `…/pages` | `pages.edit` | `{ entries: [{ value }] }` | Bulk-add pages by URL or path (`201`); returns `{ added, skipped }` |
| `GET` | `…/pages/:pageId` | `pages.read` | — | Page detail: items, overlap, search questions, last recheck |
| `PATCH` | `…/pages/:pageId` | `pages.edit` | `If-Match` + `{ pageType?, plan?, planReason?, protected?, excluded? }` | Update page (`excluded` requires `brand.manage`) |
| `PUT` | `…/pages/importance` | `brand.edit` | `{ pageIds, importance }` | Bulk-set page importance (money/support/normal) |
| `GET` | `…/pages/:pageId/history` | `pages.read` | — | Page event history |
| `POST` | `…/pages/:pageId/search-questions` | `pages.edit` | `{ questions: string[1..10] }` | Attach "People also ask" questions to a page |

---

## 2. Checklist Items & Comments (`strategy-service`)

| Method | Path | Permission | Body / Headers | Description |
|---|---|---|---|---|
| `POST` | `…/pages/:pageId/items` | `pages.edit` | `{ group, title, currentValue?, why, verifyHow, verifyField }` | Add a brief/checklist item (`201`) |
| `PATCH` | `…/pages/:pageId/items/:id` | `pages.edit` | `If-Match` + item fields | Edit item |
| `DELETE` | `…/pages/:pageId/items/:id` | `pages.edit` | — | Remove item |
| `POST` | `…/pages/:pageId/items/:id/assign` | `pages.edit` | `{ assigneeId, assigneeLabel, dueAt }` | Assign item owner / due date |
| `POST` | `…/pages/:pageId/items/:id/status` | `tasks.update_own` | `{ status, reason? }` | Set item status (implementer can only touch own assignments) |
| `POST` | `…/pages/:pageId/items/:id/waive` | `settings.manage` | `{ reason }` | Waive an item permanently |
| `POST` | `…/pages/:pageId/comments` | `tasks.update_own` | `{ text }` | Comment on a page |
| `POST` | `…/pages/:pageId/tasks/from-template` | `pages.edit` | `{ query, templates?, questions?, ideas? }` | Generate checklist items from a Close-to-page-one template (`201`) |

---

## 3. Rechecks & Live-Page Verification (`strategy-service` + `site-analysis-service`)

| Method | Path | Permission | Body | Description |
|---|---|---|---|---|
| `POST` | `…/rechecks` | `tasks.update_own` | `{ pageIds: uuid[1..100], note? }` | Queue a live-page re-check (`202`) |
| `POST` | `…/pages/:pageId/rechecks/:id/dispute` | `tasks.update_own` | `{ reason }` | Dispute a recheck result (`201`) |
| `GET` | `…/page-score?path=` | `pages.read` | — | Current score for a page path (`site-analysis-service`) |
| `GET` | `…/recheck-results/:id` | `pages.read` | — | Evidence from a recheck run: status, title, meta, H1 (`site-analysis-service`) |

---

## 4. Tasks Board & My Tasks (`strategy-service`)

| Method | Path | Permission | Query | Description |
|---|---|---|---|---|
| `GET` | `…/tasks` | `pages.read` | — | Kanban board of open brief items (`LIMIT 2000`, no pagination) |
| `GET` | `/v1/workspaces/:workspaceId/my-tasks` | `tasks.update_own` | — | Cross-brand list of items assigned to the caller (`LIMIT 500`, no pagination) |
| `POST` | `…/tasks/export` | `pages.edit` (step-up) | `{ connector: 'jira', itemIds: uuid[1..200] }` | Export selected tasks to Jira |
| `GET` | `…/tasks/exports` | `pages.read` | — | Status of task exports |

---

## 5. Close to Page One (`strategy-service`)

| Method | Path | Permission | Body / Query | Description |
|---|---|---|---|---|
| `GET` | `…/close-to-page-one/context` | `brand.read` | — | Candidate keyword rows close to ranking #1 |
| `GET` | `…/close-to-page-one/compare` | `brand.read` | `?pageId&query` | Compare the page against the current top result (in-app only) |
| `POST` | `…/close-to-page-one/compare` | `brand.edit` | `{ pageId, query, confirm?, maxCredits, ownKey? }` | Request an AI compare (credits) |
| `POST` | `…/close-to-page-one/ideas` | `brand.edit` | `{ pageId, query, maxCredits }` | Request improvement ideas (`202`) |

---

## 6. Focus Sprints (`strategy-service`)

| Method | Path | Permission | Body / Query | Description |
|---|---|---|---|---|
| `GET` | `…/focus-sprints` | `brand.read` | `?pageId` | List focus sprints |
| `POST` | `…/focus-sprints` | `pages.edit` | `{ pageId, query, days: 14..90 }` | Start a focus sprint (`201`) |
| `POST` | `…/focus-sprints/:id/stop` | `pages.edit` | — | Stop a sprint |
| `PUT` | `…/focus-sprints/:id/steps/:key` | `pages.edit` | `{ done }` | Toggle a sprint checklist step |

---

## 7. Page Importance & Internal Link Suggestions (`strategy-service`)

Shared with [Site audit APIs](../site-audit/apis.md) (§9) — the same `link-suggestions` endpoints back both the Pages importance flow and the Site audit internal-links tool.

| Method | Path | Permission | Body | Description |
|---|---|---|---|---|
| `GET` | `…/link-suggestions` | `brand.read` | — | List internal-link suggestions to money pages |
| `POST` | `…/link-suggestions` | `brand.edit` | `{ targetPageIds? }` | Request new suggestions |
| `POST` | `…/link-suggestions/:id/task` | `pages.edit` | — | Turn a suggestion into a checklist item |
| `POST` | `…/link-suggestions/:id/skip` | `pages.edit` | — | Dismiss a suggestion |

---

## 8. Search Engine Notices (`strategy-service`)

| Method | Path | Permission | Body / Query | Description |
|---|---|---|---|---|
| `GET` | `…/notices/settings` | `brand.read` | — | Notices enabled flag, engines version |
| `PUT` | `…/notices/settings` | `settings.manage` | `{ enabled, enginesVersion }` | Toggle notices |
| `POST` | `…/notices/check-key` | `pages.edit` | — | Verify search-console key (rate-limited 20/hr) |
| `POST` | `…/notices/key-task` | `pages.edit` | — | Create a task to add the key (`201`) |
| `GET` | `…/notices` | `brand.read` | — | List notice candidates (`LIMIT 3000`) |
| `POST` | `…/notices/batches` | `pages.edit` | `{ ids: uuid[1..2000] }` | Create a notice batch (`LIMIT 30` recent batches shown) |
| `POST` | `…/notices/batches/:id/approve` | `brand.read` | `{ digest }` | Approve & send a batch |
| `POST` | `…/notices/batches/:id/reject` | `brand.read` | `{ reason? }` | Reject a batch |

---

## 9. Settings (`strategy-service`)

| Method | Path | Permission | Body / Headers | Description |
|---|---|---|---|---|
| `GET` | `…/settings/criteria` | `brand.read` | — | "Meets our criteria" score thresholds per page type (`ETag`) |
| `PUT` | `…/settings/criteria` | `settings.manage` | `If-Match` + `{ value }` | Update thresholds |
