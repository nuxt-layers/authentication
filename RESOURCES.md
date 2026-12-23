# Resources

> **Summary:** every external document this repository relies on, one row each, at the revision it was checked. Other documents name a row here instead of linking out (ADR-0010). Software dependencies follow ADR-0008 and are not listed.

**Status** of each row: **Verified** means read at the stated revision for this file; **Unverified** means relied on but not yet reviewed at an immutable revision. **Normative** rows bind this repository; **informative** rows explain or guide.

## Governing architecture (`nuxt-layers/architecture`)

All rows are **verified** and **normative** at `aa825e9a5b17674ac4bf75252f6728f826c4f0bf`, except ADR-0023, which states its own revision.

| Entry | Document | Relied on for |
|---|---|---|
| Architecture instructions | [AGENTS.md](https://github.com/nuxt-layers/architecture/blob/aa825e9a5b17674ac4bf75252f6728f826c4f0bf/AGENTS.md) | Machine-assisted work (`AGENTS.md`) |
| Development protocol | [CONTRIBUTING.md](https://github.com/nuxt-layers/architecture/blob/aa825e9a5b17674ac4bf75252f6728f826c4f0bf/CONTRIBUTING.md) | Acceptance gates G1–G4 and verification handover |
| Document hierarchy | [README.md](https://github.com/nuxt-layers/architecture/blob/aa825e9a5b17674ac4bf75252f6728f826c4f0bf/README.md#which-document-wins) | Which document wins |
| Authentication design | [Authentication conceptual design](https://github.com/nuxt-layers/architecture/blob/aa825e9a5b17674ac4bf75252f6728f826c4f0bf/docs/capabilities/authentication/capability-record.md) | The approved responsibilities, interfaces and acceptance behind `CONTRACT.md` |
| Authentication descriptor | [artefact.json](https://github.com/nuxt-layers/architecture/blob/aa825e9a5b17674ac4bf75252f6728f826c4f0bf/docs/capabilities/authentication/artefact.json) | Discovery interface identifiers and conceptual dependencies |
| IAM Integration design | [IAM Integration conceptual design](https://github.com/nuxt-layers/architecture/blob/aa825e9a5b17674ac4bf75252f6728f826c4f0bf/docs/compositions/iam-integration/compositions-record.md) | Directed authority model, reservation order and caller resolution |
| Identity design | [Identity conceptual design](https://github.com/nuxt-layers/architecture/blob/aa825e9a5b17674ac4bf75252f6728f826c4f0bf/docs/capabilities/identity/capability-record.md) | Standing, reservations and service custody consumed through the identity port |
| Attendance design | [Attendance conceptual design](https://github.com/nuxt-layers/architecture/blob/aa825e9a5b17674ac4bf75252f6728f826c4f0bf/docs/capabilities/attendance/capability-record.md) | Guest eligibility (ATT-09/10) |
| Artefact definition | [Artefact definition](https://github.com/nuxt-layers/architecture/blob/aa825e9a5b17674ac4bf75252f6728f826c4f0bf/docs/artefact-definition.md) | Conceptual and implemented descriptors |
| Infrastructure record | [Infrastructure specification](https://github.com/nuxt-layers/architecture/blob/aa825e9a5b17674ac4bf75252f6728f826c4f0bf/docs/infrastructure/infrastructure/infrastructure-record.md) | Acceptance gates DB-01, UTC-01, ML-01, SEC-02, APP-01–04 |
| Requirements schema | [infrastructure-requirements.schema.json](https://github.com/nuxt-layers/architecture/blob/aa825e9a5b17674ac4bf75252f6728f826c4f0bf/schemas/infrastructure-requirements.schema.json) | `infrastructure-requirements.json` |
| Capability manifest schema | [capability.schema.json](https://github.com/nuxt-layers/architecture/blob/aa825e9a5b17674ac4bf75252f6728f826c4f0bf/schemas/capability.schema.json) | Shape of `capability.json` |
| Toolchain record schema | [toolchain.schema.json](https://github.com/nuxt-layers/architecture/blob/aa825e9a5b17674ac4bf75252f6728f826c4f0bf/schemas/toolchain.schema.json) | Shape of `toolchain.json` |
| Schema guidance | [schemas/README.md](https://github.com/nuxt-layers/architecture/blob/aa825e9a5b17674ac4bf75252f6728f826c4f0bf/schemas/README.md) | Declaration applicability and validation |
| ADR-0002 | [Composition-supplied persistence and capability-owned schemas](https://github.com/nuxt-layers/architecture/blob/aa825e9a5b17674ac4bf75252f6728f826c4f0bf/docs/decisions/ADR-0002-composition-supplied-persistence-and-capability-owned-schemas.md) | The host's pool, the owned `authentication` schema and migrations |
| ADR-0005 | [IAM suite](https://github.com/nuxt-layers/architecture/blob/aa825e9a5b17674ac4bf75252f6728f826c4f0bf/docs/decisions/ADR-0005-iam-suite.md) | Ownership split between Authentication, Identity, Authorisation and Profile |
| ADR-0006 | [Polyglot persistence and data-store security](https://github.com/nuxt-layers/architecture/blob/aa825e9a5b17674ac4bf75252f6728f826c4f0bf/docs/decisions/ADR-0006-polyglot-persistence-and-data-store-security.md) | Sign-in identifiers belong to Authentication; data-store controls |
| ADR-0007 | [Break-glass emergency access](https://github.com/nuxt-layers/architecture/blob/aa825e9a5b17674ac4bf75252f6728f826c4f0bf/docs/decisions/ADR-0007-break-glass-emergency-access.md) | Passkey-only emergency accounts |
| ADR-0008 | [Independent layer delivery](https://github.com/nuxt-layers/architecture/blob/aa825e9a5b17674ac4bf75252f6728f826c4f0bf/docs/decisions/ADR-0008-independent-layer-delivery.md) | Following `master`; releases suspended; compatibility |
| ADR-0009 | [Headless capability layers](https://github.com/nuxt-layers/architecture/blob/aa825e9a5b17674ac4bf75252f6728f826c4f0bf/docs/decisions/ADR-0009-headless-capability-layers.md) | Optional presentation and the headless surface |
| ADR-0010 | [Documentation style](https://github.com/nuxt-layers/architecture/blob/aa825e9a5b17674ac4bf75252f6728f826c4f0bf/docs/decisions/ADR-0010-documentation-style.md) | Root documents and where facts live |
| ADR-0011 | [Content, rich text, help and internationalisation](https://github.com/nuxt-layers/architecture/blob/aa825e9a5b17674ac4bf75252f6728f826c4f0bf/docs/decisions/ADR-0011-content-rich-text-help-and-internationalisation.md) | `help/` and `i18n/` resources |
| ADR-0012 | [Trivial composition](https://github.com/nuxt-layers/architecture/blob/aa825e9a5b17674ac4bf75252f6728f826c4f0bf/docs/decisions/ADR-0012-trivial-composition.md) | One composition call, 50-line budget, shared port shapes, DEP-01–08, `CONTRACT.md` structure |
| ADR-0013 | [Development toolchain baseline](https://github.com/nuxt-layers/architecture/blob/aa825e9a5b17674ac4bf75252f6728f826c4f0bf/docs/decisions/ADR-0013-development-toolchain-baseline.md) | `toolchain.json` and the Development Tools catalogue |
| ADR-0016 | [Controlled layer specialisation and composition](https://github.com/nuxt-layers/architecture/blob/aa825e9a5b17674ac4bf75252f6728f826c4f0bf/docs/decisions/ADR-0016-controlled-layer-specialisation-and-composition.md) | No `extends` edges to other capabilities |
| ADR-0017 | [Tenant hierarchy and accountable digital control](https://github.com/nuxt-layers/architecture/blob/aa825e9a5b17674ac4bf75252f6728f826c4f0bf/docs/decisions/ADR-0017-tenant-hierarchy-and-accountable-digital-control.md) | No tenant inheritance of credentials |
| ADR-0018 | [Policy governance and commercial entitlements](https://github.com/nuxt-layers/architecture/blob/aa825e9a5b17674ac4bf75252f6728f826c4f0bf/docs/decisions/ADR-0018-policy-governance-and-commercial-entitlements.md) | Policy revisions and procedural evidence |
| ADR-0019 | [Framework-independent software architecture](https://github.com/nuxt-layers/architecture/blob/aa825e9a5b17674ac4bf75252f6728f826c4f0bf/docs/decisions/ADR-0019-framework-independent-software-architecture.md) | The planned `./core` entry point |
| ADR-0020 | [Cryptographic agility and long-term security](https://github.com/nuxt-layers/architecture/blob/aa825e9a5b17674ac4bf75252f6728f826c4f0bf/docs/decisions/ADR-0020-cryptographic-agility-and-long-term-security.md) | Cryptographic profiles and key rotation |
| ADR-0021 | [Outcome-directed machine-assisted development](https://github.com/nuxt-layers/architecture/blob/aa825e9a5b17674ac4bf75252f6728f826c4f0bf/docs/decisions/ADR-0021-outcome-directed-machine-assisted-development.md) | `AGENTS.md` |
| ADR-0022 | [Cohesive domain architecture and shared information](https://github.com/nuxt-layers/architecture/blob/aa825e9a5b17674ac4bf75252f6728f826c4f0bf/docs/decisions/ADR-0022-cohesive-domain-architecture-and-shared-information.md) | Required dependencies stay required |
| ADR-0023 | [Guest eligibility supplied by its source](https://github.com/nuxt-layers/architecture/blob/49064539232439594975a2876fffb38c13361522/docs/decisions/ADR-0023-guest-eligibility-supplied-by-its-source.md) | Guest operations (§3.8, §4.10). Accepted at `49064539232439594975a2876fffb38c13361522`; it supersedes the guest passages of the design and descriptor rows above |
| Architecture standard | [Architecture standard](https://github.com/nuxt-layers/architecture/blob/aa825e9a5b17674ac4bf75252f6728f826c4f0bf/docs/standards/architecture-standard.md) | Platform invariants |
| Capability standard | [Capability standard](https://github.com/nuxt-layers/architecture/blob/aa825e9a5b17674ac4bf75252f6728f826c4f0bf/docs/standards/capability-standard.md) | Root documents, `capability.json`, native export, testing |
| Identity and access standard | [Identity and access standard](https://github.com/nuxt-layers/architecture/blob/aa825e9a5b17674ac4bf75252f6728f826c4f0bf/docs/standards/identity-and-access-standard.md) | Assurance and permission rules |
| Security standard | [Security standard](https://github.com/nuxt-layers/architecture/blob/aa825e9a5b17674ac4bf75252f6728f826c4f0bf/docs/standards/security-standard.md) | Security baseline and risk treatments |
| Privacy standard | [Privacy standard](https://github.com/nuxt-layers/architecture/blob/aa825e9a5b17674ac4bf75252f6728f826c4f0bf/docs/standards/privacy-standard.md) | Third parties and the storage register |
| Engineering standard | [Engineering standard](https://github.com/nuxt-layers/architecture/blob/aa825e9a5b17674ac4bf75252f6728f826c4f0bf/docs/standards/engineering-standard.md) | Engineering requirements |
| Nuxt layer standard | [Nuxt layer standard](https://github.com/nuxt-layers/architecture/blob/aa825e9a5b17674ac4bf75252f6728f826c4f0bf/docs/standards/nuxt-layer-standard.md) | Nuxt-specific requirements |
| Composition standard | [Composition standard](https://github.com/nuxt-layers/architecture/blob/aa825e9a5b17674ac4bf75252f6728f826c4f0bf/docs/standards/composition-standard.md) | Host assembly and acceptance |
| Presentation standard | [Presentation standard](https://github.com/nuxt-layers/architecture/blob/aa825e9a5b17674ac4bf75252f6728f826c4f0bf/docs/standards/presentation-standard.md) | Tokens, WCAG 2.2 AA and i18n |

## Infrastructure (`nuxt-layers/infrastructure`)

**Verified**, **normative** at `a6836cea3c0758c5b3fa8cbea5988d2f83549fa1`.

| Entry | Document | Relied on for |
|---|---|---|
| Infrastructure contract | [CONTRACT.md](https://github.com/nuxt-layers/infrastructure/blob/a6836cea3c0758c5b3fa8cbea5988d2f83549fa1/CONTRACT.md) | Scoped PostgreSQL, synthetic SMTP and UTC assurance resources |
| UTC assurance schema | [utc-assurance.schema.json](https://github.com/nuxt-layers/infrastructure/blob/a6836cea3c0758c5b3fa8cbea5988d2f83549fa1/desktop/contracts/utc-assurance.schema.json) | Time-quality evidence mapped onto the clock port |
| Infrastructure catalogue | [infrastructure.json](https://github.com/nuxt-layers/infrastructure/blob/a6836cea3c0758c5b3fa8cbea5988d2f83549fa1/infrastructure.json) | Environment discovery |

## Contracts of interacting artefacts

**Verified** at the stated revision. **Normative** for the interface Authentication consumes or provides; the owning repository's contract stays authoritative.

| Entry | Document | Relied on for |
|---|---|---|
| Identity contract | [CONTRACT.md](https://github.com/nuxt-layers/identity/blob/7cfb0d0bc6ebb824575827798e5507f4a511db57/CONTRACT.md) | Identity and service identity ports, lifecycle events |
| Authorisation contract | [CONTRACT.md](https://github.com/nuxt-layers/authorisation/blob/20b2c1ca05bed068e73516fc57d0fc1e21043210/CONTRACT.md) | Access decisions, permission name syntax and subject shape |
| Clock contract | [CONTRACT.md](https://github.com/nuxt-layers/clock/blob/edc70238941b3e11bbed9a6b4e33441f80c2b362/CONTRACT.md) | `now()` and the separation of time-quality evidence |
| Configuration contract | [CONTRACT.md](https://github.com/nuxt-layers/configuration/blob/501c3296bedc7a784b56e4677bb42b147a13d861/CONTRACT.md) | Delivery of policy values |
| Cryptographic contract | [CONTRACT.md](https://github.com/nuxt-layers/cryptographic/blob/56e66b124b6974c99ca3c639c2a71872ecbb451a4912b1f67e086d4d7511931f/CONTRACT.md) | Cryptographic operations (target, not implemented) |
| Error Normalisation contract | [CONTRACT.md](https://github.com/nuxt-layers/error-normalisation/blob/0f9b3c3eb33f63113232e470ea3c896a07037191/CONTRACT.md) | Error catalogue schema and normalised results |
| Mailer contract | [CONTRACT.md](https://github.com/nuxt-layers/mailer/blob/9d80688c1e32ba7c00dd432375b5fb484863655b/CONTRACT.md) | The mail port gap (synthetic-only candidate) |

## Development Tools (`nuxt-layers-test/development-tools`)

**Verified**, **normative** for tooling at `ccc1a524908adc5ac32a7ff92763343e7f67e19a85c7cd82021eede42391a2d7`.

| Entry | Document | Relied on for |
|---|---|---|
| Toolchain catalogue | [toolchain-catalogue.json](https://github.com/nuxt-layers-test/development-tools/blob/ccc1a524908adc5ac32a7ff92763343e7f67e19a85c7cd82021eede42391a2d7/toolchain-catalogue.json) | Source of `toolchain.json`, `.node-version` and `packageManager` |
| Shared repository resources | [docs/README.md](https://github.com/nuxt-layers-test/development-tools/blob/ccc1a524908adc5ac32a7ff92763343e7f67e19a85c7cd82021eede42391a2d7/docs/README.md) | Source of `CONTRIBUTING.md`, `CLAUDE.md`, `.gitignore`, `.node-version`, `.npmrc`, `.editorconfig`, `.gitattributes` and the common part of `AGENTS.md` |

## Theme Manager (`nuxt-layers/theme-manager`)

| Entry | Document | Revision | Status | Relied on for |
|---|---|---|---|---|
| Semantic Presentation Guide | [Semantic Presentation Guide](https://github.com/nuxt-layers/theme-manager/blob/master/docs/semantic-presentation-guide.md) | `master` | Unverified; normative for the default pages | Choosing and pairing colour tokens |

## Standards and specifications

| Entry | Document | Revision | Status | Relied on for |
|---|---|---|---|---|
| ASVS | [OWASP Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/) | 5.0 | Normative target | Level 2 with relevant Level 3 controls |
| NIST 800-63B | [NIST SP 800-63B-4](https://pages.nist.gov/800-63-4/sp800-63b.html) | 800-63-4 | Normative for assurance terms | AAL1/AAL2, authenticators, phishing resistance |
| NIST 800-63C | [NIST SP 800-63C-4](https://pages.nist.gov/800-63-4/sp800-63c.html) | 800-63-4 | Normative for federation assurance | Provider evidence mapping |
| WebAuthn | [Web Authentication Level 3](https://www.w3.org/TR/webauthn-3/) | Level 3 | Normative | Passkeys and user verification |
| OIDC | [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html) | 1.0 | Normative | Federated sign-in |
| OAuth 2.0 | [RFC 6749](https://www.rfc-editor.org/rfc/rfc6749) | RFC 6749 | Normative | Service token endpoint and its errors |
| OAuth security | [RFC 9700](https://www.rfc-editor.org/info/rfc9700/) | RFC 9700 | Normative | Browser OAuth flows |
| JWT client assertions | [RFC 7523](https://www.rfc-editor.org/rfc/rfc7523) | RFC 7523 | Normative | `private_key_jwt` |
| JWK thumbprint | [RFC 7638](https://www.rfc-editor.org/rfc/rfc7638) | RFC 7638 | Normative | Identifying registered keys |
| TOTP | [RFC 6238](https://www.rfc-editor.org/rfc/rfc6238) | RFC 6238 | Normative | Time-based codes |
| Requirement keywords | [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119) | RFC 2119 | Normative for `CONTRACT.md` wording | Must, should, may |
| WCAG | [Web Content Accessibility Guidelines](https://www.w3.org/TR/WCAG22/) | 2.2 | Normative | Default pages at AA |
| BCP 47 | [Language tags](https://www.rfc-editor.org/info/bcp47) | BCP 47 | Normative | Locales |
| Pwned Passwords | [Have I Been Pwned range API](https://haveibeenpwned.com/API/v3#PwnedPasswords) | v3 | Informative | The default compromised-password range service |
| Semantic versioning | [Semantic Versioning](https://semver.org/) | 2.0.0 | Informative | Versioning once releases resume |
