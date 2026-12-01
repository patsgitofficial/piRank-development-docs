# Site Audit APIs

**Route:** `/w/:wid/b/:bid/site-audit`
**Base Path:** `…` = `/v1/workspaces/:workspaceId/brands/:brandId` (`site-analysis-service`, `:4005`, except Reviews, Page Importance & Link Suggestions which live in `strategy-service`, `:4002`, and Page Speed in `integration-service`, `:4006`)

**Cookie / CSRF rule:** Browser `POST`/`PATCH`/`PUT`/`DELETE` requests require `x-csrf-token` matching the `acme_csrf` cookie.
**Access note:** Test-site previews, ownership, and site signatures require `pages.edit`/`settings.manage` — API keys and assistants never hold these permissions (`inAppOnly`/`secretBody`/`stepUp` guarded).

---

## 1. Site Audits (`site-analysis-service`)

| Method | Path | Permission | Body / Query | Description |
|---|---|---|---|---|
| `GET` | `…/audits` | `brand.read` | — | List crawl runs (`LIMIT 50`) + weekly schedule |
| `POST` | `…/audits` | `pages.edit` | — | Start a new audit (`202`; rate-limited 10/hr per brand) |
| `GET` | `…/audits/:id` | `brand.read` | — | Audit run summary |
| `GET` | `…/audits/:id/issues` | `brand.read` | — | Findings grouped by check (no pagination; all findings for the run) |
| `GET` | `…/audits/:id/pages` | `brand.read` | — | Crawled pages for the run (no pagination; inbound-link count is a correlated subquery per row) |
| `GET` | `…/audits/:id/link-map` | `brand.read` | — | Internal link graph for the run (no pagination) |
| `GET` | `…/audits/compare` | `brand.read` | `?a&b` | Diff two audit runs |
| `GET` | `…/audits/:id/fix-first` | `brand.read` | — | "Fix first" prioritized subset of findings |

---

## 2. Findings (`site-analysis-service`)

| Method | Path | Permission | Body | Description |
|---|---|---|---|---|
| `POST` | `…/findings/:id/wont-fix` | `pages.edit` | `{ reason }` | Mark a finding as won't-fix |
| `POST` | `…/findings/:id/explain` | `pages.edit` | `{ maxCredits? }` | Request an AI explanation (`202`, rate-limited 30/hr) |
| `GET` | `…/findings/:id/explanation` | `brand.read` | — | Poll for the explanation |

---

## 3. Test Site Previews (`site-analysis-service`)

| Method | Path | Permission | Body | Description |
|---|---|---|---|---|
| `GET` | `…/previews` | `pages.edit` | — | List preview crawls (in-app only) |
| `POST` | `…/previews` | `settings.manage` (step-up) | `{ address, allowed: true, signIn? }` | Crawl a staging/test site (`202`; 10/day, secret body) |
| `GET` | `…/previews/:id` | `pages.edit` | — | Preview run result |
| `DELETE` | `…/previews/:id` | `settings.manage` | — | Delete a preview run |

---

## 4. Site Access & Ownership (`site-analysis-service`)

| Method | Path | Permission | Body | Description |
|---|---|---|---|---|
| `GET` | `/v1/workspaces/:workspaceId/site-access` | `settings.manage` | — | Whether password/signature crawling is configured at deployment level |
| `GET` | `…/site-signatures` | `settings.manage` | — | List HTTP-signature credentials for protected test sites |
| `POST` | `…/site-signatures` | `settings.manage` (step-up) | `{ name, host, signatureInput, signature, expiresOn, allowed: true }` | Add a signature (`201`, 20/hr, secret body) |
| `DELETE` | `…/site-signatures/:id` | `settings.manage` | — | Remove a signature |
| `GET` | `…/ownership` | `pages.edit` | — | Domain-ownership verification status |
| `POST` | `…/ownership/check` | `pages.edit` | — | Re-check ownership (`202`, 20/hr) |

---

## 5. URL Move Assistant (`site-analysis-service`)

| Method | Path | Permission | Body / Query | Description |
|---|---|---|---|---|
| `GET` | `…/moves` | `brand.read` | — | List planned/active site moves |
| `POST` | `…/moves` | `pages.edit` | `{ kind, oldBase, newBase, confirmNewDomain? }` | Create a move (`201`) |
| `GET` | `…/moves/:id` | `brand.read` | — | Move detail |
| `POST` | `…/moves/:id/cancel` | `pages.edit` | — | Cancel a move |
| `GET` | `…/moves/:id/rows` | `brand.read` | `?filter&cursor&limit` | List redirect rows (cursor-paginated, `LIMIT ≤500`) |
| `POST` | `…/moves/:id/rows/build` | `pages.edit` | — | Auto-build rows from the old site's known URLs |
| `POST` | `…/moves/:id/rows/import` | `pages.edit` | `{ text }` | Bulk-import redirect rows from pasted CSV |
| `PATCH` | `…/moves/:id/rows/:rowId` | `pages.edit` | `{ newUrl, closest? }` | Edit one redirect row |
| `GET` | `…/moves/:id/export` | `brand.read` | `?format=csv\|nginx\|apache\|netlify\|vercel\|next` | Export redirect rules |
| `PUT` | `…/moves/:id/checklist/:key` | `pages.edit` | `{ done }` | Toggle a move checklist step |
| `POST` | `…/moves/:id/checklist/:key/tasks` | `pages.edit` | — | Turn a checklist step into page tasks |
| `POST` | `…/moves/:id/launch` | `pages.edit` | — | Launch (go live with) the move |
| `POST` | `…/moves/:id/check` | `pages.edit` | — | Re-check redirect health now (`202`, 10/hr) |
| `POST` | `…/moves/:id/offer-notice` | `pages.edit` | — | Offer a search-engine change-of-address notice (`202`, 10/hr) |

---

## 6. Server Logs (`site-analysis-service`)

| Method | Path | Permission | Body | Description |
|---|---|---|---|---|
| `POST` | `…/server-logs` | `settings.manage` | `{ text }` | Upload a server log for crawl-verification |
| `GET` | `…/server-logs` | `brand.read` | — | Latest uploaded log summary |

---

## 7. Review Cycles (`strategy-service`)

| Method | Path | Permission | Body | Description |
|---|---|---|---|---|
| `GET` | `…/reviews` | `brand.read` | — | List review-cycle runs |
| `POST` | `…/reviews` | `pages.edit` | — | Run a review cycle now (`202`, 5/hr) |
| `GET` | `…/reviews/:id` | `brand.read` | — | Review run detail |

---

## 8. Page Speed (`integration-service`)

| Method | Path | Permission | Body / Query | Description |
|---|---|---|---|---|
| `GET` | `…/page-speed` | `brand.read` | `?device=phone\|desktop` | Saved PageSpeed scores |
| `POST` | `…/page-speed` | `brand.edit` | `{ urls, device }` | Fetch fresh PageSpeed scores |
| `POST` | `…/page-speed/lab` | `brand.edit` | `{ urls, device, confirm?, savedOnly?, maxCredits }` | Request lab-data PageSpeed run (credits) |

---

## 9. Internal Link Suggestions (`strategy-service`)

Shared with [Pages APIs](../pages/apis.md) (§7) — see that page for the endpoint table.

---

## 10. Search Landscape & Public Crawler Info

| Method | Path | Permission | Query | Description |
|---|---|---|---|---|
| `GET` | `/v1/workspaces/:workspaceId/search-updates` | `workspace.read` | — | Google algorithm update feed (`visibility-service`) |
| `GET` | `…/search-updates/:id` | `brand.read` | — | Update detail + affected keywords (in-app only; `visibility-service`) |
| `GET` | `/v1/public/crawler` | `public` | — | Crawler identity, user agent, network addresses, `robots.txt` snippet (cached 1h) |
