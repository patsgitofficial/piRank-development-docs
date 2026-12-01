# Local APIs

**Route:** `/w/:wid/b/:bid/local/:tab?` (tabs: `overview`, `grid`, `listings`, `reviews`, `profile`)
**Base Paths:**

- `visibility-service` (`:4007`): `…` = `/v1/workspaces/:workspaceId/brands/:brandId`
- `integration-service` (`:4006`): `…data` = `/v1/workspaces/:workspaceId/brands/:brandId/data`

**Cookie / CSRF rule:** Browser `POST`/`PATCH`/`PUT`/`DELETE` requests require `x-csrf-token` matching the `acme_csrf` cookie.
**Spend gate:** Reading a business profile/reviews or scanning a rank grid returns `{status: 'confirm', estimate}` before any external fetch (profile/reviews), or shows the cost up front (grid scan); nothing is fetched until the person confirms.
**Plan gating:** `local_grid` is a premium feature — on a plan without it, `usage.locked` is `true` and every write action is blocked client-side with an upgrade prompt; the server still enforces `assertPlanFeature`.

---

## 1. Places (`visibility-service`, `:4007`)

| Method | Path | Permission | Body | Description |
|---|---|---|---|---|
| `GET` | `…/local/places` | `brand.read` | — | List confirmed business locations |
| `POST` | `…/local/places` | `brand.edit` | `{ market, placeId, cid?, name, address?, domain?, lat, lng }` | Confirm "this is our business" (`201`) |
| `PATCH` | `…/local/places/:id` | `brand.edit` | `{ lat, lng }` | Move the business pin |
| `DELETE` | `…/local/places/:id` | `brand.edit` | — | Remove a place (also archives its grids) |

## 2. Rank Grids (`visibility-service`, `:4007`)

| Method | Path | Permission | Body | Description |
|---|---|---|---|---|
| `GET` | `…/local/grids` | `brand.read` | — | List rank grids + plan usage (`grids`, `points` this month) |
| `POST` | `…/local/grids` | `brand.edit` | `{ place, keyword, size: 3\|5\|7, spacingKm, device, language, frequency }` | Create a grid (`201`) |
| `GET` | `…/local/grids/:id` | `brand.read` | `?scan=<uuid>` | Grid view: points, headline, change vs. the previous comparable scan |
| `PATCH` | `…/local/grids/:id` | `brand.edit` | `{ frequency: 'manual'\|'weekly'\|'monthly' }` | Change the check schedule |
| `DELETE` | `…/local/grids/:id` | `brand.edit` | — | Remove a grid |
| `POST` | `…/local/grids/:id/scan` | `brand.edit` | `{ maxCredits? }` | Check now (paid, spend-gated; rate-limited 20/hour/brand); `202` |

## 3. Business Profile & Reviews (`integration-service`, `:4006`)

| Method | Path | Permission | Body / Query | Description |
|---|---|---|---|---|
| `POST` | `…data/local/find` | `brand.edit` | `{ text, market, confirm, savedOnly?, maxCredits? }` | Search for "is this your business?" candidates (paid, spend-gated) |
| `GET` | `…data/local/saved` | `brand.read` | `?placeId=` | Saved profile + reviews for a confirmed place, if already read |
| `POST` | `…data/local/profile` | `brand.edit` | `{ placeId, confirm, savedOnly?, maxCredits? }` | Read business profile (category, phone, hours, rating) (paid, spend-gated) |
| `POST` | `…data/local/reviews` | `brand.edit` | `{ placeId, confirm, savedOnly?, maxCredits? }` | Read the newest reviews (kept 30 days, never exported/sent to AI) (paid, spend-gated) |

## 4. Cross-module action

| Method | Path | Permission | Body | Description |
|---|---|---|---|---|
| `POST` | `/v1/workspaces/:workspaceId/brands/:brandId/content` | `brand.edit` | `{ title, channel }` | "Create brief" from a rank-grid point — owned by `content-service` (`:4003`), not Local's own services |

**Not yet available:** "Listings" (directory listing corrections) and "Business Profile" tabs — both need Google-approved access; no API exists yet, the UI shows a static "Unavailable" message.
