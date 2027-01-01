---
name: company-description
description: >-
  Stamp a company description via POST /v1/company/description: domain-required,
  paths speed / balance / accuracy / coverage, result.description with quality
  flags, confidence, identity, and min_confidence floors. Use when the user asks for company.description,
  company_description, Account Description, company blurb, firmographic
  description paragraph, routing.path speed balance accuracy coverage for
  description, or whether description text is safe to write to the CRM.
license: MIT
compatibility: Requires KINGMINOS_API_KEY and HTTPS to api.kingminos.com (REST) or mcp.kingminos.com (hosted MCP, same tool inventory).
metadata:
  author: outboundsync
  version: "1.4.0"
---

# KingMinos company description (`company.description`)

Call **KingMinos by OutboundSync** `POST /v1/company/description` (`company_description`). One decision: a **usable English company description** (`result.description`, `max_chars` 80–500, default 300) for stamping, or null. Engine **`first_acceptable`**, hits-first: quality issues are **flags**, not misses. This is **`company.description`**, not LinkedIn social copy. This is not an SFDC write. Never print, log, or commit `KINGMINOS_API_KEY`.

**Blocked or missing data?** File feedback — MCP submit_feedback or POST /v1/feedback (free, never costs credits). Not a support channel.

**Note:** These instructions reflect KingMinos by OutboundSync best practices shared freely and without warranty of outcomes — see [DISCLAIMER.md](https://github.com/outboundsync/kingminos-skills/blob/main/DISCLAIMER.md).

Render **only** the output shape below — no prose outside it. Contract: [references/endpoints.md](references/endpoints.md). Examples: [references/examples.md](references/examples.md). Integrator walk-through: [kingminos.com/docs/api/company-description/](https://kingminos.com/docs/api/company-description/). Square **`icon_url`** stamps are **`company-icon`** — cross-link only when the user asked for both.

## Workflow

1. Confirm auth (`auth` skill or `GET /v1/capabilities` with `Authorization: Bearer $KINGMINOS_API_KEY`). On `401` / transport failure, render UNVERIFIED and stop.
2. Require **domain** (or `website` / `email` that hygiene-normalize to the same registrable domain). **Name-only without domain/website/email is `400`** — do not call.
3. **Send `path` explicitly** (recommended; or `routing.path`; nested wins). The API accepts an omitted path (it runs `balance`), but its credit cap becomes the capability ceiling instead of the `balance` cap. The four paths are distinct, nested ladders — a more expensive path never misses where a cheaper one hit:

   | Path | Stack |
   | --- | --- |
   | `speed` | Homepage meta / og description (deterministic gates), then a data-provider description |
   | `balance` | Judge-ranked homepage extracts + meta/og + data-provider text; optional neutral rewrite |
   | `accuracy` | Neutral third-person compose from homepage evidence + one identity check; falls back to the cheaper hit |
   | `coverage` | Accuracy compose plus off-homepage evidence, and your own ZoomInfo key when stored; falls back to the accuracy winner |

   Caps and prices per path: see the `api` skill's pricing reference (`api/references/pricing.md`).

4. `POST https://api.kingminos.com/v1/company/description` with JSON. Typical body:

   ```json
   {
     "domain": "example.com",
     "name": "Acme Example",
     "path": "balance",
     "external_ref": "account-demo-1",
     "schema_version": "2"
   }
   ```

   Optional: `website`, `email`, `max_chars` (80–500), `routing.only` (e.g. `["zoominfo"]` with a stored ZoomInfo key), `dry_run`, `compliance`.
   **Cache bypass** on `company.description` (30-day result cache) and `company.domain` (short TTL, about five minutes max; skips read only, still writes): header `X-Router-Cache: bypass` (any other value → `400 invalid_cache`), or `Cache-Control: no-cache` / `no-store`, or body `skip_cache: true`. Reusing the same `Idempotency-Key` with the same request hash still returns the stored response — omit or rotate that header when you need a fresh run despite bypass. A free `no_decision` miss is re-run instead of replayed. **`company.resolve` silently ignores bypass** and may return a cached answer. `X-Router-Max-Provider-Credits` (finite number ≥ 0; empty ignored; anything else `400 invalid_routing`) applies only when the body omits `routing.max_provider_credits` (the body wins). It replaces the tenant / path default (it can raise it) and is clamped to the server ceiling. The effective ceiling is part of the `Idempotency-Key` hash.
5. Prefer `X-Router-Explain: minimal` on CRM callouts. Use `full` only when the user asks for `trace`.
6. Read control fields: `es_decision`, `answer.outcome` (`hit` | `no_decision`), `answer.confidence` (`high` | `medium` | `low` | null), `answer.identity` (`{method: jev | name_domain | own_homepage, score}` or null), `result.description`, and `result.flags` (`hype`, `first_person`, `tagline`, `same_as_speed`, `truncated`, `cta`, `grammar`; ignore unknown keys).
7. **CRM stamp rule:** stamp `result.description` only when it is non-blank and `answer.confidence` meets the path/`min_confidence` floor and the user's once-stated CRM acceptance floor — see [`GET /v1/recipes/guidance`](https://api.kingminos.com/v1/recipes/guidance). On `balance` and above, identity-gated hits need a non-null `answer.identity` (judge score ≥ 0.85, name/domain match, or own homepage). Hard rejects include wrong company (identity < 0.85), junk/PII, empty, and leftover first-person / second-person / CTA marketing voice: factual We/Our copy is rewritten to third person, otherwise the hop misses, so a delivered hit has `first_person` and `cta` false. `truncated` forces confidence `low` (still usable — ask the user once whether `low` is acceptable for their list). `hype` / `tagline` / `same_as_speed` / `grammar` are flags, not misses — `grammar` is informational only and does not change confidence; apply your own CRM style bar on top. Below-floor withholds return blank `description`. Candidates hold the withheld text only when that hop was charged, and are empty when the withhold billed 0. Never invent description text on `no_decision`.
8. HTTP 200 with `no_decision` is a decision, not UNVERIFIED. `400` `zi_credentials_required` → hand off to `credentials` (ZoomInfo forced via `routing.only` without a stored key).
9. Write **SFDC** or **Salesforce**, never **SF**.

### Vendors

Default paths run on house keys. **ZoomInfo runs only with your own key.**

### Billing

**Winner-only:** only the hop that produced the returned text is charged (a data-provider description, the rewrite, the compose step, off-homepage evidence, or your own ZoomInfo key on a full match), clamped to the path cap in the `api` skill's pricing reference (`api/references/pricing.md`). The homepage step is free. Rejected/lost hops and a miss cost **0**. Read **`usage.credits.spent`** and **`usage.credits.by_provider`** on every run — do not infer spend from the path name.

Hosted MCP: `https://mcp.kingminos.com` — same Bearer and `company_description` tool. Prefer REST for scripts.

## Output contract

GitHub-flavored markdown only. Render only this shape. Marks: `✓` pass · `✗` blocker · `·` advisory or `UNVERIFIED — <reason>`.

Gates (3): auth · usable input (domain subject) · HTTP 200 decision envelope.

### Shape

````markdown
## Company description — <hit | no decision | unverified>

```text
Overall   <bar>  <p>/3 · <ready|not ready|unverified>

Auth      <bar>  <✓|✗|·> <ready | 401 <detail> | unverified>
Input     <bar>  <✓|✗|·> <ready | name-only | missing domain>
Decision  <bar>  <✓|✗|·> <ready | <outcome> | unverified>
```

### Answer
`<run_id> · path <speed|balance|accuracy|coverage> · es_decision <hit|miss|ambiguous|error|noop|reject> · confidence <high|medium|low|null>`

- <✓|·|✗> outcome — <hit | no_decision> · <reason_code>
- <✓ description — <excerpt or full per user> | · description — null>
- · flags — hype <b> · first_person <b> · tagline <b> · same_as_speed <b> · truncated <b> · cta <b> · grammar <b>
- · identity — <jev <score> | name_domain | own_homepage | null>
- <✓|·> CRM write — <meets user floor + path/min_confidence | withheld below floor | hold — null identity on balance+>
- · credits spent <n> · providers <list from usage.providers_ran> (winner-only; miss = 0)
- · UNVERIFIED — <status> (only when the POST failed to return a v2 envelope)

### Next
1. <shortest action tied to a ✗, a below-floor withhold, or UNVERIFIED above>
````
