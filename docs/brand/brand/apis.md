# Brand APIs

**Route:** `/w/:wid/b/:bid/brand`
**Base Paths:**

- `account-service` (`:4001`): `/v1/workspaces/:workspaceId/brands`
- `strategy-service` (`:4002`): `…` = `/v1/workspaces/:workspaceId/brands/:brandId`

**Cookie / CSRF rule:** Browser `POST`/`PATCH`/`PUT`/`DELETE` requests require `x-csrf-token` matching the `acme_csrf` cookie.
**Optimistic locking:** `PATCH` routes require `If-Match: "v<version>"` (returned in `ETag` or `version`).

---

## 1. Brand Management (`account-service`, `:4001`)

| Method | Path | Permission | Body / Query | Description |
|---|---|---|---|---|
| `GET` | `/v1/workspaces/:workspaceId/brands` | `workspace.read` | `?includeArchived=true\|false` | List brands in workspace |
| `POST` | `/v1/workspaces/:workspaceId/brands` | `brand.manage` | `{ name, websiteUrl? }` | Create brand (`201`); emits `account.brand.created` |
| `PATCH` | `/v1/workspaces/:workspaceId/brands/:brandId` | `brand.manage` | `If-Match` + `{ name?, websiteUrl?, status? }` | Update brand name, URL, or archive (`active` \| `archived`) |

---

## 2. Brand Summary & Profile (`strategy-service`, `:4002`)

| Method | Path | Permission | Body / Headers | Description |
|---|---|---|---|---|
| `GET` | `…/summary` | `brand.read` | — | Brand home summary counts |
| `GET` | `…/profile` | `brand.read` | — | List profile fields (`summary`, `category`, `value`, `proof`) |
| `POST` | `…/profile/fields` | `brand.edit` | `{ section, label, value }` | Add confirmed profile field (`201`) |
| `PATCH` | `…/profile/fields/:id` | `brand.edit` | `If-Match` + `{ value }` | Edit profile field; returns `{ data, impact }` |
| `POST` | `…/profile/fields/:id/decision` | `brand.edit` | `{ action: 'confirm'\|'reject'\|'defer', reason? }` | Decide on AI-proposed profile field |
| `POST` | `…/profile/confirm-reviewed` | `brand.edit` | `{ ids: uuid[] }` | Bulk-confirm reviewed AI-proposed fields |
| `GET` | `…/profile/fields/:id/history` | `brand.read` | — | Revision history of a profile field |

---

## 3. Fill Profile from Website & Bulk Drafts (`strategy-service`, `:4002`)

| Method | Path | Permission | Body | Description |
|---|---|---|---|---|
| `GET` | `…/profile-fill` | `brand.read` | — | Get fill status, grades, free-read cooldown (`grade = 0`) |
| `POST` | `…/profile-fill` | `brand.edit` | `{ grade, creditCap?, maxCredits?, aiMaxRun?, aiCap? }` | Start website read & AI extraction (`201`) |
| `POST` | `…/profile-fill/stop` | `brand.edit` | — | Stop a running profile fill |
| `POST` | `…/drafts/publish` | `brand.edit` | `{ section, ids? }` | Publish AI drafts for a section (`summary`, `category`, `value`, `proof`, `offering`, `audience`, `market`, `fact`, `person`, `location`, `voice`) |
| `POST` | `…/drafts/discard` | `brand.edit` | `{ section, ids? }` | Discard AI drafts for a section |

---

## 4. Offerings (`strategy-service`, `:4002`)

| Method | Path | Permission | Body / Headers | Description |
|---|---|---|---|---|
| `GET` | `…/offerings` | `brand.read` | — | List offerings |
| `POST` | `…/offerings` | `brand.edit` | `{ name, description? }` | Add offering (`201`) |
| `PATCH` | `…/offerings/:id` | `brand.edit` | `If-Match` + `{ name?, description? }` | Update offering |
| `POST` | `…/offerings/:id/decision` | `brand.edit` | `{ action: 'confirm'\|'reject' }` | Confirm or reject AI-proposed offering |
| `DELETE` | `…/offerings/:id` | `brand.edit` | — | Remove offering |

---

## 5. Brand Voice (`strategy-service`, `:4002`)

| Method | Path | Permission | Body | Description |
|---|---|---|---|---|
| `GET` | `…/voice` | `brand.read` | — | Get current voice, version history, and pending AI draft |
| `POST` | `…/voice/versions` | `brand.edit` | `{ tone?, styleTags?, wordsUse?, wordsAvoid?, claimsNever?, samples? }` | Save a new voice version (`201`) |
| `POST` | `…/voice/versions/:n/restore` | `brand.edit` | — | Restore voice version `n` as a new version (`201`) |

---

## 6. Facts & Proof (`strategy-service`, `:4002`)

`kind`: `'fact' | 'person' | 'location' | 'restricted_claim'`

| Method | Path | Permission | Body / Headers | Description |
|---|---|---|---|---|
| `GET` | `…/facts` | `brand.read` | `?kind=...` | List facts, people, locations, or restricted claims |
| `POST` | `…/facts` | `brand.edit` | `{ kind, text, detail?, sourceName?, sourceUrl? }` | Add fact (`201`) |
| `PATCH` | `…/facts/:id` | `brand.edit` | `If-Match` + `{ text, detail? }` | Edit fact |
| `POST` | `…/facts/:id/decision` | `brand.edit` | `{ action: 'confirm'\|'reject'\|'recheck' }` | Decide on AI-proposed fact |
| `POST` | `…/facts/:id/retire` | `brand.edit` | `{ reason }` | Retire a fact |
| `GET` | `…/facts/:id/uses` | `brand.read` | — | List where the fact is used |
| `POST` | `…/facts/:id/find-uses` | `brand.edit` | — | Scan site/content for one fact (`202`) |
| `POST` | `…/facts/find-uses` | `brand.edit` | — | Scan site/content for all facts (`202`) |
