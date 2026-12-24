# Changelog

All notable changes to `@nuxt-layers/authentication`, newest first. Release versions resume once the owner approves a release lifecycle (ADR-0008); until then the version is `0.0.0`.

## Unreleased

### 2026-12-24: step-up component interface (not yet implemented)

- The target contract states the property and events of `AuthenticationReauthenticate`.

### 2026-12-23: guest eligibility is supplied by its source (not yet implemented)

- Following ADR-0023, the target contract drops the guest source port. A trusted source supplies eligibility with `issueGuestChallenge` and withdraws it with `revokeGuestGrant`, which now carry a sequence. `guestSources` is a list of trusted source names.
- Behaviour change: Authentication judges guest use against the stored grant and no longer reads the source. Every guest source must check its own current eligibility on each guest operation.

### 2026-12-23: target contract reconciled with published provider contracts (not yet implemented)

- `CONTRACT.md` is a target contract, `2.0.0-target`. One opening status table now holds what version 1 differs in or lacks, in place of the per-item markers, and sections follow the required order. Section numbers changed.
- Target port shapes now match published provider contracts: Identity's provisioning interface (`reserve`, `confirm`, `signInStatus`) and service identity operations replace the shapes proposed earlier, so a host passes them without an adapter. Operation names, endpoints and error codes are unchanged.
- Target permission names use the `resource:action` form Authorisation requires, for example `authentication.policy:read`. None of them was implemented.
- Added the target `AUTHENTICATION_PERMISSIONS` and `AUTHENTICATION_ERROR_CATALOGUE` exports, a `deliveryId` for mail retries and the mapping of time-quality evidence onto the clock port.
- `AGENTS.md` requires a test specification before version 2 is implemented. `README.md`, `RESOURCES.md` and `PLAN.md` updated to match. Nothing in the implementation changed.

### 2026-12-16: contract version 2 established (not yet implemented)

- `CONTRACT.md` now specifies contract version 2, the approved target, and marks every item Implemented, Changes or Planned. The implementation still provides version 1; nothing marked Changes or Planned is available yet.
- Version 2 will break version 1 in the composition entry point (`composeAuthentication`), port shapes (Identity required, clock with time assurance, mail receipts, access decisions), several policy bounds, service and remembered-device assurance, principal kinds admitted by default, email verification by `POST` and the event envelope with an outbox relay.
- Added `AGENTS.md` (with `CLAUDE.md` importing it), `infrastructure-requirements.json` and `toolchain.json`.
- Development toolchain synchronised with the Development Tools catalogue: Node.js 26.14.0, pnpm 12.25.1, Nuxt 4.7.1 with Vue 3.5.47 and Vue Router 5.6.1, TypeScript 6.0.3, vue-tsc 3.3.14, Playwright 1.66.0 and Node.js 26 type declarations. `@nuxt/kit` follows Nuxt to `^4.7.1`. Hosts still need Node.js 22 or later.
- `CONTRIBUTING.md`, `.gitignore`, `.npmrc`, `.editorconfig` and `.gitattributes` provisioned from the shared Development Tools resources, with repository-specific additions kept.
- `README.md` and `RESOURCES.md` rewritten against the current governing architecture.
- Break-glass passkey enrolment offers and accepts only EdDSA, ES256 and RS256, the algorithms the engine's passkey sign-in verifies. On Node.js 26 the layer's newer WebAuthn library otherwise offered ML-DSA-44 first, and an emergency passkey registered with it could not sign in.

### Earlier unreleased changes

- Moved to the `nuxt-layers` organisation.
- Version reset to `0.0.0`: releases and tags are suspended (ADR-0008). The 1.0.0 entry below is history, not a supported release.
- `runAuthenticationMaintenance` deletes sign-in throttle rows, which hold client IP addresses, once their window has passed and any lockout has ended.
- Theme Manager follows its latest `master` instead of a pinned release commit, and hosts install Authentication from `master` (ADR-0008).
- Development and CI use Node.js 26.13.0 and pnpm 12.16.1 through Corepack (ADR-0013); hosts still need Node.js 22 or later. CI caches pnpm's store.
- Documents follow ADR-0010: `CONTRACT.md`, `RESOURCES.md`, `PLAN.md` (replacing `docs/roadmap.md`) and `STORAGE-REGISTER.md` at the root; `docs/composition-contract.md` is folded into `CONTRACT.md`.
- The layer ships its logo, served to hosts at `/authentication-logo.png`.
- The layer's own tests pass on Windows as well as on Linux and macOS: the paths they compare with import specifiers and routes are written with `/` on every platform (`tests/support/paths.ts`). On Windows the contract, architecture and endpoint tests used to fail, or check nothing.

## 1.0.0 (2026-10-11)

The first stable release: everything in contract version 1 ([docs/contracts.md](docs/contracts.md)).

- Email and password with breach checks, verification, reset, lockout and throttling; TOTP with replay protection and backup codes; passkeys and passwordless sign-in; step-up; federation with any OIDC provider, linked only explicitly. MFA is required by default.
- Sessions read with Identity's standing on every request; credential recoveries recorded before they complete.
- Break-glass accounts, service identities' client credentials and short-lived opaque tokens, and retention with legal holds.
- The accessible, localisable default pages.
