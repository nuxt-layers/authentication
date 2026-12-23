# Machine-assisted development instructions

Retrieve and apply the current accepted architecture instructions, development protocol and applicable accepted decisions and standards (entries *Architecture instructions*, *Development protocol* and the decision rows in [RESOURCES.md](RESOURCES.md)). Use the approved conceptual design and this repository's [CONTRACT.md](CONTRACT.md) to establish ownership, scope and interfaces. Consume other artefacts only through their published public contracts.

Work within the authorised scope; preserve unrelated work and report evidence, limitations and material decisions in the owning pull request. Do not execute tests or builds, merge protected branches, or change accepted architecture without explicit authorisation. Do not invent missing contracts or claim unverified functionality. Keep repository-specific instructions limited to genuine local requirements.

## Repository-specific requirements

### Purpose and boundaries

`@nuxt-layers/authentication` is the Foundation IAM capability that proves who controls sign-in credentials, at what assurance, and whether that proof is still valid. It is a Nuxt 4 capability layer: headless core, optional presentation.

- **Owns:** sign-in identifiers, passwords, TOTP, backup codes, passkeys, provider links, service credentials and tokens, guest proofs, emergency enrolment, challenges, recovery, sessions, assurance, revocation, admission reservations, authentication policy enforcement, abuse controls and its security events.
- **Never owns or stores:** principals, standing, groups, tenants or memberships (Identity); permissions or roles (Authorisation); names, pictures or any descriptive attribute (Profile: the engine's `name` stays `''` and `image` `null`). Authentication is tenant-agnostic.
- **Contract first:** `CONTRACT.md` is the authoritative public contract. It is a target contract for version 2; its opening status table alone records what version 1 on `master` differs in or lacks. A change to public behaviour, or to what is implemented, updates `CONTRACT.md` in the same pull request.
- **Test specification first:** before implementing version 2 behaviour, maintain the test specification the engineering standard requires (entry *Engineering standard*) under `docs/`, derived from the design and `CONTRACT.md`, and write contract and acceptance tests first wherever practicable.
- **Consumed contracts:** port shapes are reconciled with the provider contracts listed in `RESOURCES.md`; do not widen or reinterpret them. Open reconciliations are in `CONTRACT.md` §11.
- **Status files:** plans and progress go in [PLAN.md](PLAN.md); major changes in [CHANGELOG.md](CHANGELOG.md); storage in [STORAGE-REGISTER.md](STORAGE-REGISTER.md); controls in [docs/threat-model.md](docs/threat-model.md); maintainer detail in [docs/contracts.md](docs/contracts.md). External links appear only in `RESOURCES.md`.

### Architecture rules

- **Three parts, one-way dependencies** ([docs/architecture.md](docs/architecture.md), enforced by `tests/architecture.test.ts`): contract (`contracts/`, `shared/`: imports only `zod`), core (`server/`, `app/`: never imports presentation), presentation (`presentation/`, `modules/presentation.ts`: only the contract and `useAuthentication()` / `useAuthenticationPublicPolicy()`, never `$fetch` or `/api/`). Page text and classes belong in `./presentation`.
- **Public surface** is exactly what `CONTRACT.md` lists. `server/internal`, `server/database` and the engine are private. Maintenance and break-glass functions are server-only, never endpoints.
- **Engine.** Better Auth is private and never appears in `contracts/` or `shared/`. Its routes are never mounted; endpoints call `engine.api.*` server-side and translate errors to contract codes. When the engine rotates a session it may return the old token: read the new one from `Set-Cookie` (`sessionTokenFromCookies`) and record its methods with `recordSessionAuthentication`.
- **Engine gaps the layer closes** (keep their tests): TOTP replay (`totp_last_step`); passkey user verification (the engine passes `requireUserVerification: false`); backup codes as keyed digests; session freshness from `authenticatedAt` (engine `freshAge` is 0).
- **Access levels.** `requireAuthenticatedPrincipal` defaults to the policy's required level. Layer endpoints choose `requireAccess` (enrolment, step-up, standard, sensitive).
- **Required ports fail closed.** No implicit in-memory, file or permissive fallback store or provider.
- **Identity port:** every account identifier comes from `reserve`; standing is read at every sign-in and request, never cached; `refused` ends sessions; `passkeyOnly` admits only passkeys; refusals read as `invalid-credentials`; port failure fails closed. Keep `tests/integration/identity.test.ts`.
- **Federation:** never implicit linking; accounts only for provider-verified emails; provider tokens stripped; callback outcomes coarse. Tests use `oauth2-mock-server`.
- **Service identities** (`CONTRACT.md` §4.8): secrets and tokens only as keyed digests, secret returned once; public keys `ES256`/`EdDSA` only; at most two active credentials; tokens short-lived, opaque, checked with standing on every request, never a session, never phishing resistant, never read by the layer's own endpoints; `invalid_client` for every failed client authentication; the only endpoint exempt from the origin check; management needs a passkey within 15 minutes. Keep `tests/integration/service-identities.test.ts`.
- **Recoveries** are recorded in `credential_recovery` before they complete, failing closed, then announced as `authentication.credentials-recovered`.
- **Retention:** `runAuthenticationMaintenance` deletes past the policy's periods; a recovery record only when the legal-hold port says no hold applies. Maintenance events carry counts only.
- **No secrets, codes, tokens or email addresses** in events or logs. Defaults are secure; loosening needs a documented risk treatment.

### Presentation rules

- Style only through the `SemanticPresentationTheme` vocabulary (`authenticationClasses`), following Theme Manager's Semantic Presentation Guide (*Semantic Presentation Guide* in `RESOURCES.md`): no raw colours or Tailwind default sizes; Fill, Pen and Edge of one surface share role and state; any other pairing goes in `DELIBERATE_PAIRINGS` (`presentation/pairings.ts`, never auto-imported) and `docs/contracts.md`.
- Text comes from `presentation/messages.ts` through `useAuthenticationText()`. Keep every component in `tailwind.css` source paths.
- Never weaken an axe or contrast assertion. Fix the component's composition; a genuine palette defect is fixed in Theme Manager, never by setting its private `--ui-*` variables.
- Client calls that may run during SSR use `useRequestFetch()`.

### Development conventions

- **Toolchain:** Node.js, Corepack and pnpm versions are those in `toolchain.json`, generated from the Development Tools catalogue by its `toolchain sync` command (ADR-0013); `.node-version` and `packageManager` follow it. Never edit those values by hand. `engines.node` states what hosts need (`>=22`).
- **Installs:** never add a `prepare`, `postinstall` or other install script (Git installs would pull devDependencies into hosts). Install scripts run only for packages under `allowBuilds` in `pnpm-workspace.yaml`. Commit `pnpm-lock.yaml`; it must never record `git@github.com`. Cloud sessions that inject SSH-to-HTTPS rewrites resolve with `GIT_CONFIG_COUNT=1 GIT_CONFIG_KEY_0=core.noop GIT_CONFIG_VALUE_0=1 pnpm install`.
- **Theme Manager** follows its latest `master` as a devDependency (ADR-0008).
- **Platform-agnostic:** code and tests run alike on Windows, macOS and Linux; tests comparing paths with specifiers or routes use `toPosix` (`tests/support/paths.ts`).
- **Migrations:** never edit a released migration. After changing engine options or upgrading the engine, the drift test in `tests/database.test.ts` demands a new migration if the engine's schema changed.
- **TOTP tests:** at most the current and next time step per user without waiting; use `safeStep()` and fresh accounts.

### Verification

Prepare, but do not run without authorisation, the checks CI and the owner execute:

| Check | Command |
|---|---|
| Types and unit tests | `pnpm dev:prepare`, then `pnpm check` (`nuxt typecheck` + `vitest run`) |
| Single test file | `pnpm vitest run tests/<name>.test.ts` |
| Database and integration suites | set `AUTHENTICATION_TEST_DATABASE_URL` to an admin URL of a disposable local PostgreSQL; they skip locally without it and fail in CI |
| Composition | `pnpm build:playground` |
| End-to-end and accessibility | `pnpm test:e2e` (set `PLAYWRIGHT_CHROMIUM_EXECUTABLE` if Playwright's browser is not installed) |
| Toolchain declarations | `development-tools toolchain sync --check` and `toolchain verify` from Development Tools |

Pull requests use [.github/pull_request_template.md](.github/pull_request_template.md) and the required `Quality` check.
