# Audiences & Markets APIs

**Route:** `/w/:wid/b/:bid/audiences`
**Base Path:** `strategy-service` (`:4002`), `…` = `/v1/workspaces/:workspaceId/brands/:brandId`

**Cookie / CSRF rule:** Browser `POST`/`PATCH`/`PUT`/`DELETE` requests require `x-csrf-token` matching the `acme_csrf` cookie.
**Optimistic locking:** `PATCH` routes require `If-Match: "v<version>"` (returned in `ETag` or `version`).

---

## 1. Audiences (`strategy-service`, `:4002`)

| Method | Path | Permission | Body / Headers | Description |
|---|---|---|---|---|
| `GET` | `…/audiences` | `brand.read` | `?includeDisabled=true\|false` | List audiences |
| `GET` | `…/audiences/:id` | `brand.read` | — | Get single audience (returns `ETag`) |
| `POST` | `…/audiences` | `brand.edit` | `{ name, attributes?, offeringIds?, marketIds? }` | Add audience (`201`) |
| `PATCH` | `…/audiences/:id` | `brand.edit` | `If-Match` + `{ name?, attributes?, offeringIds?, marketIds? }` | Update audience |
| `POST` | `…/audiences/:id/decision` | `brand.edit` | `{ action: 'confirm'\|'reject'\|'keep' }` | Confirm, reject, or dismiss `"Needs another look"` |
| `POST` | `…/audiences/:id/enabled` | `brand.edit` | `{ enabled: boolean }` | Enable or switch off an audience |
| `POST` | `…/audiences/reorder` | `brand.edit` | `{ ids: uuid[] }` | Update audience priority order |
| `POST` | `…/audiences/merge` | `brand.edit` | `{ keepId, otherIds, name? }` | Merge multiple audiences |
| `POST` | `…/audiences/:id/split` | `brand.edit` | `{ names: string[] }` | Split audience into 2–6 segments (`201`) |

---

## 2. Markets (`strategy-service`, `:4002`)

| Method | Path | Permission | Body | Description |
|---|---|---|---|---|
| `GET` | `…/markets` | `brand.read` | — | List target markets |
| `POST` | `…/markets` | `brand.edit` | `{ country, region?, city?, language? }` | Add market (`201`) |
| `POST` | `…/markets/:id/primary` | `brand.edit` | — | Set primary market (flags affected audiences) |
| `POST` | `…/markets/:id/decision` | `brand.edit` | `{ action: 'confirm'\|'reject' }` | Confirm or reject AI-proposed market |
| `DELETE` | `…/markets/:id` | `brand.edit` | — | Remove market |
