# BylineSkein delivery roadmap

All ten milestones are open planning stages. Tests, threat controls and documentation are maintained throughout development. Each issue requires implementation, appropriate tests and verifiable acceptance evidence; dates follow estimation.

## M1 - Product research, architecture and repository foundation

### Define product scope, journeys and visual design

Map requirements and every role (Reader, author, copy editor, section editor, subscriber, publisher, moderator, administrator) to tasks, acceptance criteria, sitemap and wireframes. Review three relevant Awwwards references, define original design tokens, accessibility and performance budgets.

### Establish reproducible WordPress engineering foundation

Define WordPress integration boundaries, GPL-compatible licenses, ADRs, logical ERD, REST contracts and migrations. Implement pinned PHP/WordPress/plugin versions, Docker Compose development and test profiles, synthetic seeds and CI lint/test foundation.

**Exit criteria:** Both workstreams pass their acceptance checks, relevant tests run, defects are resolved and documentation matches verified behavior.

## M2 - Identity, permissions and security foundation

### Identity lifecycle and authorization

Implement unique normalized verified email, maintained disposable-domain checks with an appeal path, strong password policy and vetted WordPress hashing, MFA/recovery, secure session rotation, role/capability and object-level access checks, abuse restrictions and explicit authorization tests.

### Secure WordPress infrastructure and request boundaries

Implement CSRF nonce and origin checks, request validation, SQL injection and output-escaping tests, nonce-based CSP compatibility, throttling, signed replay-safe callbacks where used, audited moderation, ClamAV upload quarantine, safe secrets and least-privilege services.

**Exit criteria:** Both workstreams pass their acceptance checks, relevant tests run, defects are resolved and documentation matches verified behavior.

## M3 - Editorial content and discovery

### Editorial model and block library

Implement authors, sections, editions, tags, reusable Gutenberg blocks, citations and revisions.

### Reader experience and search

Build responsive article and archive views, article navigation, reading preferences, structured search and related content.

**Exit criteria:** Both workstreams pass their acceptance checks, relevant tests run, defects are resolved and documentation matches verified behavior.

## M4 - Newsroom workflows

### Editorial assignment and approvals

Develop pitches, deadlines, review states, permissions, version comparisons and approval audit.

### Scheduling and publishing integrity

Support embargoes, timed releases, corrections, redirects, revisions and collision-safe publishing.

**Exit criteria:** Both workstreams pass their acceptance checks, relevant tests run, defects are resolved and documentation matches verified behavior.

## M5 - Subscriptions and newsletters

### Membership entitlement and billing

Implement plans, verified subscriber accounts, sandbox renewal lifecycle, cancellation and entitlement checks.

### Newsletter and feed operations

Provide opt-in, preferences, RSS, unsubscribe, scoped subscriber exports and local email queue.

**Exit criteria:** Both workstreams pass their acceptance checks, relevant tests run, defects are resolved and documentation matches verified behavior.

## M6 - Community and editorial analytics

### Comments and moderation

Implement reader discussion, reporting, moderator queues, spam controls and appeal workflow.

### Publisher analytics and operations

Show content performance, reach and subscription metrics using privacy-conscious event aggregation.

**Exit criteria:** Both workstreams pass their acceptance checks, relevant tests run, defects are resolved and documentation matches verified behavior.

## M7 - Editorial automation and syndication

### Content quality and workflow jobs

Add scheduled link validation, accessibility lint and reminders with retry-safe job management.

### Syndication and archive portability

Build signed partner feed or REST exports, durable identifiers, tested import/archive recovery and public correction history.

**Exit criteria:** Both workstreams pass their acceptance checks, relevant tests run, defects are resolved and documentation matches verified behavior.

## M8 - Security hardening, UX, SEO and reliability

### Complete responsive UI, accessibility and discoverability

Finish design system, keyboard/screen-reader checks and WCAG 2.2 AA, real HTTP error pages and network-aware offline/reconnect states. Use clean slugs, canonical, breadcrumbs, sitemap, JSON-LD (Article, NewsArticle, ProfilePage, BreadcrumbList), gzip/Brotli, cache invalidation and performance budgets.

### Execute threat model and recovery hardening

Verify all security controls, tamper-evident audit, rate/abuse controls, corrupt and malicious upload cases, concurrency and replay defenses, scoped caches, backup/restore, secret/dependency scans, logging and resource limits. Resolve and retest defects.

**Exit criteria:** Both workstreams pass their acceptance checks, relevant tests run, defects are resolved and documentation matches verified behavior.

## M9 - Complete verification, multi-user stress and defect repair

### 100% first-party branch coverage and full E2E testing

Map every role/action and endpoint, block/widget, plugin hook, job and state transition to tests. Use PHPUnit and Xdebug branch coverage, JS coverage and Playwright Chromium/Firefox/WebKit across viewport sizes, validation/denial/failure cases, accessibility and visual regression. Fix defects and rerun.

### Docker smoke, 5–10 simultaneous users and stress suites

Build an isolated Docker test stack; exercise every permitted and forbidden user workflow in concurrent groups of 5 and 10, with distinct accounts, synchronization barriers, invariant checks, smoke, k6 load/stress/spike/soak, restarts and offline recovery. Record breakpoints, fix failures, add regression tests and rerun.

**Exit criteria:** Both workstreams pass their acceptance checks, relevant tests run, defects are resolved and documentation matches verified behavior.

## M10 - Final readiness, documentation and project showcase

### Verify clean-clone release and publish evidence

Rebuild and seed from a fresh clone; run full CI, branch coverage, browser matrix, concurrent user/load tests, security checks, restore drill and SBOM. Document real measurements, remaining limits and defects; tag only after acceptance. Hosted deployment remains optional.

### Complete README, GitHub Wiki and repository showcase

Create original BylineSkein logo and actual 2x2 or 3x3 screenshot grid from passing build with alt text and consistent cropping; update architecture, ERD, stack, setup/demo guide, security and quality evidence; publish wiki, llms.txt and llms-full.txt from public docs. Validate links, formatting, reproducibility and platform exports.

**Exit criteria:** Both workstreams pass their acceptance checks, relevant tests run, defects are resolved and documentation matches verified behavior.
