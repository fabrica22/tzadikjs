# tzadik.js Roadmap

This roadmap is the execution companion to the research plan. The research plan explains the market and architecture; this file decides what to build, in what order, and what must be true before each release.

## North Star

`tzadik.js` is a framework-agnostic performance governance layer for web apps.

It should help teams:

- Measure real user performance.
- Protect the main thread.
- Govern third-party scripts.
- Accelerate likely navigations safely.
- Enforce build and runtime budgets.
- Understand problems through a local dashboard and reports.

The library must stay honest: it can reveal, govern, defer, schedule, and guide. It cannot magically remove bad architecture, shrink already-shipped bundles, fix slow servers, or make every third-party script worker-safe.

## Product Pillars

### 1. Field Measurement

Collect real-user data with low overhead:

- Core Web Vitals: LCP, CLS, INP.
- Supporting metrics: FCP, TTFB, long tasks, resources, navigation events, script load/cost.
- Device and connection context.
- Route context.
- Sampling and batching.
- Attribution where the browser and `web-vitals` support it.

### 2. Runtime Control

Provide safe controls that work in any app:

- `yieldToMain`, `task`, `chunk`, and `idle`.
- Script strategies: critical, after-interactive, idle, interaction, visible, consent.
- Navigation prefetch and prerender with conservative defaults.
- Dev console hints and overlay warnings.
- Opt-in automation only after measurement proves the change is safe.

### 3. Build-Time Governance

Make shipped cost visible before production:

- Vite-first plugin.
- Bundle and route manifest.
- JS/CSS/asset budgets.
- Chunk and dependency warnings.
- Optional lab report imports from Lighthouse CI or Unlighthouse.
- CI-friendly JSON and Markdown output.

### 4. Diagnostics And Dashboard

Turn metrics into decisions:

- Route overview.
- Worst Web Vitals by route.
- Long tasks and interaction bottlenecks.
- Third-party script cost.
- Bundle budget status.
- Prefetch hit/miss rate.
- Recommendations with direct config/code examples.

### 5. Framework Adapters

Keep the core framework-agnostic. Add adapters only when they reduce friction:

- Vite first.
- SvelteKit after the core runtime and Vite plugin stabilize.
- Next, Nuxt, Astro, React Router, Vue Router after adapter contracts are clear.

## Capability Matrix

| Capability | v0.1 | v0.2 | v0.3 | v1.0 |
|---|---:|---:|---:|---:|
| Core Web Vitals RUM | yes | stronger attribution | route baselines | stable |
| Long-task and resource observation | yes | richer attribution | interaction correlation | stable |
| Scheduler helpers | yes | interaction guard | framework recipes | stable |
| Script loading strategies | yes | cost attribution | consent integrations | stable |
| Worker offload | no | Partytown integration spike | experimental mode | documented compatibility |
| Navigation prefetch | yes | Speculation Rules | hit-rate learning | stable policy engine |
| Vite plugin | yes | route manifest | dependency diagnosis | stable |
| CLI init/report | yes | analyze/dev | CI workflows | stable |
| Server helpers | minimal | schema/adapters | SQLite | production-ready self-host |
| Dashboard | placeholder | local dashboard MVP | RUM + lab correlation | production-ready local mode |
| Framework adapters | no | SvelteKit spike | Next/Nuxt/Astro | compatibility matrix |

## Phase 0: Foundation Cleanup

Purpose: make the current MVP skeleton coherent and releasable.

Deliverables:

- Add roadmap, landscape, and implementation-status docs.
- Keep README claims aligned with implemented behavior.
- Confirm typecheck and tests pass.
- Decide public API names before release.
- Add config loading strategy for CLI and Vite.
- Add missing tests for reporting and navigation.

Exit criteria:

- Docs clearly say what exists and what is planned.
- No public API exposes unimplemented behavior without documented fallback.
- `pnpm typecheck` and `pnpm test` pass.

## v0.1: Usable MVP

Purpose: deliver the smallest honest library that measures, governs, and reports.

Runtime:

- `tzadik.init()` with normalized config.
- Web Vitals collection through `web-vitals`.
- Long-task observer.
- Optional resource observer.
- Reporting queue with batching and `sendBeacon`/`fetch` fallback.
- Scheduler helpers: `yieldToMain`, `task`, `chunk`, `idle`.
- Script registry with critical, after-interactive, idle, interaction, visible, and consent strategies.
- Basic navigation prefetch with hover/touch, visible links, concurrency, Save-Data respect, and ignore rules.
- Dev console hints.

Build and CLI:

- Vite plugin runtime injection.
- `tzadik.config.ts` discovery/loading.
- Manifest with JS/CSS/asset totals.
- Budget warn/fail for JS and CSS.
- CLI `init`, `analyze`, and `report`.
- HTML and JSON report from manifest.

Docs and examples:

- Runtime quickstart.
- Vite quickstart.
- Script strategy cookbook.
- Reporting endpoint guide.
- Vite example that exercises runtime, scripts, prefetching, and reports.

Exit criteria:

- A Vite app can install, configure, build, generate a manifest, generate a report, and collect RUM.
- Report includes budget status and at least basic recommendations.
- Public docs avoid claims about worker offload, dashboard, adapters, or automatic optimization beyond what works.

## v0.2: Diagnosis MVP

Purpose: move from raw metrics to actionable diagnosis.

Runtime:

- Use `web-vitals/attribution` when configured.
- Better long-task attribution and thresholds.
- Script cost attribution by correlating script resources, load timing, and long tasks.
- Navigation hit/miss events.
- Speculation Rules integration with safe capability detection.
- Dev overlay MVP.

Build and CLI:

- Route manifest.
- Chunk/import graph summary.
- Budget categories for route JS, total JS, CSS, assets, and warning thresholds.
- CLI `analyze` produces real output.
- Markdown report for PR comments.

Dashboard:

- Local dashboard reads manifest and sample RUM payloads.
- Route list with budget status.
- Web Vitals summary.
- Script cost table.
- Recommendations panel.

Adapters:

- SvelteKit adapter spike.

Exit criteria:

- A developer can answer: "Which route is slow, why, and what should I change first?"
- Dashboard and report use the same underlying data model.
- Speculation Rules never run without denylist, same-origin, and network safety checks.

## v0.3: Integrations And Learning

Purpose: connect `tzadik.js` to real app stacks and make recommendations smarter.

Runtime:

- Partytown integration for worker strategy.
- Consent-provider integrations.
- Prefetch hit-rate learning.
- Interaction guard that pauses background tasks near input.
- Facade helpers for heavy embeds such as maps and videos.

Build and CLI:

- Lighthouse CI/Unlighthouse import.
- Source-map-powered dependency diagnosis where enabled.
- Config validation with clear errors.
- CI JSON output and exit codes.

Dashboard:

- SQLite local storage.
- Historical runs.
- RUM/lab comparison.
- Budget trend charts.

Adapters:

- Next, Nuxt, Astro, React Router, and Vue Router adapters.

Exit criteria:

- Integrations are optional and do not bloat the core runtime.
- Worker mode has a documented compatibility matrix and safe fallback.
- Dashboard can compare before/after performance runs.

## v1.0: Stable Governance Layer

Purpose: ship stable APIs and production-ready self-hosted workflows.

Runtime:

- Stable core API.
- Stable event schema.
- Stable config schema.
- Browser support matrix.
- Compatibility table for script strategies and adapters.

Build and CI:

- Stable Vite plugin.
- Rollup/Webpack/esbuild feasibility either implemented or explicitly deferred.
- CI gates documented for common providers.
- Plugin extension points.

Dashboard and server:

- Production-ready self-hosted dashboard mode.
- Storage adapters.
- Import/export of reports.
- Privacy controls and retention policy.

Docs:

- Full API reference.
- Architecture guide.
- Adapter authoring guide.
- Migration guide from v0.x.
- Performance claims policy.

Exit criteria:

- Public APIs are documented and versioned.
- Breaking changes require a migration note.
- The project has enough tests and examples to support external contributors.

## Backlog By Domain

### Runtime Metrics

- Add `web-vitals/attribution` option.
- Add route-change API for SPAs.
- Add custom marks and user journey steps.
- Add low-end device classification.
- Add metric sampling policies per route.

### Script Governance

- Add consent API:

```ts
tzadik.consent.grant('analytics');
tzadik.consent.revoke('analytics');
```

- Add script timeout and retry policy.
- Add facade component helpers.
- Add known-provider presets.
- Add Partytown bridge.
- Add script compatibility report.

### Navigation

- Add prefetch hit/miss tracking.
- Add route popularity map.
- Add Speculation Rules with eagerness levels.
- Add prerender side-effect warnings.
- Add SPA router adapter hooks.

### Build Plugin

- Load `tzadik.config.ts`.
- Emit route manifest.
- Emit chunk graph.
- Add per-route budget checks.
- Add dependency warnings.
- Export CI JSON.
- Add source map integration behind a flag.

### CLI

- `tzadik init`
- `tzadik analyze`
- `tzadik report`
- `tzadik dev`
- `tzadik doctor`
- `tzadik budgets`

### Dashboard

- Manifest upload/read.
- RUM event viewer.
- Route drilldown.
- Script cost view.
- Long-task timeline.
- Recommendations.
- Before/after comparisons.

### Server

- Strict payload schema.
- Express middleware.
- Hono middleware.
- Next route handler helper.
- SvelteKit endpoint helper.
- SQLite adapter.
- Postgres adapter after self-host mode is stable.

## Claim Policy

Allowed claims:

- Measures real-user Web Vitals.
- Helps protect the main thread with scheduling helpers.
- Provides third-party script loading strategies.
- Supports navigation prefetching with safety controls.
- Enforces build budgets through Vite.
- Gives actionable reports.

Avoid claims:

- "Automatically makes every app fast."
- "Fixes Core Web Vitals automatically."
- "Runs all third-party scripts safely in workers."
- "Replaces framework-level performance architecture."
- "Guarantees better Lighthouse scores."

## Immediate Next Engineering Tasks

1. Add `defineTzadikConfig` alias and keep `definetzadikConfig` temporarily for compatibility.
2. Implement Vite/CLI config discovery for `tzadik.config.ts`.
3. Improve manifest/report with budget pass/fail status.
4. Add navigation and reporting tests.
5. Wire Speculation Rules behind `navigation.speculationRules`.
6. Document script strategy behavior and worker fallback.
7. Replace dashboard placeholder with a manifest reader view.
