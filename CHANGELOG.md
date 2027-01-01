# Changelog

<!-- release entries -->

## Unreleased

- `api` skill 1.17.0: below-floor withholds that bill 0 no longer return the withheld value in evidence, candidates or cache replays; `company.x_account` does not return the handle anywhere in the body; map notes cover `person.email` `max_wait_ms` / `provider_timeout`, `person.phone` confidence and `line_type_unverified`, and the other withhold-body changes.
- `person-email` skill 1.3.0: optional `max_wait_ms` (5000–30000; path defaults 12 s / 15 s); every vendor timeout is `provider_timeout`, not `not_found` — retry with a larger window.
- `person-phone` skill 1.5.0: a single source is `medium`; `high` needs independent confirmation and a verified line type; NANP `fixed_line_or_mobile` is flagged `line_type_unverified`; a below-floor withhold blanks `best_phone` and `phones[]`.
- `person-name` skill 1.3.0: a below-floor withhold keeps provider and confidence in `result.evidence.candidates` with null names.
- `person-language` skill 1.3.0: a below-floor withhold blanks the headline fields and empties `languages`.
- `person-title` skill 1.3.0: a below-floor withhold blanks the fields, `person`, `company` and `sources`.
- `person-verify-employment` skill 1.3.0: an unbilled answer returns no `email_validation`, `current_company` or matched profile; `person` echoes the request; an unbilled `unknown` labels `soft_miss` as `other`.
- `email-verify` skill 1.2.0: a below-floor withhold omits `verdict` on `result.candidates[]`.
- `company-description` skill 1.4.0: below-floor candidates hold the withheld text only when that hop was charged, and are empty when the withhold billed 0.
- `company-icon` skill 1.4.0: `icon_source_url` is null on an unbilled below-floor withhold.
- `company-hierarchy` skill 1.2.0: `no_hierarchy_data` bills 0 and returns no name or identifiers.

## [2026.11.19.1] - 2026-11-19

- CHANGELOG history no longer names vendors in lists or states a path's vendor lookup order; `no-vendor-lists` now scans CHANGELOG.md too. The rule's tests use made-up vendor names.

## [2026.11.19.0] - 2026-11-19

- Claude Code plugin: `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json` make this repo a one-plugin marketplace (`/plugin marketplace add outboundsync/kingminos-skills`, then `/plugin install kingminos@kingminos`). The plugin ships every skill plus `.mcp.json`, which points at the hosted MCP server `https://mcp.kingminos.com/mcp` with no headers: Claude Code signs in through the browser. Each release now sets the plugin `version` to the new CalVer tag along with the CHANGELOG promotion.
- README: new "Install in Claude Code" section; the hosted MCP URL is `https://mcp.kingminos.com/mcp`; API keys still work for scripts and Salesforce. `npx skills add` instructions are unchanged.
- `credentials` skill 1.5.0: house-key vs BYOK comes from the live `GET /v1/credentials` catalog (`house_managed`, `status`, `kind`) instead of a vendor list. The House gate passes when every `house_managed: true` item is `managed` or `set`; the House card no longer names a vendor.
- `company-resolve` skill 1.6.2 and `company-b2b-social` skill 1.3.2: routing notes describe paths without naming vendors or their lookup order. Contract ids (`routing.only` values, `*_credentials_required` codes, `zoominfo_company_id`) are unchanged.
- Public text no longer lists house-key or BYOK vendors (README, CONVENTIONS, SECURITY, skills). New `no-vendor-lists` validate rule fails a paragraph that names three or more vendors outside inline code. `provider-enum` now requires only the API contract lists (path `provider` enum, API-key ids, `*_credentials_required` codes), and the API sync agent no longer adds vendor names to prose.

## [2026.11.18.0] - 2026-11-18

- `api` skill 1.15.0: `Idempotency-Key` on every capability POST (conflict, in-flight, spent, replay-unavailable; a free `no_decision` miss is re-run); `X-Router-Max-Provider-Credits`; public `GET /v1/pricing` is the price table and is not a Bearer tool. `company.b2b_social` `hint` turns name→domain on for `speed` / `balance`; the opt-in house Wiza hop bills its own price when it decides. `company.description` leftover first-person / CTA voice misses or is rewritten. `person.phone` `accuracy` withholds a `conflicting_numbers` hit under the default high floor.
- `company-b2b-social` skill 1.3.0: `hint` / name→domain on `speed` and `balance`, and the opt-in house Wiza hop (off every default path; bills its own price instead of the path price when it decides).
- `company-description` skill 1.3.0: leftover first-person / second-person / CTA voice is rewritten or misses; a delivered hit has `first_person` and `cta` false; `truncated` still forces `low`.
- `company-domain` skill 1.3.0: `X-Router-Max-Provider-Credits` can raise the path default up to the server ceiling when the body omits it; idempotency replay exceptions.
- `company-hierarchy` skill 1.1.0: `min_confidence` is no longer a request field (a valid value is ignored; an invalid one is still `400`); credit-ceiling header; idempotency codes.
- `company-icon` skill 1.3.0: idempotency codes; `X-Router-Max-Provider-Credits` is ignored unless malformed.
- `company-resolve` skill 1.6.0: credit-ceiling header (body wins; can raise the path default) and idempotency codes.
- `credentials` skill 1.4.0: `favicon` is house-only, rejected with `400 validation_failed` / `byok_not_supported`, same as `websearch`. Not a path-enum id.
- `email-verify` skill 1.1.0: credit-ceiling header can only lower the cap; idempotency codes.
- `person-b2b-social` skill 1.2.0: `coverage` is a path (highest fill, floor `low`), not `400`; `balance` always runs both sources; credit-ceiling header can only lower the cap; idempotency codes.
- `person-email` skill 1.2.0: credit-ceiling header can only lower the cap; idempotency codes.
- `person-language` skill 1.2.0: profile lookups are capped per path; idempotency codes. The credit-ceiling header is ignored unless malformed.
- `person-name` skill 1.2.0: credit-ceiling header can only lower the cap; idempotency codes.
- `person-phone` skill 1.4.0: on `accuracy`, `conflicting_numbers` caps confidence at low so the default high floor withholds the number and bills 0; a BYOK vendor behind a delivered number bills the flat BYOK fee instead of its price.
- `person-title` skill 1.2.0: credit-ceiling header can only lower the cap; idempotency codes.
- `person-verify-employment` skill 1.2.0: `min_confidence` is no longer a request field (a valid value is ignored; an invalid one is still `400`); credit-ceiling header can raise the path default up to the server ceiling; idempotency codes.
- `api` skill 1.16.0: new generated `references/pricing.md` — cap, delivered (one price or min–max), BYOK and miss for every capability path, plus ceilings, opt-in hops and notes, rendered by `scripts/sync-pricing.mjs` (`npm run sync:pricing`) from the `x-kingminos-pricing` blocks in the API spec. It is the only place the pack states a credit price; plans stay in `GET /v1/pricing`. The API map rows now point there instead of typing prices.
- Hand-typed credit prices removed in favour of a pointer to the `api` skill's pricing reference; billing rules (miss bills 0, winner-only, outcome- vs hop-priced, BYOK flat fee) are unchanged: `company-b2b-social` 1.3.1, `company-description` 1.3.1, `company-domain` 1.3.1, `company-hierarchy` 1.1.1, `company-icon` 1.3.1, `company-resolve` 1.6.1, `email-verify` 1.1.1, `person-b2b-social` 1.2.1, `person-email` 1.2.1, `person-name` 1.2.1, `person-phone` 1.4.1, `person-title` 1.2.1. Output shapes show `usage.credits.spent` instead of a list of prices.
- New validate rules: `no-hand-typed-prices` (same heuristic as kingminos.com's `check:pricing`) fails when a skill file or the README types a non-zero credit price, and `pricing-reference-generated` fails when `skills/api/references/pricing.md` is not exactly what the generator renders from `api-sync/openapi.snapshot.json`. The API sync workflow regenerates the reference after writing the snapshot, and its agent never writes prices.

## [2026.11.17.1] - 2026-11-17

- API sync: a 6-hourly `API sync` workflow compares the live KingMinos OpenAPI spec to `api-sync/openapi.snapshot.json`, regenerates the OpenAPI inventory fixture, has a Cursor CLI agent update the API map and affected skills, and opens a PR for a human to merge. It replaces the daily "Live OpenAPI surfaces" drift issue. New `api-sync-snapshot` validate rule keeps the fixture equal to the snapshot.

## [2026.11.17.0] - 2026-11-17

- CONTRIBUTING's "After merging" now describes the automatic kingminos.com sync. The site copies the pack to `/.well-known/skills/` and updates `/docs/skills/` through a sync PR.

## [2026.11.16.3] - 2026-11-16

### Removed

- The unpublished `kingminos-skills` npm package (`npm/`) and its `publish-npm` release job. It never shipped. `npx skills add outboundsync/kingminos-skills` is the only install path, and README now documents `npx skills update` for refreshing installed skills.

## [2026.11.16.2] - 2026-11-16

- `company-domain` skill 1.2.0: `POST /v1/company/domain` cross-domain HTTP redirects — when the input redirects to a different registrable domain and identity passes, the live target is included in `additional_domains` / `additional_domains_csv` with `additional_domain_proofs` proof `redirect` (input host never listed); CRM guidance to keep the entered primary and store redirect targets in secondary aliases (`Secondary_Domains__c` / `hs_additional_domains`).
- `api` skill 1.14.0: API map row for `company_domain` documents redirect aliases and CRM primary/secondary mapping.

## [2026.11.16.0] - 2026-11-16

### Changed

- `person-name` skill 1.1.0: `POST /v1/person/name` agent surfaces — `next_steps[]` (endpoint, inputs, `est_credits`) on misses, below-floor, `parsed_only`, and quality-flagged names; `options[]` on every response (path prices plus related endpoints such as `/v1/person/b2b-social` when email and no LinkedIn); `agent_guidance` (present choices and wait; never pick a cheaper default); `result.quality_flags` (`surname_initial_only`, `surname_truncated`, `surname_repeats_first`, `credential_suffix`) with a no-write rule; `crm_contact_name_cleanup` recipe via `GET /v1/recipes`.
- `person-b2b-social` skill 1.1.0: chaining from `person.name` `next_steps` / `options` and step 2 of `crm_contact_name_cleanup`.
- `api` skill 1.13.0: API map and agent-enrichment notes for person.name fields and `crm_contact_name_cleanup`.

## [2026.10.29.0] - 2026-10-29

- `person-email` skill 1.1.0: `speed` is 2 credits on a delivered email (was 1.5), so `person.email` is outcome-priced 2–5. On `coverage`, two different addresses are each checked independently; when exactly one passes and the other fails it is delivered at `low` with the new flag `conflict_settled_by_check`. `api` skill 1.12.1: the API map row carries the same price and flag.

## [2026.10.28.1] - 2026-10-28

### Added

- `person-email` skill (1.0.0) and `POST /v1/person/email` (`person_email`, scope `person.email`) in the API map: `first_name` + `last_name` + `company_domain` and/or `linkedin_url` in, one verified work `result.email` out (no guessed patterns); `answer.outcome` `found` | `not_found` | `conflict` | `catch_all`; a wrong person, another domain or a personal mailbox is dropped; four paths outcome-priced 1.5–5 credits on a delivered email, 0 otherwise; confidence is the only write signal (two independent sources `high`, one `medium`); `451 subject_suppressed`.
- `email-verify` skill (1.0.0) and `POST /v1/email/verify` (`email_verify`, scope `email.verify`) in the API map: one `email` in, `result.status` `valid` | `invalid` | `catch_all` | `unknown` plus mailbox flags out; free local checks first; four paths outcome-priced 0.5–1.5 credits on a delivered vendor `valid` / `invalid`, 0 on `catch_all`, `unknown`, a local `invalid` or a withhold; not cached; `451 subject_suppressed`. Both skills teach the find-then-verify chain.
- `api` 1.12.0, `auth` 1.1.13 (40 resource operations).

## [2026.10.25.0] - 2026-10-25

### Added

- `api` 1.11.0: Bearer billing reads from kingminos-application#355 — `GET /v1/balance` (`get_balance`), `/v1/balance/ledger` (`get_balance_ledger`), `/v1/balance/history` (`get_balance_history`), `/v1/balance/forecast` (`get_balance_forecast`), `/v1/balance/health` (`get_balance_health`), and `GET /v1/usage` (`get_usage`); `billing:read`; 38 resource operations.

## [2026.10.23.2] - 2026-10-23

### Added

- `person-b2b-social` skill (1.0.0) and `POST /v1/person/b2b-social` (`person_b2b_social`, scope `person.b2b_social`) in the API map: `email` in (`linkedin_url` / `first_name` / `last_name` are match-only → `person_mismatch`), canonical `result.linkedin_url` out; `answer.outcome` `found` | `not_found`; three paths outcome-priced 2 / 3 / 5 credits on a hit (speed / balance / accuracy; no coverage tier), 0 on a miss, mismatch or below-floor withhold; confidence is the only write signal (two agreeing sources `high`, one `medium`, a disagreement `low` + `conflicting_profiles`; default floors speed `low`, balance `medium`, accuracy `high`; `min_confidence` overrides). `api` 1.10.0, `auth` 1.1.12 (32 resource operations).

## [2026.10.23.1] - 2026-10-23

### Added

- `person-name` skill (1.0.0) and `POST /v1/person/name` (`person_name`, scope `person.name`) in the API map: `email` or `linkedin_url` in, cleaned proper-cased `result.first_name` / `last_name` / `full_name` out; `answer.outcome` `resolved` | `parsed_only` | `role_address` | `conflict` | `not_found` | `unsupported_input`; four paths outcome-priced 1 / 2 / 3 / 5 credits on a hit, 0 on a miss, conflict or below-floor withhold; confidence is the only write signal (default floors speed / coverage `low`, balance `medium`, accuracy `high`; `min_confidence` overrides). `api` 1.9.0, `auth` 1.1.11 (31 resource operations).

## [2026.10.23.0] - 2026-10-23

### Changed

- Skills pack: removed `safe_to_write` teaching across skills and README; CRM writes use `answer.confidence`, path/`min_confidence` floors, and [`GET /v1/recipes/guidance`](https://api.kingminos.com/v1/recipes/guidance). `api` 1.8.0 lists `POST /v1/company/x-account` (`company_x_account`, `company.x_account`, `result.x_url` / `x_handle`) — 30 Bearer resource operations.

## [2026.10.16.0] - 2026-10-16

### Added

- `person-title` skill (1.0.0) and `POST /v1/person/title` (`person_title`, scope `person.title`) in the API map: `email` or `linkedin_url` in (name and `company_domain` are match-only → `person_mismatch` / `employer_mismatch`), cleaned `result.title` plus derived `seniority` / `function` out; `fields` picks which answers you want and drives the ladder; four paths outcome-priced 1 / 2 / 3 / 5 credits on a hit, 0 on a miss or a partial (`fields_incomplete`); `safe_to_write.title` / `seniority` / `function`. `api` 1.7.0, `auth` 1.1.10 (28 resource operations).

## [2026.10.14.2] - 2026-10-14

### Changed

- `person-phone` (1.2.1) and `api` (1.6.3): speed gives its first source a short head start before cheaper fallbacks race it; accuracy returns exactly one number.

## [2026.10.14.1] - 2026-10-14

### Changed

- `person-phone` (1.2.0) and `api` (1.6.2): person.phone answers in < 10 s; four modes (speed / balance / accuracy / coverage) are the product — consensus gates safety only in accuracy; coverage returns up to 5 numbers; QuickEnrich and Blitz join as BYOK phone vendors.

## [2026.10.14.0] - 2026-10-14

### Changed

- `person-phone` (1.1.0) and `api` (1.6.1): person.phone is now an agent-managed multi-vendor router (house-key and BYOK sources) with `consensus` / `do_not_call` per phone, `routing.path` modes (speed / balance / accuracy / coverage) and optional `domain`; only vendors behind `best_phone` bill (cap 38, miss 0).

## [2026.10.13.0] - 2026-10-13

### Added

- `person-phone` skill (1.0.0) and `POST /v1/person/phone` (`person_phone`, scope `person.phone`) in the API map: `email` or `linkedin_url` in (name is match-only → `person_mismatch`), `result.best_phone` (E.164, `type`, `source`) plus ranked mobile-first `phones[]` out; `phone_types` (`mobile` | `landline` | `other` | `unknown`) and `max_results` (1–10, default 3); single-source ladder — 38 credits on a hit, 0 on a miss, 30-day cache replays at 0; write only when `answer.safe_to_write.best_phone`. API tenants only (not in `openapi.es.yaml`). `api` 1.6.0 and `auth` 1.1.9 list the new tool (27 resource operations).
- `person-phone`: output `format` (`e164` default | `international` | `national` | `digits` | `digits_national`) and per-phone `formats`, `country_code`, `calling_code`, `line_type`, `sources`, `confidence`, `flags`, `safe_to_write` — the free verification layer (libphonenumber validity, junk / not-direct-dial / switchboard drop, country consistency, cross-source agreement).

### Fixed

- `auth` trimmed map: `company_domain`, `company_hierarchy`, `person_verify_employment`, `person_language`, `person_phone` were listed as "Live, no dedicated skill" though each has one; now each routes to its skill.
- `person-phone`: dropped the never-emitted `unconfirmed_identity` flag; LinkedIn recall wording matches the API (runs only when the email hop matched no accepted profile).

## [2026.10.12.0] - 2026-10-12

### Added

- Credential-only BYOK vendors: `quickenrich`, `getleads`, `blitzapi` join `cognism`, `lusha`, `starbridge`, `clay`, `databar` as storable **API-key** Your Keys vendors (`PUT /v1/credentials/{provider}`, body `{ "apiKey": "…" }`) — **credential vendor only, no routing hop yet**. All three: `supply: byok`, `api_key: true`, `credentials_required: null`, `path_enum: true`, `company_resolve_surface: false`. Store/rotate at `https://app.kingminos.com`; `credentials` covers list/revoke. Not cleared for house-key resale. `company-description` (1.1.2) names all three in its not-a-description-vendor list.

## [2026.10.11.3] - 2026-10-11

### Added

- `company-resolve`: read the additive `answer.operator` / `result.operator` block (0 credits; `operator_name`, `operator_domain`, `operator_source`, `operator_confidence`, `operator_zoominfo_company_id`). Product brands report their operator (fizzy.do → 37signals / 37signals.com) without changing `company_name`; null when the operator is the brand.

## [2026.10.10.1] - 2026-10-10

### Added

- Credential-only BYOK vendors: `cognism`, `lusha`, `starbridge`, `clay`, `databar` are storable **API-key** Your Keys vendors (`PUT /v1/credentials/{provider}`, body `{ "apiKey": "…" }`) — **credential vendor only, no routing hop yet**. All five: `supply: byok`, `api_key: true`, `credentials_required: null`, `path_enum: true`, `company_resolve_surface: false`. Store/rotate at `https://app.kingminos.com`; `credentials` covers list/revoke. Not cleared for house-key resale.

## [2026.10.08.8] - 2026-10-08

### Changed

- `company.icon` (`company-icon`, `api`, `credentials`): resolve site manifest icons, apple-touch-icon, and favicon (best first), then vendor brand logos; validate, store, and re-host the best as `https://logos.kingminos.com/i/{sha256}.png` (**256x256 PNG**) in `result.icon_url`, with optional `result.icon_source_url`; under-64px sources still hit with `confidence` low and `flags.low_res` true while `safe_to_write.icon_url` stays true; wrong-company/junk/empty reject or fetch/store failure is `no_decision` with `icon_url` null; client request is domain plus optional `name` (routing/path/preset ignored); BYOK still applies on the ladder; CRM tip to allowlist `logos.kingminos.com` once.

## [2026.10.08.7] - 2026-10-08

### Changed

- CONTRIBUTING: say which token `RELEASE_PR_TOKEN` must be (long-lived and limited to this repo; a GitHub App installation token expires too soon to store as this secret) and that the bot merges the CHANGELOG PR with `GITHUB_TOKEN` once its own `validate` run passes.

## [2026.10.08.6] - 2026-10-08

### Removed

- Maintainer-only BYOK rollout playbook and Cursor maintainer skill; the rollout checklist now lives with the KingMinos service code. README, CONTRIBUTING, and CONVENTIONS point to the in-repo `providers.yaml` checklist instead.

## [2026.10.08.5] - 2026-10-08

### Fixed

- Release CHANGELOG PR: Validate checks started by `workflow_dispatch` do not count toward required checks, so the bot PR now runs CI through an optional `RELEASE_PR_TOKEN` secret, or waits for a maintainer to reopen and merge it. Dropped the dispatch-and-poll step.

## [2026.10.08.4] - 2026-10-08

### Changed

- Release workflow now promotes `## Unreleased` into the new `## [tag] - date` section on every release and lands it on `main` through a self-merging PR (`main` stays protected). An empty Unreleased is a no-op, and the promotion commit never triggers another release.

## [2026.10.08.2] - 2026-10-08

### Changed

- Public copy scrub: remove internal repository, PR, agent, and production Worker names from skills, CONTRIBUTING, README, and BYOK playbook; link integrators to [kingminos.com/docs](https://kingminos.com/docs/) instead.
- Cache bypass docs: `company.description` uses a 30-day result cache; `company.domain` uses a short TTL (about five minutes max); `company.resolve` silently ignores bypass headers.
- Backfill release sections for 2026.10.05.0–2026.10.08.1.

## [2026.10.08.1] - 2026-10-08

### Changed

- `company-description` skill: `result.flags` adds `grammar` (informational — does not affect confidence or `safe_to_write`); cache bypass on `company.description` (30-day cache) and `company.domain` (short TTL) via `X-Router-Cache: bypass`, `Cache-Control: no-cache|no-store`, or `skip_cache: true`; idempotency replay unchanged; `company.resolve` silently ignores bypass and may return a cached answer; recommend sending `path` explicitly (omit still runs `balance` but raises credit cap from 2 to 6).

## [2026.10.08.0] - 2026-10-07

### Added

- `company-description` skill: `POST /v1/company/description` / MCP `company_description` (`company.description`) — paths `speed` / `balance` / `accuracy` / `coverage`, `result.flags` (`hype`, `first_person`, `tagline`, `same_as_speed`), `answer.confidence` + `safe_to_write.description` CRM guidance, winner-only billing, house site fetch first, then a firmographic compose; BYOK firmographics via `routing.only` only (aligned with [company.description API docs](https://kingminos.com/docs/api/company-description/)).

## [2026.10.07.7] - 2026-10-07

### Added

- Lemlist BYOK support: `lemlist` is a storable API-key vendor and an off-path `company.resolve` hop (`POST /api/database/companies`, website/domain database filter -> company, HTTP Basic auth; filter id unverified until live-key validation) forceable via `routing.only: ["lemlist"]`. Adds `lemlist_credentials_required`.

## [2026.10.07.6] - 2026-10-07

### Added

- Snov.io BYOK credential vendor: `snovio` is a storable **OAuth** Your Keys vendor (`PUT /v1/credentials/snovio`, `{ "clientId", "clientSecret" }`) — **credential vendor only, no routing hop yet** (the `company.resolve` `domain-search` hop lands once a live key proves the flow). `supply: byok`, `api_key: false`, `credentials_required: null`, `path_enum: true`, `company_resolve_surface: false`. Not cleared for house-key resale.

## [2026.10.07.3] - 2026-10-07

### Added

- `company-icon` skill: `POST /v1/company/icon` / MCP `company_icon` (`company.icon`) — live HTTPS `icon_url`, default ladder starts with the house favicon fetch (0 credits) before paid logo sources; no R2/D1 cache URLs. A logo-vendor BYOK entry in `providers.yaml`.

## [2026.10.07.2] - 2026-10-07

### Added

- Enrich-CRM BYOK support: `enrichcrm` is a storable API-key vendor and an off-path `company.resolve` hop (`GET /api/ingress/v4/firmographic`, domain -> firmographics, auth via the `apiId` QUERY PARAM only) forceable via `routing.only: ["enrichcrm"]`. Adds `enrichcrm_credentials_required`.

## [2026.10.07.1] - 2026-10-07

### Added

- `company-b2b-social` skill: `POST /v1/company/b2b-social` / MCP `company_b2b_social` — paths, web-verified `result.linkedin_url` (aligned with live OpenAPI).
- Document hosted MCP at `https://mcp.kingminos.com` (same Bearer tool inventory as REST); remove stale “MCP not shipped” / “do not invent mcp.kingminos.com” copy.
- Lychee: [`.lychee.toml`](.lychee.toml) excludes template LinkedIn company URLs; `placeholder-linkedin-links` validate rule; CONTRIBUTING guidance on backticks vs Markdown links.

## [2026.10.07.0] - 2026-10-06

### Added

- A house-key vendor moved from BYOK to `supply: house_key` in the hermetic provider inventory (resale cleared); tenant Your Keys remain optional. Policy copy notes `company.b2b_social` may use it via `routing.only: ["aiark"]`.

## [2026.10.06.3] - 2026-10-06

### Added

- HG Insights BYOK support: `hginsights` is a storable API-key vendor and an off-path `company.resolve` hop (`POST /companies/enrich`, domain -> firmographics, Bearer) forceable via `routing.only: ["hginsights"]`. Adds `hginsights_credentials_required`.

## [2026.10.06.2] - 2026-10-06

### Added

- People Data Labs BYOK support: `peopledatalabs` is a storable API-key vendor and an off-path `company.resolve` hop (`GET /company/enrich`, website -> company, `min_likelihood` 6) forceable via `routing.only: ["peopledatalabs"]`. Adds `peopledatalabs_credentials_required`.

## [2026.10.06.1] - 2026-10-06

### Added

- Company URL Finder BYOK support: `companyurlfinder` is a storable API-key vendor and an off-path `company.domain` name-to-domain hop (`POST /v2/services/name_to_domain`) forceable via `routing.only: ["companyurlfinder"]`. Adds `companyurlfinder_credentials_required`.

### Fixed

- `company-resolve` no longer lists `companyurlfinder_credentials_required` as a normal resolve `400`; Company URL Finder stays BYOK on `company.domain` / name→domain (`credentials` skill unchanged).

## [2026.10.06.0] - 2026-10-06

### Added

- Maintainer docs: BYOK provider rollout playbook and Cursor maintainer skill (since moved out of this repo).

## [2026.10.05.2] - 2026-10-05

### Added

- A new BYOK API-key vendor: an off-path `company.resolve` firmographic hop forceable via `routing.only: ["apollo"]`, with `apollo_credentials_required`. Also corrects the house-key policy copy; the live split comes from `GET /v1/credentials` (`house_managed`).

## [2026.10.05.1] - 2026-10-05

### Added

- Prospeo BYOK support: `prospeo` is a storable API-key vendor (`PUT /v1/credentials/prospeo`) and an off-path `company.resolve` provider forceable via `routing.only: ["prospeo"]`. Adds `prospeo_credentials_required`.
- `provider-enum` validator: CI fails when skills BYOK lists, path-`provider` enums, or `*_credentials_required` lists omit a provider from the checked-in KingMinos inventory (`scripts/validate/fixtures/providers.yaml`). Endpoint-map rules stay route-only; this check is what makes a new vendor visible.

### Fixed

- credentials API-key vendor list includes `prospeo` (missed when Prospeo BYOK support landed).

## [2026.10.05.0] - 2026-10-04

### Changed

- Bearer-only OpenAPI inventory: added `GET /v1/credentials` → `list_credentials`. Session/product-app `/v1/auth/*` and `/v1/account/*` ops are out of scope. `npm run check:surfaces` uses the same Bearer-only rule.
- PR/push Validate is hermetic (fixture only). Live OpenAPI comparison is a scheduled + `workflow_dispatch` job that fails visibly and can open an issue — it never blocks CalVer release.
- `credentials` lists Your Keys via `GET /v1/credentials` and sends store/rotate to https://app.kingminos.com. The skill stays read-only plus revoke. Never paste a vendor secret into chat.
- Auth docs say where to mint a `km_` key (app.kingminos.com, shown once, scoped, daily cap) and map `403` `scope_denied` / `429` `key_budget_exhausted`.
- Company resolve honors `answer.safe_to_write` instead of restating the Account Name fill rule.

### Fixed

- Secrets rule detects `km_` tokens, scans all tracked text, and treats `\$\{` as a placeholder.
- Hard-coded API inventory counts and lists are checked against the canonical map.

## [2026.10.03.0] - 2026-10-03

### Added

- Initial KingMinos Agent Skills pack: `auth`, `company-resolve`, and `credentials`.
- Packaging, validator, and CalVer release tooling modeled on the public OutboundSync skills repo — KingMinos enrichment content only.
- `api` skill with the canonical REST ↔ tool map (`skills/api/references/endpoints.md`) — one row per KingMinos OpenAPI Bearer resource operation.
- `endpoint-map-consistent` and `endpoint-map-openapi` validators so CI fails when skill copies or the OpenAPI inventory drift.
