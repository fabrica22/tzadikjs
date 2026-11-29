# tzadik.js Competitive Landscape

This document turns the research plan into a current product map. The goal is not to copy every tool. The goal is to understand every major capability developers already reach for, then decide what `tzadik.js` should unify, wrap, integrate with, or explicitly leave to specialists.

## Product Thesis

The market already has excellent point solutions:

- `web-vitals` and Perfume.js measure real-user performance.
- Partytown, Next.js Script, and Nuxt Scripts govern third-party scripts.
- Quicklink, Guess.js, and the Speculation Rules API improve future navigations.
- Lighthouse CI and Unlighthouse audit lab performance and enforce budgets.
- Frameworks such as Qwik, Astro, Next, and Nuxt bake performance into their architecture.

The gap is a framework-agnostic operating layer that connects these concerns:

```txt
field metrics -> diagnosis -> runtime controls -> build budgets -> local dashboard -> CI gates
```

`tzadik.js` should be the one package developers add when they want a coherent performance governance layer, not another isolated metric collector.

## Alternatives And Lessons

| Area | Existing tools | What they prove | What tzadik.js should include |
|---|---|---|---|
| Core Web Vitals RUM | `web-vitals`, Perfume.js | Developers need tiny, trusted field metrics with attribution and device context. | Use `web-vitals` as the trusted measurement source, add queueing, route context, dashboard views, alerts, and optimization recommendations. |
| Third-party script loading | Partytown, Next.js Script, Nuxt Scripts | Script timing and worker offload matter, but compatibility and framework lock-in are problems. | Framework-agnostic script registry with triggers, consent, cost attribution, facade helpers, optional Partytown integration, and safe fallback. |
| Navigation acceleration | Quicklink, Guess.js, Speculation Rules API | Idle viewport prefetch, intent prefetch, analytics prediction, and browser-native prerender each solve part of the problem. | One navigation layer with conservative defaults, network awareness, deny rules, hit/miss reporting, and progressive Speculation Rules support. |
| Main-thread responsiveness | Scheduler API, Long Tasks API, manual chunking | INP requires yielding and long-task visibility; browser API support is uneven. | Stable `yield`, `task`, `chunk`, `idle`, interaction guard, and dev warnings with feature detection. |
| Lab and CI auditing | Lighthouse CI, Unlighthouse | Teams need repeatable budgets and route coverage, but lab reports are separate from runtime data. | Vite-first bundle manifest, budget gates, optional Lighthouse/Unlighthouse import, and reports that correlate bundle cost with RUM. |
| Framework performance models | Qwik, Astro islands, Next/Nuxt adapters | Some wins require compiler or framework control. | Adapters where useful, but no false claim that a generic runtime can create resumability or perfect island hydration. |
| Asset delivery | Critters, compression plugins, image/CDN tooling | CSS, compression, fonts, and images are major LCP/CLS inputs. | Diagnostics and optional plugin hooks. Avoid becoming a full asset optimizer until core runtime/build/reporting is mature. |

## Source Notes

- Google `web-vitals` is a small modular library for measuring Core Web Vitals on real users, matching Chrome and Google tooling, with an attribution build for root-cause diagnostics: https://github.com/GoogleChrome/web-vitals
- Perfume.js is a small RUM library that reports field data, device enrichment, Web Vitals score, resource timing, and user-action timing to analytics tools: https://github.com/Zizzamia/perfume.js
- Next.js Script supports `beforeInteractive`, `afterInteractive`, `lazyOnload`, and experimental `worker` strategies, but is Next-specific: https://nextjs.org/docs/app/api-reference/components/script
- Nuxt Scripts provides a Nuxt-specific abstraction over third-party scripts with SSR safety, type safety, triggers, privacy/security focus, and facade components: https://scripts.nuxt.com/
- Partytown moves suitable third-party scripts to a web worker to free the main thread, isolate long-running work, and throttle DOM access, but compatibility still requires care: https://partytown.qwik.dev/
- Quicklink observes in-viewport links, waits for idle time, supports limits/throttling/ignore rules, and prefetches or prerenders future pages: https://github.com/GoogleChromeLabs/quicklink
- The Speculation Rules API gives a browser-native way to express document prefetch/prerender rules, but does not handle subresource prefetches: https://developer.mozilla.org/en-US/docs/Web/API/Speculation_Rules_API
- `scheduler.yield()` lets long-running work yield to the main thread and resume later; browser support is still not universal, so wrappers need fallbacks: https://developer.mozilla.org/en-US/docs/Web/API/Scheduler/yield
- The Long Tasks API surfaces work that keeps the main UI thread busy for 50ms or more through `PerformanceObserver`: https://developer.mozilla.org/en-US/docs/Web/API/PerformanceLongTaskTiming
- Unlighthouse runs Lighthouse across an entire site in parallel and gives a unified report; this is complementary lab tooling, not a runtime layer: https://unlighthouse.dev/
- Critters inlines critical CSS and lazy-loads the rest; it is a useful adjacent build-time idea, but not core to the first MVP: https://github.com/GoogleChromeLabs/critters

## Product Requirements Derived From Competitors

### Must Be First-Class

- RUM queue with Web Vitals, long tasks, resources, routes, device/network context, and attribution.
- INP-first scheduler helpers that are safe on every browser.
- Script registry with timing strategies, consent gates, facade patterns, and cost reporting.
- Navigation layer with hover/touch intent, viewport idle prefetch, denylist, concurrency, Save-Data respect, and Speculation Rules where supported.
- Build plugin that emits manifests, budgets, route data, and terminal reports.
- CLI that initializes config, runs analysis, and produces HTML/JSON reports.
- Local dashboard that makes performance work understandable without a SaaS account.

### Should Integrate Rather Than Rebuild

- `web-vitals`: depend on it for metric correctness.
- Partytown: provide configuration and compatibility wrappers before attempting a custom worker bridge.
- Lighthouse CI/Unlighthouse: import or orchestrate reports rather than replacing lab audits.
- Rollup/Vite ecosystem analyzers: consume manifest concepts and optionally export compatible data.

### Should Not Claim

- Automatic conversion of React/Vue/Svelte apps into Qwik-style resumability.
- Universal worker compatibility for arbitrary third-party scripts.
- Guaranteed LCP/CLS fixes without markup, server, asset, and layout cooperation.
- Performance improvements from runtime code alone when the problem is bundle size, server latency, image delivery, or CSS architecture.

## Differentiation

`tzadik.js` should win by being:

- Framework-agnostic by default, with adapters as thin convenience layers.
- Safe by default, preferring observation and reversible controls over aggressive mutation.
- INP-focused, because responsiveness is now central to Core Web Vitals.
- Opinionated in reports, not magical in runtime behavior.
- Honest about limits, which makes the library credible for senior engineers.

## Strategic Direction

The product should evolve in this order:

1. Make measurement and reporting correct.
2. Make runtime controls safe and ergonomic.
3. Make build-time budgets actionable.
4. Build dashboard workflows around decisions, not raw charts.
5. Add framework adapters only after the generic runtime contracts stabilize.
6. Add experimental automation after diagnostics and fallbacks are proven.
