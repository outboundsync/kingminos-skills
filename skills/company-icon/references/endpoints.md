# company.icon endpoints

Live contract: `GET https://api.kingminos.com/openapi.yaml`. REST and hosted MCP (`https://mcp.kingminos.com`) share the same Bearer inventory. Trimmed copy of the pack map (`api` skill `references/endpoints.md`); `npm run validate` keeps these rows matching it.

## REST ↔ tools

| REST | Tool id (OpenAPI operationId) | Access | Owner / notes |
| --- | --- | --- | --- |
| `GET /v1/capabilities` | `get_capabilities` | R | Catalog + default routing (auth check). |
| `POST /v1/company/icon` | `company_icon` | R | Hosted square `icon_url` stamp decision (`company.icon`). Business misses stay HTTP 200. |
| `GET /v1/runs/{id}` | `get_run` | R | Replay a recorded run. |

| Method | Path | Auth | Purpose |
| --- | --- | --- | --- |
| `POST` | `/v1/company/icon` | Bearer | Company icon (`company.icon`) — KingMinos-hosted `icon_url` only. |
| `GET` | `/v1/runs/{id}` | Bearer | Replay a recorded run. |
| `GET` | `/v1/capabilities` | Bearer | Catalog + default routing (auth check). |

## Request

`CompanyIconInput` keys are always present on the echo (`name`, `domain`, `website`, `email`) and may be null.

| Field | Required | Notes |
| --- | --- | --- |
| `domain` | subject required | Or `website` / `email` → same registrable domain after hygiene |
| `name` | no | Optional corroboration |
| `website` | no | |
| `email` | no | |
| `external_ref` | no | Client correlation key; echoed |
| `schema_version` | no | Pin `"2"`. Must agree with `X-Router-Schema` / `?schema=` |
| `dry_run` | no | Default false |

**Domain** plus optional **`name`**. One server-side implementation — client `routing`, `routing.only`, `path`, and `preset` are silently ignored.

Headers: `Authorization: Bearer $KINGMINOS_API_KEY`. Optional `X-Router-Explain: minimal|default|full`, `X-Router-Schema: 2`, `Idempotency-Key`. `X-Router-Max-Provider-Credits` is not declared: a valid value is ignored; a malformed value is still `400 invalid_routing`.

**CRM:** allowlist `https://logos.kingminos.com` once for image CSP / trusted sites so stamps render.

## Control vs explain

| Layer | Fields | Use |
| --- | --- | --- |
| Control | `answer.outcome`, `es_decision`, `answer.confidence`, `answer.reason_code`, `result.icon_url`, `result.icon_source_url`, `result.flags.low_res` (hit-only) | Branch here |
| Explain | `answer.summary`, `sources` | Humans only |
| Audit | `trace.*` when `explain=full` | Debug |

### Outcomes

| `answer.outcome` | `result.icon_url` | Meaning |
| --- | --- | --- |
| `hit` | `https://logos.kingminos.com/i/{sha256}.png` | **256x256 PNG** on KingMinos logo CDN — stamp when hosted URL + confidence meets path/`min_confidence` ([guidance](https://api.kingminos.com/v1/recipes/guidance)) |
| `no_decision` | null | Wrong-company / junk / empty reject, or fetch/store failure — do not invent an icon |

On a hit, **`result.icon_url` is always** the hosted KingMinos URL — never a raw third-party or site favicon URL in the stamp field. **`result.icon_source_url`** (optional) is the winning source URL for display/debug only, and is null on an unbilled below-floor withhold.

### Low-resolution hits (under 64px source)

When the best accepted source raster is **under 64px**, the Worker still returns a **hosted hit** (**256x256 PNG** on `logos.kingminos.com`). **`answer.confidence`** is `low`, **`result.flags.low_res`** is `true` — default path floor is `low`; integrators may skip low-res in CRM policy. Only **wrong-company**, **junk**, or **empty** images are hard-rejected; **fetch/store failure** is `no_decision` with `icon_url` null.

## Sources (resolve → re-host)

- Picks the best icon candidate; validates, stores, and serves a **256x256 PNG** on `logos.kingminos.com`.
- A square **icon** is preferred over a wider brand **logo** when both exist.
- Connecting your own **Brandfetch** or **ZoomInfo** key (`credentials` skill) adds larger logos for more companies.

## Errors (run not started)

| Status | `error` | Next |
| --- | --- | --- |
| `400` | `validation_failed` / `name_only_unsupported` / `invalid_routing` / `invalid_compliance` / `invalid_explain` / `invalid_schema` / `unsupported_schema` / `zi_credentials_required` / `findymail_credentials_required` / `wiza_credentials_required` / `aiark_credentials_required` / `builtwith_credentials_required` / `brandfetch_credentials_required` / `prospeo_credentials_required` / `apollo_credentials_required` / `companyurlfinder_credentials_required` / `peopledatalabs_credentials_required` / `hginsights_credentials_required` / `enrichcrm_credentials_required` / `lemlist_credentials_required` | Fix input or store BYOK (`credentials`) |
| `401` | `unauthorized` + `detail` | `auth` |
| `409` | `idempotency_conflict` / `idempotency_in_flight` / `idempotency_spent` / `idempotency_replay_unavailable` | New key on `idempotency_conflict`. Do not retry `idempotency_spent`. `429` / `503` retry the same key. A free `no_decision` miss is re-run, not replayed |
| `429` | rate / tenant / key budget | `Retry-After` |
| `503` | `store_unavailable` | Retryable. UNVERIFIED |

Provider skips or re-host failures **inside** a started run stay HTTP 200 (`no_decision`, `icon_url` null).
