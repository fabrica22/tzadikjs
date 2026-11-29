# tzadik.js Implementation Status

This document maps the current repository to the roadmap. It should be updated whenever a feature lands, is removed, or changes phase.

Status values:

- `done`: usable and covered enough for the current phase.
- `partial`: exists, but is missing important behavior, tests, docs, or integration.
- `planned`: not implemented yet.
- `deferred`: intentionally outside the current phase.

## Current Summary

The repository is aligned with the v0.1 direction but is not feature-complete for a polished v0.1 release. The codebase already has the right package structure and several real runtime/build pieces:

- `@tzadik/core`
- `@tzadik/vite`
- `tzadik` CLI
- `@tzadik/server`
- `@tzadik/dashboard` placeholder
- Vite example app

The main gap is depth: current modules prove the architecture, but the dashboard, route manifest, script attribution, budget model, and docs need to mature before calling the MVP complete.

## Package Status

| Package | Status | Notes |
|---|---|---|
| `@tzadik/core` | partial | Runtime init, metrics, scheduler, scripts, navigation, reporter, and console hints exist. Needs richer attribution, route lifecycle hooks, opt-in modules, and more browser tests. |
| `@tzadik/vite` | partial | Injects runtime, creates a manifest, checks JS/CSS budgets. Needs config-file loading, route manifest, dependency/chunk diagnosis, richer budget report, and dev mode support. |
| `tzadik` CLI | partial | `init`, `analyze`, and `report` exist. `analyze` is guidance only. Needs real analysis orchestration, config validation, JSON output, and dashboard/dev command. |
| `@tzadik/server` | partial | Validates minimal payload shape and stores in memory. Needs stricter schema, adapters, storage backends, and ingestion docs. |
| `@tzadik/dashboard` | planned | Placeholder only. Needs actual manifest/RUM views, route drilldowns, script cost, budget status, and recommendations. |
| Examples | partial | Basic Vite example exists. Needs examples for script governance, prefetching, reporting endpoint, and failing budgets. |

## v0.1 Scope Check

| Roadmap item | Status | Current state | Next work |
|---|---|---|---|
| `@tzadik/core` | partial | Package exists with exported runtime API. | Stabilize public API names, add module-level docs, improve tests. |
| Web Vitals using `web-vitals` | partial | Uses `web-vitals` standard build. | Add attribution build option, route-aware flushing, sampling tests. |
| Long-task observer | partial | Observes `longtask` entries when supported. | Capture attribution array where available, add thresholds and warning rules. |
| Resource observer | partial | Exists but defaults off. | Add resource grouping, script/image/font classification, size thresholds. |
| Scheduler helpers: `yield`, `task`, `chunk`, `idle` | done for MVP | Helpers exist with browser feature detection and fallbacks. | Add docs, examples, and integration with interaction guard. |
| Script loader: `idle`, `interaction`, `consent`, `visible` | partial | Strategies exist and emit load duration metrics. | Add consent API, unload/reset behavior, facade helpers, timeout/error policy, duplicate handling tests. |
| Worker script strategy | deferred | Type accepts worker strategies but falls back to idle. | Integrate Partytown first; custom worker bridge is post-MVP. |
| Basic prefetcher | partial | Hover/touch and visible-link prefetch exist. | Add hit/miss tracking, route reset, better deny rules, connection heuristics. |
| Speculation Rules | planned for v0.2 | Injection helper exists but is not integrated into navigation config. | Connect to navigation layer with capability detection and safety rules. |
| Dev console hints | partial | Console logger emits metrics when enabled. | Add severity, remediation messages, and throttling. |
| Dev overlay | planned for v0.2 | Not implemented. | Build route metrics overlay after dashboard data model stabilizes. |
| Vite plugin MVP | partial | Runtime injection, manifest, and JS/CSS budgets exist. | Load `tzadik.config.ts`, improve report output, add route/chunk metadata. |
| `tzadik.config.ts` | partial | CLI can create config; Vite plugin accepts object config only. | Add config discovery/loading for CLI and Vite. |
| Markdown/HTML report | partial | HTML report exists from manifest. | Add Markdown/JSON report, budget status, recommendations, and source maps where available. |

## v0.2 Scope Check

| Roadmap item | Status | Notes |
|---|---|---|
| Speculation Rules support | partial | Low-level injector exists; product behavior is not wired. |
| Script cost attribution | partial | Load duration metric exists; long-task/resource correlation is missing. |
| Dev overlay UI | planned | No overlay yet. |
| Better route manifest | planned | Current manifest is asset totals only. |
| Budget fail/warn modes | partial | Vite supports warn and fail for JS/CSS only. |
| SvelteKit adapter | planned | No adapters yet. |

## Missing Documentation

The repo now has research, landscape, roadmap, and status docs. Remaining docs needed before v0.1 release:

- API reference for `@tzadik/core`.
- Vite plugin configuration reference.
- CLI reference with examples.
- Script strategy cookbook.
- Reporting endpoint integration guide.
- Browser support and fallback matrix.
- Performance claims policy.
- Contributing guide for new adapters and integrations.

## Release Readiness Criteria

v0.1 should not be tagged until:

- Typecheck and tests pass from a clean install.
- Runtime has tests for config, scheduler, scripts, reporting, and navigation.
- Vite plugin can load `tzadik.config.ts` or has a documented reason not to.
- CLI `init` produces a config that works with the Vite plugin.
- HTML report includes budget status and actionable recommendations.
- README links to roadmap, status, and competitive landscape.
- Public claims match implemented behavior.

## Current Risk Register

| Risk | Severity | Mitigation |
|---|---|---|
| Runtime injection imports `@tzadik/core` directly inside built HTML, which may not work in every deployment shape. | high | Validate with example builds and consider virtual module injection or bundled runtime output. |
| Config naming uses `definetzadikConfig`, which is awkward and likely to become API debt. | medium | Consider adding `defineTzadikConfig` alias before release while keeping old name temporarily. |
| Worker strategies are exposed as types but not truly implemented. | medium | Document fallback behavior clearly or hide worker strategies until Partytown integration exists. |
| Dashboard package can imply more maturity than exists. | medium | Keep README honest and mark dashboard as planned until real views exist. |
| Report payload validation is shallow. | medium | Add schema validation and metric shape checks before documenting production ingestion. |
