# Company hierarchy endpoints

Live contract: `GET https://api.kingminos.com/openapi.yaml` (also `/openapi.json`). REST and hosted MCP (`https://mcp.kingminos.com`) share the Bearer tool inventory. Trimmed copy of the pack map (`api` skill `references/endpoints.md`); `npm run validate` keeps these rows matching it.

## REST ↔ tools

| REST | Tool id (OpenAPI operationId) | Access | Owner / notes |
| --- | --- | --- | --- |
| `POST /v1/company/hierarchy` | `company_hierarchy` | R | Immediate / ultimate parent + capped (50) subsidiaries. Outcomes `subsidiary` \| `ultimate_parent` \| `no_decision`; hit stamps only `zoominfo_company_id` (hit + non-blank). Input `domain` \| `website` \| `email` (name alone is a 400); disagreeing domain/email/website → `400 domain_website_mismatch`. Paths `speed` (free) \| `balance` (default) \| `accuracy` — the hierarchy lookup bills on the first `FULL_MATCH` only (prices: the `api` skill's pricing reference); legacy `fast`/`value`/`name_only` → `speed`, `auto` → `balance`; `coverage` → `400 invalid_routing`. A matched company with no family (`no_hierarchy_data`) bills 0 and returns no name or identifiers. Subsidiary `*_domain` is often null — join via `zoominfo_company_id`. |
