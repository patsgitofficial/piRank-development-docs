# Competitors — Improvements

1. **Normalized Cache Keys for `domain-overview` — Implemented**
    - `services/integration-service/src/application/data.ts`: `domainOverview` sorts `seeds` before building cache keys so reordered seed keywords hit the cache instead of charging duplicate lookup credits.
