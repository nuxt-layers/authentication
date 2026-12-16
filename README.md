# @nuxt-layers/authentication

> **AI-driven development.** This repository is part of Nuxt Layers, an experimental initiative that develops software with AI under human direction. The project owner decides requirements, governance, acceptance and releases. All contributions meet the same standards; see [CONTRIBUTING.md](CONTRIBUTING.md).

A Nuxt 4 **foundation** capability that proves who controls an application's sign-in credentials, at what assurance, and whether that proof is still valid. It gives consuming artefacts a trustworthy **authentication assertion** and decides nothing about business permissions.

## Is it for you?

| Authentication provides | It leaves to others |
|---|---|
| Email and password with compromised-password checks, verification and reset | Principals, standing, groups and tenants (Identity) |
| TOTP, backup codes and passkeys, including passwordless sign-in and step-up | Permissions and roles (Authorisation) |
| Sessions: rotation, idle and absolute expiry, revocation, the person's own session list | Names, pictures and other personal attributes (Profile) |
| Sign-in with OIDC and common OAuth providers, linked only explicitly | Navigation, chrome and theming (the host and Theme Manager) |
| Service-identity credentials and short-lived tokens; passkey-only emergency accounts | Audit storage, reporting and mail transport (their owners) |
| Throttling, enumeration resistance, retention and security events | |
| Optional accessible, localisable pages and components, or none (headless) | |

Authentication is tenant-agnostic and secure by default: **multi-factor authentication is required** unless a host records a risk treatment for loosening it.

## Getting started

[CONTRACT.md](CONTRACT.md) is the complete public contract: installation, settings, what the host supplies, every function, endpoint, type, error, event and screen, and how to build a conforming test double. Each item is marked **Implemented**, **Changes** or **Planned**, so you can see exactly what works on `master` today.

In outline, a host:

1. adds the package from this repository's `master` and extends the layer in `nuxt.config.ts`;
2. supplies a PostgreSQL pool, mail delivery and, through the IAM suite, Identity, from one server plugin;
3. protects its own server routes with `requireAuthenticatedPrincipal(event)` and passes the result to Authorisation.

Route middleware improves the experience; the server check is the security boundary.

## Dependencies

- **Required:** a PostgreSQL database supplied by the host, Identity's standing and principal-lifecycle operations, and trusted time. Mail delivery is required while email verification or password reset is enabled.
- **Optional:** Authorisation (for administrative functions), Configuration, a legal-hold source, external identity providers, a guest-eligibility source and Theme Manager (for the default pages).

Infrastructure needs are declared in [infrastructure-requirements.json](infrastructure-requirements.json); the development toolchain in [toolchain.json](toolchain.json); the implemented manifest in [capability.json](capability.json).

## Documentation

| Document | Purpose |
|---|---|
| [CONTRACT.md](CONTRACT.md) | Public contract and implementation status |
| [PLAN.md](PLAN.md) | Remaining implementation work |
| [CHANGELOG.md](CHANGELOG.md) | Major changes |
| [STORAGE-REGISTER.md](STORAGE-REGISTER.md) | Everything the layer stores |
| [RESOURCES.md](RESOURCES.md) | Governing decisions, standards and external references |
| [docs/architecture.md](docs/architecture.md) | Internal structure for maintainers |
| [docs/contracts.md](docs/contracts.md) | Detailed maintainer specification |
| [docs/threat-model.md](docs/threat-model.md) | Threats and control register |
| [docs/repository-security.md](docs/repository-security.md) | Repository security configuration |
| [AGENTS.md](AGENTS.md), [CONTRIBUTING.md](CONTRIBUTING.md), [SECURITY.md](SECURITY.md) | How to work on this repository and report vulnerabilities |

## Licence

MIT; see [LICENSE](LICENSE).
