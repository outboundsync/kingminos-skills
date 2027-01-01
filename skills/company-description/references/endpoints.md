# company.description endpoints

Live contract: `GET https://api.kingminos.com/openapi.yaml`. Integrator walk-through: [kingminos.com/docs/api/company-description/](https://kingminos.com/docs/api/company-description/). REST and hosted MCP (`https://mcp.kingminos.com`) share the same Bearer inventory. Trimmed copy of the pack map (`api` skill `references/endpoints.md`); `npm run validate` keeps these rows matching it.

## REST ↔ tools

| REST | Tool id (OpenAPI operationId) | Access | Owner / notes |
| --- | --- | --- | --- |
| `GET /v1/capabilities` | `get_capabilities` | R | Catalog + default routing (auth check). |
| `POST /v1/company/description` | `company_description` | R | Company description stamp decision (`company.description`). Business misses stay HTTP 200. |
| `GET /v1/runs/{id}` | `get_run` | R | Replay a recorded run. |

| Method | Path | Auth | Purpose |
| --- | --- | --- | --- |
| `POST` | `/v1/company/description` | Bearer | Company description (`company.description`) — `result.description` or null. |
| `GET` | `/v1/runs/{id}` | Bearer | Replay a recorded run. |
| `GET` | `/v1/capabilities` | Bearer | Catalog + default routing (auth check). |

## Request

`CompanyDescriptionInput` keys are always present on the echo (`name`, `domain`, `website`, `email`, `max_chars`) and may be null.

| Field | Required | Notes |
| --- | --- | --- |
| `domain` | subject required | Or `website` / `email` → same registrable domain after hygiene |
| `name` | no | Optional hint for composed text; not returned |
| `website` | no | |
| `email` | no | |
| `max_chars` | no | Integer 80–500, default 300. Trims at a sentence boundary |
| `skip_cache` | no | When `true`, skip the 30-day result-cache read and re-run (still writes). Same as `X-Router-Cache: bypass` or `Cache-Control: no-cache` / `no-store`. Non-boolean → `400 invalid_cache` |
| `external_ref` | no | Client correlation key; echoed |
| `path` / `routing.path` | recommended | `speed` \| `balance` \| `accuracy` \| `coverage`. Omit is valid and resolves to `balance`, but its credit cap becomes the capability ceiling instead of the `balance` cap — send `path` explicitly. Nested `routing.path` wins. Legacy `fast` / `value` / `name_only` → `speed`, `auto` → `balance` |
| `routing.preset` | no | Back-compat; nested `routing.path` wins when both are sent |
| `routing.only` | no | e.g. `["zoominfo"]` with a stored ZoomInfo key |
| `schema_version` | no | Pin `"2"`. Must agree with `X-Router-Schema` / `?schema=` |
| `dry_run` | no | Default false |

Headers: `Authorization: Bearer $KINGMINOS_API_KEY`. Optional `X-Router-Explain: minimal|default|full`, `X-Router-Schema: 2`, `X-Router-Cache: bypass` (only `bypass` is valid — other values → `400 invalid_cache`), `Cache-Control: no-cache` or `no-store` (same bypass effect), `Idempotency-Key` (same-hash replay wins over cache bypass — omit or rotate for a fresh run; a free `no_decision` miss is re-run instead of replayed), `X-Router-Max-Provider-Credits` (used only when the body omits `routing.max_provider_credits`; can raise the path default up to the server ceiling; a non-number is `400 invalid_routing`).

### Cache bypass (`company.description` and `company.domain`)

Skips the result-cache **read** only; the fresh answer is still written. TTL differs by capability: **`company.description`** caches about **30 days**; **`company.domain`** uses a **short TTL (about five minutes max)**. Use any of: `X-Router-Cache: bypass`, `Cache-Control: no-cache` / `no-store`, or body `skip_cache: true`. **`company.resolve` does not honor bypass** — it silently ignores `X-Router-Cache: bypass` and `skip_cache`, so a cached answer may still be returned. The same `Idempotency-Key` and request hash returns the stored response even when bypass headers are set on description/domain calls. A free `no_decision` miss is re-run instead of replayed.

### Example request (`balance`)

```json
{
  "domain": "outboundsync.com",
  "name": "OutboundSync",
  "path": "balance",
  "external_ref": "crm-account-42",
  "schema_version": "2"
}
```

## Control vs explain

| Layer | Fields | Use |
| --- | --- | --- |
| Control | `es_decision`, `answer.outcome`, `answer.confidence`, `result.description` | Branch here |
| Quality | `answer.identity`, `result.flags` | Identity basis and advisory flags |
| Explain | `answer.summary`, `sources` | Humans only |
| Audit | `trace.*` when `explain=full` | Debug |

### Outcomes

| `answer.outcome` | `result.description` | Meaning |
| --- | --- | --- |
| `hit` | English text (≤ `max_chars`) | Decision returned — stamp when non-blank and `answer.confidence` meets path/`min_confidence` + user floor ([guidance](https://api.kingminos.com/v1/recipes/guidance)) |
| `no_decision` | null | Honest abstain — do not invent copy |

### CRM writes

`answer.confidence` is the only write signal. Path floors: `speed`/`coverage` → `low` and up; `balance` → `medium` and up; `accuracy` → `high`. Optional `min_confidence` overrides. Below floor: blank `description`. Candidates hold the withheld text only when that hop was charged, and are empty when the withhold billed 0. On `balance`+, a non-null `answer.identity` (`jev` score ≥ 0.85, `name_domain`, or `own_homepage`) is required for a delivered hit.

### `result.flags` (on a hit; null on a miss)

The API may add new boolean keys over time — ignore unknown flag names.

| Flag | Meaning |
| --- | --- |
| `hype` | Marketing superlatives (judge hype score > 0.7 or leftover superlatives). A flag, not a miss |
| `first_person` | Present on the object. Factual We/Our copy is rewritten to third person; leftover first-person / second-person voice misses the hop. A delivered hit has this **false** |
| `tagline` | Slogan, all-caps headline, blog headline, or article summary. A flag, not a miss |
| `same_as_speed` | Ranked fallback that matches the `speed` winner. A flag, not a miss |
| `truncated` | Stamp trimmed to the last whole word — forces confidence `low` |
| `cta` | Present on the object. Leftover CTA marketing voice misses the hop. A delivered hit has this **false** |
| `grammar` | Informational quality signal only — does **not** change `answer.confidence`; stamp from confidence + user floor, not `grammar` |

Other result fields: `source_kind` (`quoted` \| `composed`), `language_note` (`filtered` \| `translated` \| `interpreted` \| null), `company_domain`, `compose_echo`, `homepage_meta_only`. No `company_name` in the result.

## Routing (live Worker)

| Path | Stack |
| --- | --- |
| `speed` | Homepage meta / og (deterministic gates), then a data-provider description |
| `balance` | Judge-ranked homepage extracts + meta/og + data-provider text; optional rewrite |
| `accuracy` | Neutral third-person compose from homepage evidence + one identity check; falls back to the cheaper hit |
| `coverage` | Accuracy compose + off-homepage evidence + your own ZoomInfo key when stored; falls back to the accuracy winner |

Caps and prices per path: see the `api` skill's pricing reference (`api/references/pricing.md`).

- **ZoomInfo** is **BYOK only** (coverage evidence when a key is stored; `400` `zi_credentials_required` when forced via `routing.only` without one).
- Hard 10 s cap from request start on every path.

## Billing

- **Winner-only:** `usage.credits.spent` is the winning hop only (data-provider text, rewrite, compose, off-homepage evidence, or your own ZoomInfo key on full match); the homepage step is free. Rejected / lost hops and `no_decision` → **0**.
- `usage.credits.cap` is the resolved path budget; `usage.credits.by_provider` breaks down the winner; `usage.hops` lists every attempt.
- Results are cached about 30 days. Bypass: `X-Router-Cache: bypass`, `Cache-Control: no-cache` / `no-store`, or `skip_cache: true` (read skip only; still writes). Idempotency replay is independent of bypass. (`company.domain` uses a shorter cache; same bypass headers apply there.)

### Example response (`hit`, illustrative)

```json
{
  "ok": true,
  "schema_version": "2",
  "run_id": "run_demo901",
  "status": "completed",
  "capability": "company.description",
  "es_decision": "hit",
  "answer": {
    "outcome": "hit",
    "reason_code": "exact_one",
    "es_decision": "hit",
    "confidence": "high",
    "summary": "Site probe search hit via homepage_extract",
    "identity": { "method": "jev", "score": 0.96 }
  },
  "result": {
    "description": "OutboundSync syncs outbound email and sequencer activity into CRMs such as Salesforce and HubSpot.",
    "source_kind": "quoted",
    "language_note": null,
    "company_domain": "outboundsync.com",
    "compose_echo": false,
    "homepage_meta_only": false,
    "flags": {
      "hype": false,
      "first_person": false,
      "tagline": false,
      "same_as_speed": false,
      "truncated": false,
      "cta": false,
      "grammar": false
    }
  },
  "usage": {
    "credits": { "cap": 2, "spent": 0, "by_provider": { "aiark": 0 } },
    "providers_ran": ["aiark"]
  }
}
```

## Errors (run not started)

| Status | `error` | Next |
| --- | --- | --- |
| `400` | `validation_failed` / `domain_website_mismatch` / `invalid_routing` / `invalid_compliance` / `invalid_explain` / `invalid_schema` / `unsupported_schema` / `invalid_cache` / `name_only_unsupported` / `zi_credentials_required` | Fix input or store the ZoomInfo key (`credentials`) |
| `401` | `unauthorized` + `detail` | `auth` |
| `403` | `scope_denied` | Key lacks `company.description` scope |
| `409` | `idempotency_conflict` / `idempotency_in_flight` / `idempotency_spent` / `idempotency_replay_unavailable` | New key on `idempotency_conflict`. Do not retry `idempotency_spent`. `429` / `503` retry the same key. A free `no_decision` miss is re-run, not replayed |
| `429` | rate / tenant / key budget | `Retry-After` |
| `503` | `store_unavailable` | Retryable. UNVERIFIED |

Provider errors **inside** a started run stay HTTP 200 (`es_decision: error` or skip reasons).
