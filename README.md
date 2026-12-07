# Derbify Static Fallback Feed

Public static-data & domain-routing fallback repository (contains **zero** app or backend source code).

- `domain.json`: Remote `api_base_url` and `api_backup_url` read by `RemoteDomainManager`.
- `v1/*`: Static JSON fallback endpoints (`v1/app-config`, `v1/sports`, `v1/live`, `v1/channels`, `v1/leagues`, `v1/teams`, etc.) served over GitHub Pages if primary backend servers are unavailable.
