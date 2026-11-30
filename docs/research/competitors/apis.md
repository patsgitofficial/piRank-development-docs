# Competitors APIs

**Route:** `/w/:wid/b/:bid/competitors/:tab?`  
**Frontend:** `apps/web/src/features/research/Competitors.tsx`, `CompetitorData.tsx`, `comparison.tsx`  
**Base Paths:**

- Strategy: `/v1/workspaces/:workspaceId/brands/:brandId` → `strategy-service` (`4002`)
- Content: `/v1/workspaces/:workspaceId/brands/:brandId` → `content-service` (`4003`)
- Site Analysis: `/v1/workspaces/:workspaceId/brands/:brandId` → `site-analysis-service` (`4004`)
- Integration Data: `/v1/workspaces/:workspaceId/brands/:brandId/data` → `integration-service` (`4006`)

---

## 1. Competitor CRUD, Facts & Comparison Planning (`strategy-service`)

| Method | Endpoint | Purpose | Status |
|---|---|---|---|
| `GET` | `/competitors` | List competitors for the brand | Working |
| `POST` | `/competitors` | Add a competitor (`name`, `domain`, `type`, `why`) | Working |
| `PATCH` | `/competitors/:id` | Update `name`, `type`, `why`, or `shortlisted` | Working |
| `DELETE` | `/competitors/:id` | Remove a competitor | Working |
| `POST` | `/competitors/:id/decision` | `confirm`, `not_competitor` (requires reason), or `restore` | Working |
| `GET` | `/competitors/:id/facts` | List extracted facts about a competitor | Working |
| `POST` | `/competitors/:id/read-page` | Crawl & extract facts from a competitor URL (rate-limited, spend-gated) | Working |
| `POST` | `/competitor-facts/:id/decision` | `confirm`, `reject`, or `recheck` a competitor fact | Working |
| `POST` | `/plan/comparison/preview` | Preview a comparison page (`vs`, `alternatives`, `best_for`) | Working |
| `POST` | `/plan/comparison` | Add a comparison page to the content plan | Working |
| `POST` | `/plan` | Create a content plan item from "What's new" | Working |

## 2. Competitor Monitoring, External Lookups & Briefs

| Method | Endpoint | Service | Purpose | Status |
|---|---|---|---|---|
| `GET` | `/competitors/whats-new?days=` (`7` or `30`) | `site-analysis-service` | Sitemap diff of new/removed competitor URLs | Working |
| `POST` | `/data/domain-overview` | `integration-service` | Domain overview & keyword estimates (Compare & Site tabs) | Working |
| `POST` | `/data/serp` | `integration-service` | SERP lookup for competitor overlap (SERP tab) | Working |
| `POST` | `/content` | `content-service` | Create a content brief from a SERP keyword | Working |

## 3. Context Reads (`strategy-service`)

- `GET /keywords`, `GET /audiences`
