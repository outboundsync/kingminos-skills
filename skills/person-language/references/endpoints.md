# Person language endpoints

Live contract: `GET https://api.kingminos.com/openapi.yaml` (also `/openapi.json`). REST and hosted MCP (`https://mcp.kingminos.com`) share the Bearer tool inventory. Trimmed copy of the pack map (`api` skill `references/endpoints.md`); `npm run validate` keeps these rows matching it.

## REST ↔ tools

| REST | Tool id (OpenAPI operationId) | Access | Owner / notes |
| --- | --- | --- | --- |
| `POST /v1/person/language` | `person_language` | R | Can we engage this person in English — and if not, in what language? (`person.language`). `email` or `linkedin_url` required (top level or under `person`; neither → `400 validation_failed` / `email_or_linkedin_required`); `first_name` / `last_name` are match-only (reject someone else's profile → `person_mismatch`), never infer a language. `result.english` `yes` \| `likely` \| `unconfirmed` \| `unknown` (never "no"); `recommended_language` / `local_language` (ISO 639-1) set only at medium or high; ranked `result.languages`. `routing.path` `speed` (one profile read + language judge) \| `balance` (default: structured sources in turn) \| `accuracy` (every structured source, no early stop); caps in the `api` skill's pricing reference; only `path` / `preset` is read; `coverage` (or any other path) → `400 invalid_routing`. 30-day cache (`skip_cache` / `X-Router-Cache: bypass`); stamp `recommended_language` when set and `answer.confidence` meets path/`min_confidence` floor; a below-floor withhold blanks the headline fields and empties `languages`. API tenants only. → `person-language`. |
