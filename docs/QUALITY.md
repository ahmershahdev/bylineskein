# Verification and release test strategy

## Required quality gates

- Maintain requirements-to-test traceability for every role, permitted/denied action, domain invariant, page, REST route, plugin hook, block/widget render/control, job, import/export and integration. Add tests incrementally, repeat full suite in M9/M10. Roles: Reader, author, copy editor, section editor, subscriber, publisher, moderator, administrator.
- Target 100% first-party project-wide branch coverage across custom PHP and JavaScript/TypeScript. Use PHPUnit with Xdebug branch/path coverage (configure branch coverage explicitly) and Vitest/Istanbul or equivalent for JS. Track statements, functions and lines; report per package and merged where valid. Exclude only documented third-party/core/generated/vendor fixtures. Exercise edge cases, denied paths, assertions and mutation tests for critical invariants. Coverage claims require actual reports.
- Unit, WordPress integration, API contract, migration/rollback, property-based, authorization matrix, concurrency/race, component, visual regression, accessibility and security tests. Test clean activation, update and deactivation, multisite only if supported, plugin compatibility and import/export. Verify relevant WordPress hooks, REST permissions and caches.
- Playwright runs Chromium, Firefox, WebKit, desktop/mobile/tablet with distinct accounts, isolated contexts, synthetic seed, real PHP/database/workers and sandbox payment/email adapters as applicable. Verify every task with success, denial, error, retries and slow/offline networks; collect failure traces, console errors, screenshots and reproducible identifiers.
- Docker Compose test profile: fresh build, pinned dependencies, initialization/seed, isolate network, service readiness, health and smoke, restarts, failure recovery, graceful shutdown, migrations, persistence, backups/restore, queue replay and service resource constraints. Run from clean clone with no production secrets.
- Simulate 5 concurrent distinct user accounts, then 10, distributed across all applicable roles. Use a role/action coverage ledger; repeat with permutations until every task is exercised. Coordinate collision cases (same record, final slot/unit, stale edits, duplicate callbacks); assert invariants via authorized API/database checks. Fix failures, add regression case, rerun entire suite and record results.
- Use k6 on isolated local Docker stack for smoke, baseline, ramp, load, stress, spike and soak; establish realistic p50/p95/p99, throughput/error/resource ceilings, worker delay, response correctness and database utilization. Document machine, seed, load generator and discovered breakpoints. Resolve regressions and rerun; keep free demonstration hosting out of load tests.
- Security: ASVS traceability, authorization, CSRF/CSP, SSRF/SQLi/XSS, audit and signing, throttling, bans, corrupt/malicious file tests, replay, race conditions, dependency/secret scanning and safe local scans. Validate future AI prompt-injection controls only where an AI component exists.
- Accessibility and SEO: axe, manual keyboard/screen-reader, contrast, reduced motion, fonts and responsive states; verify status codes, metadata/canonical, JSON-LD, breadcrumbs, private routes, Brotli/gzip, cache invalidation and actual offline/reconnection behavior.

## Project-specific journeys

1. Editorial model and block library — Implement authors, sections, editions, tags, reusable Gutenberg blocks, citations and revisions. Reader experience and search — Build responsive article and archive views, article navigation, reading preferences, structured search and related content.
2. Editorial assignment and approvals — Develop pitches, deadlines, review states, permissions, version comparisons and approval audit. Scheduling and publishing integrity — Support embargoes, timed releases, corrections, redirects, revisions and collision-safe publishing.
3. Membership entitlement and billing — Implement plans, verified subscriber accounts, sandbox renewal lifecycle, cancellation and entitlement checks. Newsletter and feed operations — Provide opt-in, preferences, RSS, unsubscribe, scoped subscriber exports and local email queue.
4. Comments and moderation — Implement reader discussion, reporting, moderator queues, spam controls and appeal workflow. Publisher analytics and operations — Show content performance, reach and subscription metrics using privacy-conscious event aggregation.
5. Content quality and workflow jobs — Add scheduled link validation, accessibility lint and reminders with retry-safe job management. Syndication and archive portability — Build signed partner feed or REST exports, durable identifiers, tested import/archive recovery and public correction history.

## M9/M10 closure

Publish actual branch coverage reports, user/action matrix, browser and Docker smoke traces, stress results before/after repair, resource measurements, accessibility and security reports, verified backup/restore and SBOM. File defects with severity, role, seed, reproduction, observed/expected, root cause and regression evidence. Release only when checks pass and blocking defects are repaired. Capture real logo, screenshot grid and diagrams; document local run steps. Hosted deployment is optional.

## References

- [Playwright test isolation](https://playwright.dev/docs/browser-contexts)
- [Playwright traces](https://playwright.dev/docs/trace-viewer)
- [PHPUnit code coverage](https://docs.phpunit.de/en/12.5/code-coverage.html)
- [Xdebug code coverage](https://xdebug.org/docs/code_coverage)
- [k6 scenarios](https://grafana.com/docs/k6/latest/using-k6/scenarios/)
