# Rankings APIs

**Route:** `/w/:wid/b/:bid/rankings/:tab?`  
**Frontend:** `apps/web/src/features/visibility/Rankings.tsx`, `data.tsx`  
**Base Paths:**

- Visibility: `/v1/workspaces/:workspaceId/brands/:brandId` → `visibility-service` (`4007`)
- Content: `/v1/workspaces/:workspaceId/brands/:brandId` → `content-service` (`4003`)
- Strategy: `/v1/workspaces/:workspaceId/brands/:brandId` → `strategy-service` (`4002`)

---

## 1. Rank Projects, Checks, Matrix & Alerts (`visibility-service`)

| Method | Endpoint | Purpose | Status |
|---|---|---|---|
| `GET` | `/rank-projects` | List rank tracking projects for the brand | Working |
| `POST` | `/rank-projects` | Create a rank tracking project and trigger initial check | Working |
| `GET` | `/rank-projects/:id` (optional `?device=`) | Project overview, summary metrics, latest check status, and rows | Working |
| `GET` | `/rank-projects/:id/matrix` (optional `?device=`) | Historical rank matrix (keywords × last 26 whole checks) | Working |
| `PATCH` | `/rank-projects/:id` | Update `status` (`active` or `paused`), `frequency`, `device`, `pinned`, `confirmDrops` (supports `If-Match`) | Working |
| `DELETE` | `/rank-projects/:id` | Delete a rank project | Working |
| `POST` | `/rank-projects/:id/check` | Trigger manual check (full project: 3/day; single keyword: 20/day) | Working |
| `GET` | `/rank-projects/:id/history?keyword=&device=` (optional `&limit=`) | Position & URL history for a single keyword (up to 400 points) | Working |
| `GET` | `/rank-projects/:id/rules` | Get alert rules (`drop`, `left_top10`, `entered_top10`) | Working |
| `PUT` | `/rank-projects/:id/rules` | Update alert rule thresholds and enabled flags | Working |
| `GET` | `/alerts` (optional `?limit=`, `?offset=`) | List open or expired-snooze ranking alerts (default limit 200) | Working |
| `POST` | `/alerts/:id` | `snooze` (7 days) or `dismiss` an alert | Working |

## 2. Cross-Service Actions & Context Reads

- `POST /content` (`content-service`): Create a content brief from a ranking keyword drawer ("Improve ranking").
- `GET /keywords`, `GET /competitors`, `GET /markets` (`strategy-service`): Populate the "New rank project" dialog.
