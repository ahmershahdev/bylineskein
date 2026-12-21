# Security engineering and threat model

Status: planned control baseline. Maintain a traceable OWASP ASVS control matrix, threat model, abuse cases, tests and actual evidence from M2 through M10.

## Identity and authorization

- Use verified, normalized and unique email with maintained disposable-domain policy and false-positive review. Enforce long strong passwords, breached-password screening, vetted current WordPress password hashing, MFA and recovery paths. Rate-limit login/reset/invites; avoid enumeration, stuffing and lockout abuse. Expire and hash reset/verification tokens; revoke sessions on security events.
- Enforce least privilege, capability checks and resource ownership on every WordPress admin action, REST route permission_callback, widget action, file and background job. Guard IDOR/BOLA, privilege escalation, tenant leakage, overbroad REST _fields/projections and private content export. Treat URL IDs, metadata and form fields as untrusted.
- Apply WordPress CSRF nonces, checks of origin and capabilities to authenticated writes. Nonces alone do not authorize actions. Use fresh per-response CSP script/style nonces or approved hashes, test compatibility with actual theme/editor/checkout, avoid broad unsafe-inline/eval; enforce restrictive framing, HTTPS/HSTS for deployed TLS, secure HttpOnly/SameSite cookies, CORS allowlists, content-type and referrer policy.

## Request and state integrity

- Validate inputs by allowlist, type, range, size/depth; use prepared $wpdb queries and WordPress APIs, strict filter/projection allowlists, safe JSON serialization, context-appropriate output escaping and HTML allowlists. Test SQL injection, XSS, SSRF, CSRF, directory traversal, XXE, command/template injection, object injection/deserialization, mass assignment, malicious redirects and prototype pollution for JS.
- Apply per-IP/account/route limits, throttles and quotas, connection/body/timeout limits, bounded jobs, concurrency caps, backpressure and graceful 429/503. Test DoS/PDoS destructive requests, resource exhaustion, bans and evasion. Implement reasoned temporary blocks and reviewed permanent bans/blacklists, expiry, appeal and unban; audit all enforcement actions.
- Use transactions, unique constraints, atomic condition updates, optimistic versions, idempotency keys, outbox/inbox deduplication and bounded retries. Verify HMAC/asymmetric digital signatures with timestamp, constant-time compare and replay checks for webhooks and signed artifacts. Enforce invariants with synchronized concurrent operations and recovery tests.
- Record append-only, tamper-evident audit events with actor, scope, timestamp, request identifier, redacted changes, policy and outcome; use hash chaining or signatures where integrity warrants. Separate audit access from ordinary administration, verify hash integrity and record restore evidence. Never log passwords, tokens or sensitive raw user content.

## Files, secrets and dependency security

- Enforce upload quarantine, file count/size limits, extension/MIME/magic checks, image decode/re-encode where appropriate, parser sandbox, decompression limits, safe names and storage paths, checksum, ClamAV scanning and restrictive delivery access. Reject corrupt, spoofed, truncated, malformed and polyglot files. Fail closed or keep quarantine on scanner outage. Use harmless EICAR and malformed fixtures only in an isolated development environment.
- Store credentials outside source, images, bundled JS, template exports and logs; use environment secrets, limited scopes, strong random tokens, rotate and revoke. Separate public media from private data; enforce retention, consent, deletion, opt-out and backup/restore. Use synthetic demonstration and test data.
- Pin WordPress, PHP, packages and plugins to verified supported releases; verify WP-CLI core checksums and trusted dependencies. Maintain Composer/npm locks, PHPCS/WPCS, PHPStan, dependency audit, secret scan, SBOM, container SCA, safe local ZAP checks, minimal workflow permissions and action SHA pins. No paid plugin/asset archives or proprietary license keys committed. Test plugin compatibility and safe upgrades/rollback.
- Treat any future AI, imported text, remote data or uploaded instructions as untrusted. If a model-driven feature is approved later, isolate retrieval and execution; typed allowlisted actions, permission checks, output validation, approval for high-impact writes, budgets, no arbitrary code/SQL, direct/indirect prompt injection, exfiltration and poisoning tests. Any automated action must follow normal domain authorization.

## Domain-specific threats

- Editorial content and discovery: verify actor boundaries, malicious input, duplicate actions, stale state and rollback in editorial model and block library and reader experience and search.
- Newsroom workflows: verify actor boundaries, malicious input, duplicate actions, stale state and rollback in editorial assignment and approvals and scheduling and publishing integrity.
- Subscriptions and newsletters: verify actor boundaries, malicious input, duplicate actions, stale state and rollback in membership entitlement and billing and newsletter and feed operations.
- Community and editorial analytics: verify actor boundaries, malicious input, duplicate actions, stale state and rollback in comments and moderation and publisher analytics and operations.
- Editorial automation and syndication: verify actor boundaries, malicious input, duplicate actions, stale state and rollback in content quality and workflow jobs and syndication and archive portability.

## Release gate

Resolve critical/high findings and all auth/data-integrity or malware boundary failures; verify tests after remediation. Record incident response steps, key revocation, containment, restore and evidence. Run security and load checks only on authorized isolated environments.

## References

- [WordPress hardening](https://wordpress.org/documentation/article/hardening-wordpress/)
- [WordPress security APIs](https://developer.wordpress.org/apis/security/)
- [OWASP ASVS](https://asvs.owasp.org/)
- [OWASP file upload guidance](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html)
- [OWASP LLM prompt injection prevention](https://cheatsheetseries.owasp.org/cheatsheets/LLM_Prompt_Injection_Prevention_Cheat_Sheet.html)
