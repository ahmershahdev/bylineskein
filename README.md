# BylineSkein

**Editorial publishing and multi-author digital magazine**

A PHP-first WordPress application with a custom theme, Gutenberg blocks and a domain plugin. Use WordPress APIs, REST endpoints and custom InnoDB tables for transactional invariants where necessary.

> Status: repository foundation and planned development. Features, verification targets and diagrams describe intended scope; implementation and measured evidence are tracked by milestones.

## Product scope

- **Editorial content and discovery** — Editorial model and block library. Reader experience and search.
- **Newsroom workflows** — Editorial assignment and approvals. Scheduling and publishing integrity.
- **Subscriptions and newsletters** — Membership entitlement and billing. Newsletter and feed operations.
- **Community and editorial analytics** — Comments and moderation. Publisher analytics and operations.
- **Editorial automation and syndication** — Content quality and workflow jobs. Syndication and archive portability.

## Intended users

Reader, author, copy editor, section editor, subscriber, publisher, moderator, administrator.

## Development roadmap

| Milestone | Scope |
| --- | --- |
| [M1](https://github.com/ahmershahdev/bylineskein/milestones) | Product research, architecture and repository foundation |
| [M2](https://github.com/ahmershahdev/bylineskein/milestones) | Identity, permissions and security foundation |
| [M3](https://github.com/ahmershahdev/bylineskein/milestones) | Editorial content and discovery |
| [M4](https://github.com/ahmershahdev/bylineskein/milestones) | Newsroom workflows |
| [M5](https://github.com/ahmershahdev/bylineskein/milestones) | Subscriptions and newsletters |
| [M6](https://github.com/ahmershahdev/bylineskein/milestones) | Community and editorial analytics |
| [M7](https://github.com/ahmershahdev/bylineskein/milestones) | Editorial automation and syndication |
| [M8](https://github.com/ahmershahdev/bylineskein/milestones) | Security hardening, UX, SEO and reliability |
| [M9](https://github.com/ahmershahdev/bylineskein/milestones) | Complete verification, multi-user stress and defect repair |
| [M10](https://github.com/ahmershahdev/bylineskein/milestones) | Final readiness, documentation and project showcase |

See the [detailed roadmap](docs/ROADMAP.md) and [GitHub milestones](https://github.com/ahmershahdev/bylineskein/milestones).

## Engineering documentation

- [Architecture and proposed ERD](docs/ARCHITECTURE.md)
- [Original design, SEO and performance](docs/DESIGN.md)
- [Security engineering and threat model](docs/SECURITY-ENGINEERING.md)
- [Testing and 5–10-user scenario plan](docs/QUALITY.md)
- [GitHub wiki](https://github.com/ahmershahdev/bylineskein/wiki) · [Wiki publication source](docs/wiki/README.md)

## Development and demonstration

M1 establishes the reproducible Docker Compose stack with pinned versions, seeded example content and initial automated checks. M10 publishes verified clean-clone instructions, actual logo, architecture, ERD, technical stack, aligned screenshot grid and test evidence. Local demonstrations are required; external hosting is optional. Free PHP/MySQL hosting can be evaluated for small portfolio demos. Stress tests run on isolated local Docker infrastructure.

## Contributing and license

[Contributing](CONTRIBUTING.md) · [Code of conduct](CODE_OF_CONDUCT.md) · [Security policy](SECURITY.md) · [GPL-2.0-or-later](LICENSE)
