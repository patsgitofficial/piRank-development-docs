# Authority APIs

**Route:** `/w/:wid/b/:bid/authority/:tab?` (tabs: `backlinks`, `link-gap`, `link-audit`, `outreach`, `communities`, `digital-pr`)
**Base Path:** `integration-service` (`:4006`), `…` = `/v1/workspaces/:workspaceId/brands/:brandId/data`

**Cookie / CSRF rule:** Browser `POST`/`PATCH`/`PUT`/`DELETE` requests require `x-csrf-token` matching the `acme_csrf` cookie.
**Spend gate:** Paid lookups (`backlinks`, `link-gap`) return `{status: 'confirm', estimate}` before any external fetch; the client resends with `confirm: true` only after the person accepts the cost.

---

## 1. Backlinks & Link Gap (`integration-service`, `:4006`)

| Method | Path | Permission | Body | Description |
|---|---|---|---|---|
| `POST` | `…/backlinks` | `brand.edit` | `{ confirm, maxCredits? }` | Fetch/refresh the brand's own backlinks (paid, spend-gated) |
| `POST` | `…/link-gap` | `brand.edit` | `{ competitors: string[1..4], confirm, maxCredits?, savedOnly? }` | Sites linking to up to 4 competitors but not to you (paid, spend-gated) |

## 2. Link Audit (`integration-service`, `:4006`)

| Method | Path | Permission | Body | Description |
|---|---|---|---|---|
| `GET` | `…/link-audit` | `brand.read` | — | Risky-looking links from already-fetched backlink data (no extra spend); `unavailable` until backlinks are fetched once |
| `POST` | `…/link-audit/review` | `brand.edit` | `{ sourceDomain, decision: 'safe'\|'look_closer'\|'ignore'\|'watch' }` | Record a person's decision on a linking site |

## 3. AI Link Advice (`integration-service`, `:4006`)

`task`: `'backlink_check' | 'backlink_suggestions'`

| Method | Path | Permission | Body | Description |
|---|---|---|---|---|
| `GET` | `…/links/ai/:task` | `brand.read` | — | Poll the latest AI task result (`queued`/`done`/`failed`/`blocked`) |
| `POST` | `…/links/ai/:task` | `brand.edit` | `{ competitors: string[0..4], maxCredits? }` | Start an AI backlink check or link-gap prospect suggestion run |

## 4. Outreach Records & Drafts (`integration-service`, `:4006`)

| Method | Path | Permission | Body | Description |
|---|---|---|---|---|
| `GET` | `…/outreach` | `brand.read` | — | List outreach records |
| `POST` | `…/outreach` | `brand.edit` | `{ site, origin?, note?, targetUrl? }` | Add a prospect manually |
| `PATCH` | `…/outreach/:id` | `brand.edit` | `{ status?, note?, relationship? }` | Update stage, note, or relationship |
| `GET` | `…/outreach/move-wait` | `brand.read` | — | Old addresses waiting on fresh backlinks after a URL move |
| `GET` | `…/outreach/prospects` | `brand.read` | — | Vetted prospects + confirmed-fact count, for the To vet/Send/Contacted tabs |
| `POST` | `…/outreach/vet` | `brand.edit` | — | Find and vet new prospects (rate-limited: 30/hour/brand) |
| `PATCH` | `…/outreach/:id/decision` | `brand.edit` | `{ decision: 'send'\|'cut', reason }` | Override a prospect's vetting decision |
| `POST` | `…/outreach/drafts` | `brand.edit` | `{ recordIds?: uuid[1..20], maxCredits? }` | Write AI outreach email drafts for Send-stage prospects |
| `GET` | `…/outreach/drafts/:id` | `brand.read` | — | Read a draft |
| `PATCH` | `…/outreach/drafts/:id` | `brand.edit` | `{ subject?, body }` | Edit a draft |
| `POST` | `…/outreach/drafts/:id/approve` | `brand.edit` | — | Approve a draft |
| `POST` | `…/outreach/drafts/:id/copied` | `brand.edit` | `{ how: 'copy'\|'email' }` | Record that a draft was copied or opened in an email app (nothing is sent by the platform) |

## 5. Communities (`integration-service`, `:4006`)

| Method | Path | Permission | Body | Description |
|---|---|---|---|---|
| `GET` | `…/communities` | `brand.read` | — | List Reddit/Quora threads found from existing Google results |
| `POST` | `…/communities/find` | `brand.edit` | `{ keywords: string[1..50], confirm, maxCredits? }` | Find threads for chosen keywords (paid, spend-gated) |
| `PATCH` | `…/communities/:id` | `brand.edit` | `{ checklist?, status? }` | Update a thread's reply checklist or status |
| `POST` | `…/communities/:id/reply-draft` | `brand.edit` | — | Write an AI reply draft for a thread |

## 6. Listings & Digital PR (`integration-service`, `:4006`)

| Method | Path | Permission | Body | Description |
|---|---|---|---|---|
| `GET` | `…/listing-kit` | `brand.read` | — | Get the directory listing kit (name, descriptions, categories, founders, pricing) |
| `POST` | `…/listing-kit/generate` | `brand.edit` | — | Write the kit with AI from confirmed brand facts (rate-limited: 20/hour/brand) |
| `PUT` | `…/listing-kit` | `brand.edit` | `{ content, confirm? }` | Save or confirm the kit |
| `GET` | `…/listing-targets` | `brand.read` | — | List the team's own directory tracking list |
| `POST` | `…/listing-targets` | `brand.edit` | `{ name, url?, note? }` | Add a directory |
| `PATCH` | `…/listing-targets/:id` | `brand.edit` | `{ status?, note? }` | Update a directory's status/note |
| `DELETE` | `…/listing-targets/:id` | `brand.edit` | — | Remove a directory |
| `GET` | `…/press-releases` | `brand.read` | — | List press release drafts |
| `POST` | `…/press-releases` | `brand.edit` | `{ angle, factIds: uuid[1..10], maxCredits? }` | Write a press release draft with AI from confirmed facts |

**Not yet available:** "Finding journalists, podcasts and newsletters" (Digital PR sub-tab) — needs a media data source, no API exists yet.
