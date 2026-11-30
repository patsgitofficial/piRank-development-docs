# Keywords APIs

**Route:** `/w/:wid/b/:bid/keywords/:tab?`  
**Frontend:** `apps/web/src/features/research/Keywords.tsx`, `KeywordData.tsx`, `SerpGroups.tsx`, `tags.tsx`, `scope.tsx`  
**Base Paths:**

- Strategy: `/v1/workspaces/:workspaceId/brands/:brandId` → `strategy-service` (`4002`)
- Integration Data: `/v1/workspaces/:workspaceId/brands/:brandId/data` → `integration-service` (`4006`)

---

## 1. Keyword Management & Organization (`strategy-service`)

| Method | Endpoint | Purpose | Status |
|---|---|---|---|
| `GET` | `/keywords` (optional `?listId=`, `?limit=`, `?offset=`) | List non-rejected keywords (default limit 5000) | Working |
| `POST` | `/keywords` | Add or CSV-import keywords (with optional `tags`, `list`, `sourceName`) | Working |
| `PATCH` | `/keywords/:id` | Update intent, offering, audience, market, cluster, priority (requires `If-Match`) | Working |
| `POST` | `/keywords/decision` | Bulk `confirm`, `reject`, or `defer` keywords | Working |
| `POST` | `/keywords/cluster` | Bulk assign keywords to a cluster | Working |
| `POST` | `/keywords/to-plan` | Add selected keywords to the content plan | Working |
| `POST` | `/strategy` & `/strategy/themes` | Create strategy (if missing) and promote a cluster to a theme | Working |

## 2. SERP Grouping & Snapshots (`strategy-service`)

| Method | Endpoint | Purpose | Status |
|---|---|---|---|
| `GET` | `/keywords/serp-groups/defaults` | Get default `minShared`, unclustered count, credit cost, plan max | Working |
| `POST` | `/keywords/serp-groups` | Estimate (`confirm: false`) or start (`confirm: true`) SERP-based clustering | Working |
| `GET` | `/keywords/:id/serp` | Read saved SERP snapshot for a keyword | Working |
| `GET` | `/ai/suggestions` | List AI suggestion runs (including `serp_groups` & `keyword_ideas`) | Working |
| `POST` | `/ai/suggestions` | Request AI suggestions (`task: 'keyword_ideas'`) | Working |
| `GET` | `/ai/suggestions/:id/proposals` | List proposed SERP groups for a run | Working |
| `POST` | `/ai/proposals/:id/decision` | Accept or reject a proposed SERP group | Working |

## 3. Clusters, Lists & Tags (`strategy-service`)

| Method | Endpoint | Purpose | Status |
|---|---|---|---|
| `GET` | `/clusters` | List keyword clusters/pillars with total searches & cannibalization rules | Working |
| `POST` | `/clusters` | Create a cluster or sub-cluster | Working |
| `PATCH` | `/clusters/:id` | Rename or lock/unlock a cluster (supports `If-Match`) | Working |
| `DELETE` | `/clusters/:id` | Delete an unlocked cluster | Working |
| `PUT` | `/clusters/:id/rule` | Set cannibalization enforcement (`warn` or `block`) | Working |
| `GET` | `/keyword-lists` | List saved keyword lists | Working |
| `POST` | `/keyword-lists` | Create a keyword list | Working |
| `PATCH` | `/keyword-lists/:id` | Update list `name` or `notes` | Working |
| `DELETE` | `/keyword-lists/:id` | Delete a keyword list | Working |
| `POST` | `/keyword-lists/:id/items` | Add keywords to a list | Working |
| `GET` | `/keyword-tags` | List keyword tags | Working |
| `POST` | `/keyword-tags` | Create a keyword tag (max 50 per brand) | Working |
| `PATCH` | `/keyword-tags/:id` | Rename or recolor a tag | Working |
| `DELETE` | `/keyword-tags/:id` | Delete a tag | Working |
| `POST` | `/keyword-tags/:id/keywords` | Bulk `add` or `remove` a tag on keywords (max 10 tags/keyword) | Working |

## 4. External Keyword Lookups (`integration-service`)

| Method | Endpoint | Purpose | Status |
|---|---|---|---|
| `POST` | `/data/keyword-metrics` | Fetch/estimate search volume, difficulty, CPC, trend (spend-gated) | Working |
| `POST` | `/data/keyword-explorer` | Discover related keywords from a seed (spend-gated) | Working |
| `POST` | `/data/keyword-gap` | Compare keyword rankings against 1–4 competitors (spend-gated) | Working |
| `POST` | `/data/serp` | Fetch/read SERP snapshot for a keyword (spend-gated) | Working |

## 5. Context Reads (`strategy-service`)

- `GET /offerings`, `GET /audiences`, `GET /markets`, `GET /competitors`
