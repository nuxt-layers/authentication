# Authentication Contract

> **Summary:** the complete public contract of `@nuxt-layers/authentication`: what a host installs and supplies, every operation, endpoint, type, event, error and screen it may rely on, and the behaviour a conforming implementation or test double must show. A consumer needs no other document (ADR-0012 §6, see [RESOURCES.md](RESOURCES.md)).

## Status

| | |
|---|---|
| **Lifecycle** | **Target contract.** This document specifies intended behaviour; it is not evidence of implementation, release or verification |
| **Artefact** | `authentication`: Foundation IAM capability, Nuxt capability layer with a framework-independent typed core |
| **Package** | `@nuxt-layers/authentication` |
| **Contract** | `Authentication`, version `2.0.0-target` |
| **Implemented** | Contract version `1`, on `master` (`capability.json`). Version 2 is not implemented |
| **Released** | No. Package version `0.0.0` |
| **Verified** | Version 2 is not verified |
| **Discovery interfaces** | `credential-management`, `session-management`, `authentication-assertion`, `reauthentication`, `credential-recovery`, `authentication-policy`, `sign-in-challenges`, `admission-reservation`, `federated-authentication`, `service-authentication`, `guest-authentication`, `emergency-authentication`, `security-events`, `evidence-relay`, `notification-dispatch`, `authentication-lifecycle`, `authentication-reporting`, `authentication-health`, `authentication-errors`, `authentication-http`, `authentication-presentation`, `help-resources`, `internationalisation-resources` |
| **Governing design** | The approved Authentication conceptual design and the decisions listed in [RESOURCES.md](RESOURCES.md) |

### Version 1 compared with this contract

Anything not named in the second or third column is available on `master` as stated. Code against this contract; use a test double (§13), never a permissive stub, for what is missing.

| Area | Differs in version 1 | Not yet available |
|---|---|---|
| Install (§1) | Composes with `provide*` calls (§3.2) | `composeAuthentication`, `./core`, `./testing`, `AUTHENTICATION_PERMISSIONS`, `AUTHENTICATION_ERROR_CATALOGUE` |
| Settings (§2) | `password.minLength` accepts 8–64 without the MFA condition and `maxLength` up to 256; `compromisedCheck` is `hibp-range`, not `range`; no AAL2 cap on session lifetimes; `reauthentication.maxAgeSeconds` accepts up to 3 600; `breakGlass.enrolmentTokenMinutes` up to 1 440; a remembered device raises assurance to `aal2`; policy is bare settings; challenge lifetimes are the defaults and fixed; the relying party is the base URL's host | `previousSecrets`, `allowedOrigins`, `relyingPartyId`, `session.maxConcurrent`, `challenge.*`, `guest.*`, `rotationOverlapMinutes`, the second `retention.*` row, scoped policy, policy snapshots and activation |
| Host passes (§3) | Identity is optional (without it the engine mints account identifiers and every account is `allowed`) and has `reserve({ invitationToken }) → { principalId }`, `confirm(principalId)`, `standing(principalId)`; clock is optional `{ now(): Date }` with no assurance check; mail is `send(message)`, best effort, without a receipt; service credentials ask `mayManage({ principal, serviceIdentityId })`; legal holds are `covers({ kind: 'person', id })`; events go to a best-effort sink | `access`, `guestSources`, `diagnostics`, `serviceIdentities` |
| Functions (§4.1–§4.14) | `service` principals are admitted by default; `GET /verify-email?token=` verifies; `GET /sessions` is unpaged; `revokeAuthenticationSessions` is server-only and returns a number; `deleteAuthenticationAccount` returns no disposal receipt; maintenance is `runAuthenticationMaintenance` only; `session-limit-reached` is never returned | `POST /email/verify`, identifier change, governed recovery, session-limit resolution, `revokeAllSessions`, `listAuthenticators`, admission reservations, provider logout, credential rotation, policy operations, guest operations, CSV export, restrictions, operation status, relay, reconciliation, security summary, health |
| Data, errors and events (§4.15–§4.18) | Service assurance is `aal2`; the error body is `{ code, messageKey }`; events are `AuthenticationEvent` (with `client.ipAddress` and `client.userAgent`) delivered after commit | The new assertion fields; `procedure-required`, `session-limit-reached`, `conflict`, `replay-rejected`, `time-untrusted`, `authority-unavailable`, `evidence-unavailable`, `policy-unavailable`, `outcome-unknown`; the event envelope, outbox, diagnostics, tasks; the events `identifier-changed` onwards in §4.17.2 |
| Permissions (§5) | Only `identity.service-identities:manage` applies | The five `authentication.*` permissions |
| Screens (§6) | Verification happens on the API `GET` | `verifyEmail`, `guest`, `serviceCredentials`, `operations` and `policy` pages; `i18n/` and `help/` resources |

Words follow RFC 2119 meaning: **must** is mandatory, **should** is recommended, **may** is optional. Times are ISO 8601 UTC strings with `Z`; expiry instants are exclusive. Identifiers are opaque strings of at most 128 characters; never parse them.

## 1. Install

```json
"@nuxt-layers/authentication": "github:nuxt-layers/authentication#master"
```

```ts
// nuxt.config.ts
export default defineNuxtConfig({ extends: ['@nuxt-layers/authentication'] })
```

```ts
// server/plugins/authentication.ts
import pg from 'pg'

export default defineNitroPlugin(() => {
  composeAuthentication({
    database: { pool: new pg.Pool({ connectionString: process.env.AUTHENTICATION_DATABASE_URL }) },
    mail: hostMail,               // send({ to, template, data })
    identity: getIdentityProvisioning(),              // Identity's published provisioning interface
    serviceIdentities: getIdentityServiceIdentities(), // only for service identities
    clock: { assurance: hostTimeAssurance },
  })
})
```

- **One call.** `composeAuthentication` registers the ports, migrations, endpoints, tasks and relay. The whole capability-specific wiring, including adapters, must stay within **50 lines** (ADR-0012). An IAM suite composition may make this call on the host's behalf.
- **Package entry points:**

| Entry point | Holds |
|---|---|
| `.` | The Nuxt layer: endpoints, auto-imported server functions, client composables, route middleware and optional presentation |
| `./contracts` | Types, constants and pure helpers of this contract. Imports only `zod` |
| `./capability` | `capability.json`, the implemented capability manifest |
| `./presentation` | Message catalogue, `authenticationClasses` and presentation types |
| `./tailwind.css` | Tailwind source paths for the default pages |
| `./core` | Framework-independent typed core: `createAuthentication(options)` and the operations of §4 |
| `./testing` | Contract-conformant test doubles, refused outside test configuration (§13) |

Every other path, including the private engine, `server/internal` and `server/database`, is private and may change without notice.

- **Runtime:** hosts need Node.js 22 or later and Nuxt `^4.5.0` (peer dependency). The package runs no install scripts.
- **Lockfile:** commit it, install with `--frozen-lockfile` and refresh it when this repository's `master` advances (ADR-0008).
- **Non-Nuxt consumers:** call `createAuthentication(options)` from `./core` with the same options as `composeAuthentication`; it returns the typed operations, `tasks` and `relay`, and mounts no HTTP.
- **Peers, not parents:** compose Authentication beside Identity, Authorisation, UI and Theme Manager. It neither extends them nor is extended by them.

### 1.1 Responsibilities and exclusions

Authentication proves who controls an application's sign-in credentials, whether that proof is sufficient and current, and whether it remains valid. It publishes that fact as an **authentication assertion** and decides nothing about business permissions.

| Authentication owns | Others own |
|---|---|
| Sign-in identifiers (email addresses used to sign in, recover and receive security notices) | Principal identities, standing, groups, tenants, memberships, reservations and emergency designation: **Identity** |
| Passwords, TOTP, backup codes, passkeys, provider links, service credentials, guest proofs and emergency enrolment | Permissions, grants and resource decisions: **Authorisation** |
| Challenges, recovery, sessions, assurance, revocation and admission reservations | Names, pictures and every other descriptive attribute: **Profile** |
| Authentication policy enforcement and abuse controls | Civil identity, age and eligibility evidence: **Verification** |
| Its security events, diagnostics and storage | Guest eligibility: the guest source (for example **Attendance**); external accounts: the identity provider |

Authentication is **tenant-agnostic**. Accounts and credentials belong to an installation-scoped principal. A service credential or guest grant also carries its owning tenant and group, which Authentication records but never uses to grant access. Successful authentication never implies a permission, a membership, a verified civil identity or a profile attribute, and matching email addresses never link accounts.

## 2. Settings

### 2.1 Installation settings

| Runtime config | Environment variable | Default | Effect |
|---|---|---|---|
| `authentication.secret` | `NUXT_AUTHENTICATION_SECRET` | none: **required** | Current key for cookie signing and keyed digests. At least 32 random bytes from the installation's secret management |
| `authentication.previousSecrets` | `NUXT_AUTHENTICATION_PREVIOUS_SECRETS` | empty | Comma-separated retired keys, accepted for verification only during a bounded rotation |
| `authentication.baseUrl` | `NUXT_AUTHENTICATION_BASE_URL` | none: **required** | External origin for links, origin checks and the WebAuthn relying party. `https` except on loopback |
| `authentication.allowedOrigins` | `NUXT_AUTHENTICATION_ALLOWED_ORIGINS` | the base URL's origin | Additional exact origins accepted for browser mutations |
| `authentication.relyingPartyId` | `NUXT_AUTHENTICATION_RELYING_PARTY_ID` | the base URL's host | WebAuthn relying-party ID; must be a registrable suffix of the base URL's host |
| `authentication.trustProxy` | `NUXT_AUTHENTICATION_TRUST_PROXY` | `false` | Read the client address from `X-Forwarded-For`. Only behind a proxy that overwrites it |
| `authentication.providers.<id>.*` | `NUXT_AUTHENTICATION_PROVIDERS_<ID>_CLIENT_ID`, `_CLIENT_SECRET`; `microsoft` also `_TENANT_ID`; `oidc` also `_DISCOVERY_URL`, optional `_NAME` | unset: off | Enables `google`, `microsoft`, `github`, `facebook` or a generic `oidc` provider. At most 20 providers |
| `public.authentication.routes.*` | `NUXT_PUBLIC_AUTHENTICATION_ROUTES_*` | §6 | Paths used in redirects and email links |
| `public.authentication.locale` | `NUXT_PUBLIC_AUTHENTICATION_LOCALE` | `en-GB` | Default locale of pages and mail |
| `public.authentication.appName` | `NUXT_PUBLIC_AUTHENTICATION_APP_NAME` | the base URL's host | Name shown by authenticator apps and passkey prompts |
| `authentication.presentation` (`nuxt.config.ts`) | none | `true` | `false` registers no pages, components or presentation auto-imports |
| `authentication.pages.enabled` / `.paths` (`nuxt.config.ts`) | none | `true` / §6 | Turn the pages off or move them; paths must be absolute and unique |

Secrets are never policy values, never public runtime config and never logged.

### 2.2 Authentication policy

The policy is validated as a whole at composition and at every activation. Unknown keys, out-of-range values or an inconsistent combination refuse the revision: at start-up the composition fails; at activation the last valid revision stays in force. Defaults are secure; loosening one needs a documented risk treatment (`riskTreatment` references, §2.3).

| Setting | Default | Bounds and rules |
|---|---|---|
| `password.minLength` | 15 | 15–64; 8–14 only while `mfa` is `required` |
| `password.maxLength` | 128 | 64–128 and ≥ `minLength` |
| `password.compromisedCheck` | `range` | `range` (k-anonymous range query; never the whole password or hash) or `disabled` with a risk treatment |
| `mfa` / `emailVerification` | `required` / `required` | or `optional`, within the governing risk floor |
| `session.idleTimeoutSeconds` | 3 600 | 300 – `absoluteLifetimeSeconds`; at most 3 600 at AAL2 unless an approved profile allows more |
| `session.absoluteLifetimeSeconds` | 86 400 | 900 – 2 592 000; at most 86 400 at AAL2 unless an approved profile allows more |
| `session.maxConcurrent` | 10 | 1–50 per principal |
| `reauthentication.maxAgeSeconds` | 900 | 60–900 |
| `signInThrottle.maxFailedAttempts` / `maxFailedAttemptsPerClient` | 5 / 50 | 3–100 / 10–10 000 |
| `signInThrottle.windowSeconds` / `lockoutSeconds` | 900 / 900 | 60–86 400 each |
| `challenge.lifetimeSeconds` | `{ mfa: 300, passkey: 300, recovery: 900, emailVerification: 86 400, guest: 900 }` | each 60 – its default; never extended after issue |
| `challenge.maxAttempts` | 5 | 1–5 |
| `rememberedDevice.days` | 0 (off) | 0–30; opt-in risk signal, never an independent factor (§4.15.1) |
| `guest.maxLifetimeSeconds` | 3 600 | 60–86 400; never beyond the eligibility's expiry. Guest mode is off until a guest source is named |
| `serviceCredentials.credentialDays` / `tokenMinutes` | 90 / 15 | 1–365 / 5–60; above the default needs a risk treatment |
| `serviceCredentials.rotationOverlapMinutes` | 0 | 0–60; never after compromise |
| `breakGlass.enrolmentTokenMinutes` | 60 | 5–60 |
| `retention.sessionDays` / `recoveryDays` / `tokenDays` | 90 / 365 / 30 | 30–365 / 30–730 / 1–365; shorter than the default needs a risk treatment |
| `retention.challengeMetadataDays` / `throttleHours` / `operationReceiptDays` / `securityEventDays` | 30 / 24 / 30 / 365 | 1–90 / 24–720 / 1–90 / 30–730 |
| `retention.riskTreatment`, `serviceCredentials.riskTreatment` | `null` | Required when a value is looser than its default |

**Scoped policy.** Installation defaults may be tightened, never loosened, for a tenant, application, group or resource. Where several apply, Authentication combines them: the intersection of allowed methods, the highest assurance, the shortest expiry and recency, and the strictest limit. If the combination leaves no permitted method, the affected operation is refused with `policy-unavailable`. Personal choices never weaken policy.

### 2.3 Policy revisions

```ts
interface AuthenticationPolicySnapshot {
  revision: string                 // opaque, from Configuration or the host
  scope: AuthenticationPolicyScope // { kind: 'installation' } | { kind: 'tenant' | 'group' | 'application' | 'resource', id: string }
  settings: AuthenticationPolicyInput
  provenance: { source: string, approvedAt: string, approvalRef: string | null }
  riskTreatments: readonly string[] // references to documented risk treatments
}
```

| How a revision arrives | Behaviour |
|---|---|
| `policy` composition option, or `provideAuthenticationPolicy(settings)` | Installation snapshot validated at start-up; invalid stops composition |
| `activateAuthenticationPolicy(context, snapshot, expectedRevision)` (§4.9) | Validates, then atomically replaces the effective revision; active sessions are re-evaluated at their next use |

## 3. Host passes

### 3.1 Composition options

```ts
interface AuthenticationCompositionOptions {
  database: { pool: PgPoolLike, schema?: string }      // required
  identity: AuthenticationIdentityPort                  // required
  serviceIdentities?: AuthenticationServiceIdentityPort // absent: credential management is refused
  clock: AuthenticationClockPort                        // required (now() defaults to the system clock)
  mail?: AuthenticationMailPort                         // required while any email mode is enabled
  access?: AuthenticationAccessPort                     // absent: protected management is refused
  legalHolds?: AuthenticationLegalHoldPort              // absent: hold-relevant disposal is refused
  policy?: AuthenticationPolicySnapshot                 // absent: the defaults of §2.2
  guestSources?: readonly string[]                      // trusted source names; absent: guest mode off
  diagnostics?: AuthenticationDiagnosticsPort           // absent: diagnostics go to the Nitro logger
}

interface AuthenticationComposition {
  tasks: readonly { name: AuthenticationTaskName, every: string, run(signal: AbortSignal): Promise<AuthenticationTaskResult> }[]
  relay(input: AuthenticationRelayInput): Promise<AuthenticationRelayResult>
  readiness(): Promise<AuthenticationReadiness>
}
```

Start-up validates every supplied port's shape (`TypeError` on a malformed one) and the policy. A missing **required** port fails the composition with `AuthenticationCompositionError(port)`. There is no in-memory, file or permissive fallback for any port.

| Option | Shape | Required | Without it |
|---|---|---|---|
| `database` | A `pg`-compatible pool: `query(text, values?)`, `connect()`, `end()`; `schema` is a lower-case identifier, `authentication` by default | Yes | Composition fails |
| `identity` | §3.3 | Yes | Composition fails |
| `clock` | `{ now?(): Date, assurance(): Promise<AuthenticationTimeAssurance> }` (§3.5) | Yes | Composition fails |
| `mail` | `send({ to, template, data }) → Promise<AuthenticationMailReceipt>` (§3.6) | While `emailVerification` is `required`, or password reset or guest delivery is enabled | Affected modes are refused at start-up |
| `serviceIdentities` | §3.4 | No | Credential listing, issue, rotation and revocation answer `forbidden` |
| `access` | `decide(caller, action, resource) → Promise<{ allowed: boolean, reason: string }>` (§3.7) | No | Every operation marked **H** in §4, except service credential operations, answers `forbidden` |
| `legalHolds` | `restriction({ subject, recordClass }) → Promise<{ held: boolean, holdRef: string \| null, observedAt: string }>` | No | Retention keeps every hold-relevant record (recovery facts, security events) |
| `policy` | §2.3 | No | Defaults |
| `guestSources` | Names of the trusted sources that may supply eligibility (§3.8), for example `['attendance']` | No | Guest operations answer `unavailable`; no guest grant is accepted |
| `diagnostics` | `{ record(diagnostic: AuthenticationDiagnostic): void }` | No | Nitro logger |
| Events | Not a port: the host drains the outbox with `relay()` (§4.17) | — | Events wait in the outbox |
| Scheduled work | Not a port: the host runs `tasks` with its one scheduler (§4.18) | — | Expiry and revocation stay enforced; retention and reconciliation wait |

### 3.2 Transitional `provide*` composition

Until `composeAuthentication` replaces them, hosts call, from one Nitro plugin: `provideAuthenticationDatabase`, `provideAuthenticationMailer`, and optionally `provideAuthenticationEventSink`, `provideAuthenticationPolicy`, `provideAuthenticationIdentity`, `provideAuthenticationClock`, `provideAuthenticationLegalHolds` and `provideAuthenticationServiceGovernance`, then `void migrateAuthenticationDatabase()`. Their port shapes are those exported by `./contracts` today. They remain available, unchanged, for one compatible migration period after `composeAuthentication` is implemented (§12).

### 3.3 Identity port

The port is a structural subset of the `IdentityProvisioning` interface in Identity's published contract, so a host passes the result of `getIdentityProvisioning()` without an adapter. Extra fields Identity returns are ignored. Authentication calls it as an independently authenticated workload; it must never call Authentication, Authorisation or caller resolution.

```ts
interface AuthenticationIdentityPort {
  reserve(input: {
    requestId: string               // lower-case UUIDv7; the same request returns the same identity
    kind: 'person'
    invitationToken?: string        // sign-up through an invitation; Identity resolves the tenant
    correlationId: string           // lower-case UUID
  }): Promise<{ identityId: string, state: 'pending', expiresAt: string }>

  confirm(input: { identityId: string, correlationId: string }): Promise<{ identityId: string, state: 'active' }> // idempotent

  signInStatus(identityId: string): Promise<AuthenticationStandingFact | null> // strong read, never cached
}

interface AuthenticationStandingFact {
  identityId: string
  kind: 'person' | 'service' | 'break-glass'
  signIn: 'allowed' | 'resume-only' | 'cancel-closure-only' | 'verification-only' | 'refused'
  passkeyOnly: boolean
}
```

| Rule | Behaviour |
|---|---|
| Every account identifier | is the `identityId` from `reserve` (a UUIDv7) and is published as `principalId`; Authentication never mints a principal |
| Registration | confirms only after the required proof completes; until then the account cannot sign in |
| Unconfirmed reservation | Identity closes it after its pending period (24 hours by default) and publishes `identity.provisioning-expired`; the host relays that event to `discardAuthenticationAccount`. Identity publishes no cancellation operation |
| Service and emergency identities | are created by Identity, never by `reserve`; a `break-glass` identity is a `person` principal with `passkeyOnly` |
| Standing (`signIn`) | read at every sign-in and every protected resolution; never cached across requests |
| `refused`, or `null` | ends the principal's sessions and tokens and refuses sign-in, reading as `invalid-credentials` to the claimant |
| `passkeyOnly` | admits only passkey proof |
| Restricted standings | admit a session whose `standing` field carries the restriction; only routes that pass it in `allowStandings` accept it |
| Port failure, timeout (5 s) or malformed answer | the affected operation fails closed with `authority-unavailable` |

### 3.4 Service identity port

A structural subset of Identity's published `getIdentityServiceIdentities()`, so a host passes that result directly. Identity owns the permission and the decision.

```ts
interface AuthenticationServiceIdentityPort {
  mayManageCredentials(input: { subject: AuthenticationIdentitySubject, identityId: string, correlationId: string }): Promise<boolean>
  get(input: { subject: AuthenticationIdentitySubject, identityId: string, correlationId: string }):
    Promise<{ identityId: string, owningGroupId: string, tenantId: string, state: string }>
}
interface AuthenticationIdentitySubject {
  principalId: string
  authenticatedAt: string
  assurance: { level: 'aal1' | 'aal2', phishingResistant: boolean }
}
```

The subject is built from the caller's verified person assertion. `owningGroupId` and `tenantId` are read with `get` when a credential is issued and recorded with it; they grant nothing. A `false` answer is `forbidden`; a throw, timeout or malformed answer is `authority-unavailable`.

### 3.5 Clock port

```ts
interface AuthenticationClockPort {
  now?(): Date                                     // defaults to the system clock (ADR-0012)
  assurance(): Promise<AuthenticationTimeAssurance>
}
interface AuthenticationTimeAssurance {
  state: 'trusted' | 'degraded' | 'untrusted'
  observedAt: string          // when the evidence was produced
  uncertaintyMs: number       // bounded uncertainty of now()
  source: string              // safe identifier of the evidence source
}
```

`now()` returns a `Date`; a host using the Clock library converts its reading (Clock never claims its own readings are verified). The host's `assurance()` supplies the separate quality evidence. On the Docker Desktop development environment it maps Infrastructure's `utc-assurance` record: `trusted` only when the record passes its schema, identity, revision and expiry checks with `state: 'synchronised'` and `trusted: true`; `degraded` or `holdover` map to `degraded`; anything else, including an expired record, to `untrusted`. `observedAt` is copied and `uncertaintyMs` is `uncertaintyMilliseconds`.

Security decisions (sign-in, challenge consumption, session resolution, expiry, token issue) require evidence with `state: 'trusted'`, observed within the last 60 seconds and `uncertaintyMs` ≤ 2 000. Otherwise they fail with `time-untrusted` (HTTP 503). Authentication reads the evidence at most once per request. A backward clock step never restores an expired or revoked record. Elapsed-time budgets use monotonic time.

### 3.6 Mail port

```ts
interface AuthenticationMailPort {
  send(request: {
    to: string                                    // the verified sign-in destination
    template: 'authentication.email-verification' | 'authentication.password-reset'
            | 'authentication.identifier-change-confirmation' | 'authentication.identifier-change-notice'
            | 'authentication.security-notice' | 'authentication.guest-challenge'
    data: {
      deliveryId: string                          // stable across retries of one message; use as the idempotency key
      locale: string                              // BCP 47
      actionUrl: string | null                    // carries one-time proof only in its fragment
      expiresAt: string | null
      eventType: AuthenticationEventType | null   // for security notices
      maskedIdentifier: string | null
    }
  }): Promise<{ receiptId: string, state: 'accepted' | 'rejected' }>
}
```

Authentication first commits a protected dispatch intent, then calls `send`. `accepted` means the transport took the request, not that it was delivered. A rejection, failure or timeout leaves the intent pending for bounded retry (§4.18) and never changes the user-visible response, which is uniform for anonymous requests. Passkey sign-in and existing sessions never depend on mail. Mailer's published candidate accepts synthetic mail only and has no `send` operation of this shape: the host's adapter supplies the sender, subject and rendered content and passes `deliveryId` and `expiresAt` to it. `actionUrl` is a secret: an adapter must protect it as one.

### 3.7 Access port

```ts
interface AuthenticationAccessPort {
  decide(
    caller: { tenantId: string | null, subjectId: string, assurance: AuthenticationAssurance, principal: AuthenticatedPrincipal },
    action: AuthenticationPermission,
    resource: { kind: 'installation' | 'tenant' | 'group' | 'principal', id: string, owningGroupId?: string },
  ): Promise<{ allowed: boolean, reason: string }>
}
```

Authentication passes its own, already verified assertion; the decision must not resolve the caller again. A throw, timeout or ambiguous answer is a denial (`authority-unavailable` when it threw, otherwise `forbidden`).

Authorisation publishes `authorise({ subject, permission, resource })` rather than `decide`. The host's adapter (normally the IAM composition's) takes `subject` from `caller.principal` (`principalId`, `kind`, `authenticatedAt`, `assurance`), passes `action` as `permission`, and describes the resource with a `type` equal to the permission's resource part and an `owningGroupId`: the platform group for installation-wide subjects.

### 3.8 Guest sources

A guest source owns invitation and participation facts. It supplies eligibility with its request for a challenge and withdraws it (§4.10); Authentication never calls the source (ADR-0023).

```ts
interface AuthenticationGuestEligibility {
  eligibilityRef: string
  sourceRevision: string
  sourceSequence: number                   // positive integer; increases with every change
  installationId: string
  tenantId: string
  owningGroupId: string
  purpose: string
  resourceRef: string
  permittedOperations: readonly string[]   // at most 20 source-defined references
  expiresAt: string
}
```

A guest source must:

- act only as the workload of a name listed in `guestSources`;
- **check its own current eligibility on every guest operation**, and never treat a guest session as sufficient authority by itself;
- accept guest permission only on its own operations;
- record a withdrawal in the same commit as its own change and repeat `revokeGuestGrant` until it returns a receipt.

A source that omits the current-eligibility check is not acceptable for guest mode.

A Booking session is eligible only where the registered source independently establishes Booking-specific authority for the exact source-owned resource, permitted operation references, purpose, installation, tenant, group and expiry. An Attendance claim is not a Booking grant. Never infer eligibility from a contact address, unnamed party, reservation intent or another resource. Authentication neither derives domain eligibility nor grants domain permissions. Under ADR-0023 the source supplies sequenced eligibility and withdrawals, checks current eligibility on every protected operation and never requires Authentication to call back into it. Existing guest-source contracts based on the earlier read-back shape require reconciliation; no interoperability is claimed.

## 4. Client and server functions

### 4.1 Calling conventions

**Typed operations** (from `./core` and, in a Nuxt host, auto-imported server functions) take a trusted context first:

```ts
interface AuthenticationRequestContext {
  installationId: string
  correlationId: string
  requestId: string | null              // required for mutations; idempotency key within actor and operation
  origin: string | null                 // verified request origin; null for server-only callers
  client: { address: string | null, userAgent: string | null }
  credential: { kind: 'session-cookie' | 'bearer' | 'none', value: string | null } // never from a request body
}
```

In a Nuxt host, functions that take an `H3Event` derive this context from the request. Context never comes from an untrusted body.

**Results.** Operations resolve to their documented output or throw `AuthenticationError` (§4.16). Mutations that may complete later return a receipt:

```ts
interface AuthenticationReceipt {
  receiptId: string
  outcome: 'committed' | 'accepted' | 'pending' | 'partial' | 'rejected' | 'failed' | 'unknown'
  effectiveAt: string | null
  statusRef: string | null      // for accepted/pending: poll GET /operations/:id
}
```

`committed` means the stated effect is confirmed, never that mail was delivered or a permission exists. `unknown` means the commit could not be confirmed; reconcile with the receipt, never replay blindly. A repeated `requestId` with the same input returns the original receipt without repeating a secret; with different input it fails with `conflict`.

**Access classes** used below:

| Class | Caller must present |
|---|---|
| **P** | Nothing: public and non-enumerating |
| **C** | A purpose-bound challenge (cookie, body token or fragment proof) |
| **S** | Their own current session at the policy's required level (restricted standings only where stated) |
| **F** | **S** plus proof within `reauthentication.maxAgeSeconds` at the required level or higher, bound to this action |
| **H** | Fresh AAL2 phishing-resistant proof (≤ 900 s) plus an allowing decision for the named permission: `access.decide`, or for service credentials the service identity port |
| **T** | A trusted server-side caller: no HTTP endpoint exists |

### 4.2 Principal resolution (`authentication-assertion`)

| Operation | Input → output | Class |
|---|---|---|
| `getAuthenticatedPrincipal(event)` | request credential → `AuthenticatedPrincipal \| null` | P |
| `requireAuthenticatedPrincipal(event, requirement?)` | `AuthenticationRequirement` → principal, or throws `unauthenticated`, `session-expired`, `insufficient-assurance`, `reauthentication-required`, `account-restricted` | P |
| `requiredAssuranceLevel()` | → `'aal2'` while MFA is required, else `'aal1'` | T |
| `GET /session` | → `{ principal: AuthenticatedPrincipal \| null, requiredLevel: 'aal1' \| 'aal2' }` | P |

```ts
interface AuthenticationRequirement {
  minimumLevel?: 'aal1' | 'aal2'                 // default: requiredAssuranceLevel()
  phishingResistant?: boolean                    // default false
  maxAuthenticationAgeSeconds?: number           // freshness of the latest proof
  allowStandings?: readonly ('resume-only' | 'cancel-closure-only' | 'verification-only')[]
  allowKinds?: readonly ('person' | 'service' | 'guest')[]   // default ['person']
}
```

Resolution happens once per request and is never cached across requests. It reads the session, assurance, revocation epoch, Identity standing (or the guest grant) and effective policy. A bearer token is judged alone, never together with a cookie.

### 4.3 Registration, sign-in and recovery (`sign-in-challenges`, `credential-recovery`)

| Operation | HTTP | Class | Input → output |
|---|---|---|---|
| `getPublicPolicy` | `GET /policy` | P | → `AuthenticationPublicPolicy` |
| `signUp` | `POST /sign-up` | P | `{ email, password, invitationToken? }` → `202 { status: 'accepted' }`, identical whether or not the address is in use |
| `verifyEmail` | `POST /email/verify` | C | `{ token }` → `{ status: 'verified' }` |
| `requestIdentifierChange` | `POST /identifier/change` | F | `{ email }` → `{ status: 'accepted' }` |
| `confirmIdentifierChange` | `POST /identifier/confirm` | C | `{ token }` → receipt; notifies the old address, revokes sessions relying on it |
| `signIn` | `POST /sign-in` | P | `{ email, password }` → `{ status: 'signed-in' }` \| `{ status: 'second-factor-required', methods: ['totp', 'backup-code'] }` \| `{ status: 'session-limit-reached' }`; sets the session or ceremony cookie |
| `verifySecondFactor` | `POST /mfa/verify` | C | `{ method: 'totp' \| 'backup-code', code, rememberDevice? }` → `{ status: 'signed-in' }` |
| `passkeyAuthenticationOptions` | `POST /passkeys/authentication-options` | P/C/S | no body → WebAuthn `PublicKeyCredentialRequestOptionsJSON` (user verification required) |
| `authenticatePasskey` | `POST /passkeys/authentication` | P/C/S | `{ response }` (WebAuthn assertion JSON) → `{ status: 'signed-in' }`; on an existing session this is a step-up |
| `requestPasswordReset` | `POST /password/forgot` | P | `{ email }` → `202 { status: 'accepted' }` (uniform) |
| `resetPassword` | `POST /password/reset` | C | `{ token, password }` → `{ status: 'password-reset' }`; records the recovery first, then revokes all sessions |
| `beginGovernedRecovery` / `completeGovernedRecovery` | none | T | target principal, procedure evidence → restricted recovery receipt / receipt |
| `resolveSessionLimit` | `POST /sessions/limit/resolve` | C | `{ revoke: string[] (≤ 50), cancel?: boolean }` → `{ principal }` \| receipt |
| `signOut` | `POST /sign-out` | S or anonymous | → `{ status: 'signed-out' }`; clears cookies; idempotent |

Anonymous responses for sign-up, sign-in, recovery and identifier checks are uniform in status, body and bounded timing for unknown, occupied, suspended and unverified identifiers.

### 4.4 Factors and step-up (`credential-management`, `reauthentication`)

| Operation | HTTP | Class | Input → output |
|---|---|---|---|
| `getMfaStatus` | `GET /mfa` | S (also partial) | → `{ requiredLevel, totp: { enabled }, backupCodes: { remaining }, passkeys: { id, name, createdAt }[] }` |
| `enrolTotp` | `POST /mfa/totp/enrol` | F, or S below the required level during initial enrolment | `{ password? }` (required when the account has one) → `{ totpUri, backupCodes: string[10] }`, shown once |
| `confirmTotp` | `POST /mfa/totp/confirm` | F/S as above | `{ code }` (six digits) → `{ status: 'totp-enabled' }`; the session is rotated and raised to `aal2` |
| `disableTotp` | `POST /mfa/totp/disable` | F | `{ password? }` → `{ status: 'totp-disabled' }`; refused if it would leave no permitted method |
| `regenerateBackupCodes` | `POST /mfa/backup-codes` | F | `{ password? }` → `{ backupCodes: string[10] }`, shown once |
| `passkeyRegistrationOptions` / `registerPasskey` | `POST /passkeys/registration-options`, `/passkeys/registration` | F, or S during initial enrolment | no body / `{ response, name? }` (name ≤ 64 characters) → `PublicKeyCredentialCreationOptionsJSON` / `{ status: 'passkey-registered' }` |
| `removePasskey` | `DELETE /passkeys/:id` | F | → `204`; refused if last permitted method |
| `listAuthenticators` | `GET /authenticators` | S | `{ cursor?, limit? }` → `AuthenticationPage<{ id, kind, label, createdAt, lastUsedAt }>` |
| `changePassword` | `POST /password/change` | F | `{ currentPassword, newPassword }` → `{ status: 'password-changed' }`; current session rotated, others revoked |
| `reauthenticate` | `POST /reauthenticate` | S | `{ method: 'password', password }` \| `{ method: 'totp', code }` → `{ status: 'reauthenticated' }` with refreshed `authenticatedAt`; a passkey step-up uses `POST /passkeys/authentication` |

Limits: one active password and one TOTP seed; up to 10 passkeys; 10 single-use backup codes per generation (`credential-limit-reached` beyond).

### 4.5 Sessions (`session-management`)

| Operation | HTTP | Class | Input → output |
|---|---|---|---|
| `listSessions` | `GET /sessions` | S or session-limit C | `?cursor=&limit=` → `AuthenticationPage<AuthenticationSessionSummary>` |
| `revokeSession` | `DELETE /sessions/:id` | S | → `204` (also when already ended) |
| `revokeOtherSessions` | `POST /sessions/revoke-others` | S | → `{ status: 'revoked' }` |
| `revokeAllSessions` | `POST /sessions/revoke-all` | F | `{ reason }` → receipt |
| `revokeAuthenticationSessions` | `POST /principals/:id/sessions/revoke` and server | T, or H: `authentication.sessions:revoke` | `principalId`, `reason` → `{ revoked: number, receipt }` |

### 4.6 Admission reservations (`admission-reservation`)

For high or critical effects, the IAM composition reserves admission in the order Identity, Authentication, Authorisation, resource owner.

```ts
reserveAuthenticationAdmission(context, input: {
  principal: AuthenticatedPrincipal, purpose: string, resourceRef: string, requestDigest: string,
  requirement: AuthenticationRequirement, expiresInMs?: number      // at most 5 000
}): Promise<{ reservationId: string, expiresAt: string, revisions: { epoch: number, identity: string | null, policy: string } }>
completeAuthenticationAdmission(context, input: { reservationId: string, outcome: 'committed' | 'aborted' }): Promise<AuthenticationReceipt>
releaseAuthenticationAdmission(context, input: { reservationId: string }): Promise<void>
```

A reservation is single-use, non-transferable and never renewed. Revocation blocks new reservations at once and becomes effective only after admitted reservations complete, abort or expire; until then revocation receipts report `pending`. Stale, fabricated, consumed or expired reservations fail with `replay-rejected` or `conflict`. Class T.

### 4.7 Federation (`federated-authentication`)

| Operation | HTTP | Class | Input → output |
|---|---|---|---|
| `listProviders` | `GET /federation/providers` | P | → `{ providers: { id, name }[] }` |
| `startProvider` | `GET /federation/:provider/start?redirect=` | P | → `302` to the provider (PKCE, state, nonce) |
| `completeProvider` | `GET /federation/callback/:provider` | C | provider response → `302` to the page with outcome `signed-in`, `cancelled`, `link-required`, `link-failed` or `failed` |
| `listLinkedAccounts` | `GET /federation/accounts` | S | → `{ accounts: { provider, linkedAt }[] }` |
| `linkProvider` | `POST /federation/:provider/link` | F | `{ redirect? }` (safe same-origin path) → `{ url }` to open |
| `unlinkProvider` | `DELETE /federation/:provider` | F | → `204`; refused if last permitted method |
| `providerLogout` | `POST /federation/:provider/logout-callback` | verified provider | signed logout token → receipt |

Links are made only from a fresh local session by explicit action, keyed by issuer and subject; provider email never links or creates a link. A new account is created from a provider only for a provider-verified email, through the identity port. Provider access and refresh tokens are discarded. A provider's own MFA does not raise assurance. Provider outage never affects native sign-in.

### 4.8 Service authentication (`service-authentication`)

| Operation | HTTP | Class | Input → output |
|---|---|---|---|
| `listServiceCredentials` | `GET /service-identities/:id/credentials` | S plus `identity.service-identities:manage` on the owning group (§3.4) | → `{ credentials: AuthenticationServiceCredential[] }` |
| `issueServiceCredential` | `POST /service-identities/:id/credentials` | H: `identity.service-identities:manage` | `{ kind: 'secret' }` \| `{ kind: 'public-key', publicKey: JWK }` (ES256 or EdDSA public key) → `201 AuthenticationIssuedServiceCredential`; the secret appears once |
| `rotateServiceCredential` | `POST /service-identities/:id/credentials/:credentialId/rotate` | H: `identity.service-identities:manage` | `{ overlapMinutes? }` → new credential once, old one retiring |
| `revokeServiceCredential` | `DELETE /service-identities/:id/credentials/:credentialId` | H: `identity.service-identities:manage` | → `204` |
| `issueServiceToken` | `POST /service-token` | client proof | `application/x-www-form-urlencoded` `grant_type=client_credentials`, client secret by HTTP Basic or `client_id` + `client_secret`, or `client_assertion_type=urn:ietf:params:oauth:client-assertion-type:jwt-bearer` + `client_assertion` (ES256 or EdDSA, audience = the token endpoint URL, single-use `jti`) → `{ access_token, token_type: 'Bearer', expires_in }` or an OAuth error |

At most two active credentials per service identity. Secrets and tokens are stored only as keyed digests. Tokens are opaque, last at most `tokenMinutes`, are checked against the credential and Identity standing on every request, are never a session, never phishing resistant and never read by Authentication's own endpoints. `/service-token` is the only state-changing endpoint exempt from the origin check and answers `invalid_client` for every failed client authentication.

### 4.9 Policy (`authentication-policy`)

| Operation | HTTP | Class | Input → output |
|---|---|---|---|
| `getEffectivePolicy` | `GET /policy/effective?scope=` | H: `authentication.policy:read` | → `{ revision, scope, settings, provenance }` |
| `prepareAuthenticationPolicyChange` | `POST /policy/changes/validate` | H: `authentication.policy:manage` | `{ scope, changes, expectedRevision }` → `{ valid, problems, candidate }`; commits nothing |
| `activateAuthenticationPolicy` | none | T (Configuration's verified delivery) | `snapshot`, `expectedRevision` → receipt |

### 4.10 Guest authentication (`guest-authentication`)

| Operation | HTTP | Class | Input → output |
|---|---|---|---|
| `issueGuestChallenge` | none | T (guest source's trusted workload) | `{ source, eligibility: AuthenticationGuestEligibility, deliveryTarget }` → receipt; stores the grant and mails a one-time proof |
| `redeemGuestChallenge` | `POST /guest/redeem` | C | `{ token }` → `{ principal }` of kind `guest` |
| `revokeGuestGrant` | none | T | `{ source, eligibilityRef, sourceSequence, reason }` → receipt |
| `linkGuestAccount` | none | T, with fresh proof of both claims | `{ guestId, principalId, sourceApprovalRef }` → receipt; revokes the guest grant |

A guest session proves possession of the challenge only: never a person, an Identity principal or a permission. It cannot sign in generally, recover, select a tenant or obtain service access. Its expiry never exceeds the eligibility's or `guest.maxLifetimeSeconds`.

- Redemption and every guest resolution are judged against the stored grant. A grant that is revoked, expired or superseded ends the session and refuses use.
- A grant is identified by source and `eligibilityRef`. A higher `sourceSequence` supersedes it and ends sessions from the earlier one. The same sequence with the same facts is a repeat; with different facts, or a lower sequence, it fails with `conflict`.
- `revokeGuestGrant` blocks use at once and records its sequence, even for a reference not yet seen. A later supply with that sequence or a lower one fails with `conflict`, so a delayed request cannot restore access. The record is kept until the grant's expiry and for at least 86 400 seconds.
- An `installationId` other than this installation's, or an expiry in the past, is refused.

### 4.11 Emergency access (`emergency-authentication`, ADR-0007)

| Operation | HTTP | Class | Input → output |
|---|---|---|---|
| `provisionAuthenticationBreakGlass` | none | T, independent approval | `{ identityId, address, correlationId }` → `{ enrolmentToken, expiresAt }` |
| `rotateAuthenticationBreakGlass` | none | T | `{ identityId, correlationId }` → `{ enrolmentToken, expiresAt }`; removes passkeys and sessions |
| `breakGlassEnrolmentOptions` / `enrolBreakGlass` | `POST /break-glass/enrolment-options`, `/break-glass/enrolment` | C (token in body) | `{ token }` / `{ token, response }` → options / receipt |

Emergency accounts are passkey-only: no password, TOTP, provider link or ordinary recovery (`account-restricted`). Hand the token to the operator only as `<base URL><routes.breakGlassEnrol>#<token>` over a trusted channel; never log it. Call `rotateAuthenticationBreakGlass` on Identity's emergency-use fact; reuse is blocked until rotation completes.

### 4.12 Lifecycle, rights and retention (`authentication-lifecycle`)

All class T unless stated.

| Operation | Input → output |
|---|---|
| `migrateAuthenticationDatabase()` | → applies pending owner migrations under an advisory lock in one transaction |
| `discardAuthenticationAccount(principalId)` | removes an account whose identifier was never verified (Identity's provisioning expiry) |
| `deleteAuthenticationAccount(principalId)` | removes credentials, sessions and identifier (or a service identity's credentials and tokens) on Identity's closure; returns a disposal receipt with `held` record classes |
| `getAuthenticationCredentialRecovery(principalId)` | → `{ principalId, recoveredAt, method: 'password-reset' \| 'backup-code' } \| null` |
| `listAuthenticationCredentialRecoveries({ after?, limit? })` | → `{ items, next }`; `limit` default 100, maximum 1 000 |
| `exportAuthenticationData({ principalId, correlationId })` | → versioned JSON export or `null`; never a hash, secret, code, key, token or IP address |
| `exportAuthenticationData({ principalId, correlationId, format: 'csv' })` | → CSV of the same projection, formula-injection safe |
| `applyAuthenticationRestriction(context, { principalId, holdRef, recordClasses, action: 'restrict' \| 'release' })` | → receipt; H: `authentication.data:manage` or T |
| `runAuthenticationMaintenance({ limit? })` | → `{ retention, serviceCredentials: { expired, expiring } }` |
| `getOperationStatus` — `GET /operations/:id` | originating actor, or H: `authentication.operations:read` → receipt |

### 4.13 Evidence, reporting and health (`evidence-relay`, `authentication-reporting`, `authentication-health`)

| Operation | HTTP | Class | Input → output |
|---|---|---|---|
| `relay` | none | T | §4.17 |
| `reconcileAuthenticationEvidence` | none | T | `{ eventIds }` → `{ missing, acknowledged }` |
| `getAuthenticationSecuritySummary` | `GET /security-summary` | H: `authentication.operations:read` | `{ from, to, kinds?, reasons? }` → bounded aggregates with `watermark` and `coverage`; counts below 5 suppressed in shared reports; JSON or CSV |
| `readiness` / `getHealth` | `GET /health` | trusted operator | → `{ status: 'ready' \| 'degraded' \| 'unavailable', modes, dependencies: { name, state }[] }`; no secrets or endpoints |

### 4.14 Client composables and middleware (Nuxt)

- **`useAuthentication()`** returns `principal`, `isAuthenticated`, `ready`, `refresh()`, `requiredLevel`, `needsSecondFactor`, and actions that resolve to `AuthenticationResult<T> = { ok: true, data: T } | { ok: false, code: AuthenticationErrorCode }`: `signUp`, `signIn`, `verifySecondFactor`, `signInWithPasskey`, `signInWithProvider`, `reauthenticate`, `signOut`, `requestPasswordReset`, `resetPassword`, `changePassword`, `mfaStatus`, `enrolTotp`, `confirmTotp`, `disableTotp`, `regenerateBackupCodes`, `registerPasskey`, `removePasskey`, `listSessions`, `revokeSession`, `revokeOtherSessions`, `federationProviders`, `linkedAccounts`, `linkProvider`, `unlinkProvider`, `breakGlassEnrolmentOptions`, `enrolBreakGlass`, `enrolBreakGlassPasskey`., `verifyEmail`, `requestIdentifierChange`, `confirmIdentifierChange`, `listAuthenticators`, `resolveSessionLimit`, `revokeAllSessions`, `redeemGuest`. Each action maps to the endpoint of the same name above and never throws for a contract error.
- **`useAuthenticationPublicPolicy()`** returns the public policy (§4.3).
- **`safeRedirectPath(candidate, fallback)`** from `./contracts` accepts only same-origin absolute paths.
- **Route middleware:** `authenticated` sends anonymous visitors to sign-in and sessions below the required level to MFA; `guest` sends signed-in visitors on; `authentication-signed-in` admits any session, even below the required level. Middleware is a convenience, never a security boundary.

### 4.15 Data contracts

All types are exported from `./contracts`.

#### 4.15.1 The authentication assertion

```ts
interface AuthenticatedPrincipal {
  principalId: string                 // Identity's opaque ID; for a guest, the pseudonymous guestId
  kind: 'person' | 'service' | 'guest'
  sessionId: string                   // opaque session or token ID; never the bearer handle
  installationId: string
  authenticatedAt: string             // latest primary or step-up proof
  primaryAuthenticatedAt: string
  phishingResistantAt: string | null  // latest verified phishing-resistant proof
  expiresAt: string                   // the earlier of idle and absolute deadline, or token/grant expiry
  assurance: AuthenticationAssurance
  standing: 'allowed' | 'resume-only' | 'cancel-closure-only' | 'verification-only'
  revisions: { epoch: number, identity: string | null, policy: string }   // identity is null: Identity publishes no standing revision
  service?: { owningGroupId: string, tenantId: string, credentialId: string, audience: string }
  guest?: {
    source: string, eligibilityRef: string, tenantId: string, owningGroupId: string,
    purpose: string, resourceRef: string, permittedOperations: readonly string[]
  }
}

interface AuthenticationAssurance {
  level: 'aal1' | 'aal2' | null       // null for service and guest
  methods: readonly AuthenticationMethod[]
  phishingResistant: boolean
}

type AuthenticationMethod =
  | 'password' | 'totp' | 'backup-code' | 'passkey' | 'federated'
  | 'remembered-device' | 'client-secret' | 'client-assertion' | 'guest-challenge'
```

| Proof | `level` | `phishingResistant` |
|---|---|---|
| Password, or a provider alone | `aal1` | No |
| Password or provider, plus TOTP or a backup code | `aal2` | No |
| A user-verified passkey, alone or after another method | `aal2` | Yes |
| Password plus a remembered device | `aal1` (risk signal only) | No |
| A backup code or email proof alone | never above `aal1` | No |
| Service secret or signed client assertion | `null` | No, never |
| Guest challenge | `null` | No |

A host must never substitute a human assurance level for null. Authorisation v5 CallerAssertion accepts null for service and guest assertions with independently verified service credential, audience and context; Identity's human subject remains unchanged and Authentication resolves service standing using its published service-identities port (§3.4). Configuration's proposed additive qualified workload effective-settings facet accepts null service assurance without widening human administration. Use these owner-specific contracts only after acceptance. Guest eligibility alone is never a service identity or a permission.

AAL3 is never claimed. The assertion holds no tenant, group, role, permission or profile attribute. Never store or display the email address as an identifier; use `principalId`.

#### 4.15.2 Other public types

```ts
interface AuthenticationSessionSummary {
  sessionId: string, current: boolean, createdAt: string, lastActiveAt: string, expiresAt: string,
  clientDescription: string | null            // coarse user-agent summary, never an IP address
}
interface AuthenticationPublicPolicy {
  password: { minLength: number, maxLength: number }
  mfa: 'required' | 'optional'
  emailVerification: 'required' | 'optional'
  rememberedDevice: { days: number }
  methods: readonly ('password' | 'passkey' | 'federated')[]
  providers: readonly { id: string, name: string }[]
}
interface AuthenticationServiceCredential {
  credentialId: string, identityId: string, kind: 'secret' | 'public-key',
  keyThumbprint: string | null,                   // RFC 7638 thumbprint for public keys
  createdAt: string, expiresAt: string, lastUsedAt: string | null
}
interface AuthenticationIssuedServiceCredential {
  credential: AuthenticationServiceCredential
  clientSecret: string | null                     // returned once, only for kind 'secret'
}
interface AuthenticationPage<T> { items: readonly T[], next: string | null, observedAt: string } // cursor bound to scope and filter
```

Constants: `AUTHENTICATION_ERROR_CODES`, `AUTHENTICATION_ERROR_STATUS`, `AUTHENTICATION_EVENT_TYPES`, `AUTHENTICATION_RECOVERY_METHODS`, `AUTHENTICATION_SERVICE_CREDENTIAL_KINDS`, `AUTHENTICATION_SERVICE_CREDENTIALS_ACTIVE_MAX` (2), `AUTHENTICATION_SERVICE_CREDENTIAL_WARNING_DAYS` (14), `AUTHENTICATION_STANDINGS`, `AUTHENTICATION_RETENTION_BOUNDS`, `AUTHENTICATION_PERMISSIONS`, `AUTHENTICATION_ERROR_CATALOGUE`. Pagination: `limit` 50 by default, at most 200, unless stated; an invalid or foreign cursor is `validation-failed`.

#### 4.15.3 Input bounds

| Input | Bound |
|---|---|
| Request body | 64 KiB; WebAuthn bodies 128 KiB |
| Email address | 254 octets; trimmed; domain canonicalised (IDNA); compared case-insensitively; no provider alias stripping; display spelling kept separately |
| Password | `password.minLength`–`maxLength` Unicode code points; spaces and paste allowed; no composition rules |
| Label | 128 characters |
| Unknown JSON fields | refused (`validation-failed`) |

### 4.16 Errors

Failures carry a stable code. HTTP errors have the body below and `Cache-Control: no-store`.

`AUTHENTICATION_ERROR_CATALOGUE` is Authentication's source catalogue in Error Normalisation's published schema 1 (`source: 'authentication'`): one definition per code with `inputCode` = `code`, `code` = `authentication.<code>`, `messageKey`, `retry` (`conditional` unless repeating is known safe) and the `category` for its HTTP status (400 `invalid`, 401 `unauthenticated`, 403 `forbidden`, 409 `conflict`, 429 `throttled`, 503 `unavailable`). The error body's `category` and `outcome` are what `normaliseError` returns for it.

```ts
interface AuthenticationErrorBody {
  code: AuthenticationErrorCode                        // stable suffix
  messageKey: `authentication.error.${AuthenticationErrorCode}`
  sourceCode: `authentication.${AuthenticationErrorCode}` // normalised source code
  category: 'invalid' | 'unauthenticated' | 'forbidden' | 'conflict' | 'throttled' | 'unavailable' | 'internal'
  outcome: 'rejected' | 'not_committed' | 'uncertain'
  retryAfterSeconds?: number                              // with 429 and 503
  correlationId: string
}
```

| HTTP | Codes | Consumer response |
|---|---|---|
| 400 | `validation-failed`, `password-rejected`, `invalid-or-expired-token` | Correct the field, or request new proof |
| 401 | `invalid-credentials`, `invalid-mfa-code`, `unauthenticated`, `session-expired`, `mfa-required`, `reauthentication-required` | Sign in, retry bounded proof or step up; never reveals account existence |
| 403 | `email-not-verified`, `insufficient-assurance`, `account-restricted`, `origin-rejected`, `forbidden` | Verify, step up or obtain authority; never bypass |
| 403 | `procedure-required` | A required independent procedure is incomplete |
| 409 | `credential-limit-reached` | Remove a method first |
| 409 | `session-limit-reached`, `conflict`, `replay-rejected` | Resolve the limit, refresh the revision, or start a new ceremony |
| 429 | `rate-limited` | Wait `retryAfterSeconds` |
| 503 | `unavailable` | Retry after readiness |
| 503 | `time-untrusted`, `authority-unavailable`, `evidence-unavailable`, `policy-unavailable` | Retry after the named dependency recovers |
| 503 | `outcome-unknown` | Reconcile with the receipt; never replay blindly |

`POST /service-token` answers RFC 6749 errors instead: `invalid_request`, `unsupported_grant_type`, `invalid_client` (every failed client authentication) or `temporarily_unavailable`. No error carries provider text, stack traces, credentials, email addresses or resource existence. Typed operations throw `AuthenticationError` with the same fields; composition faults throw `AuthenticationCompositionError(port)`.

### 4.17 Events (`security-events`)

#### 4.17.1 Envelope

```ts
interface AuthenticationEventEnvelope {
  schemaVersion: 1
  eventId: string                      // unique; deduplication key
  type: AuthenticationEventType        // 'authentication.<name>'
  source: 'authentication'
  installationId: string
  occurredAt: string
  sequence: number                     // monotonic per subject
  subject: { kind: 'person' | 'service' | 'guest' | 'anonymous' | 'installation', id: string | null }
  actor: { kind: 'self' | 'principal' | 'service' | 'operator' | 'system' | 'anonymous', id: string | null }
  sessionId: string | null
  outcome: 'succeeded' | 'failed' | 'refused'
  reason: string | null                // coarse category, never raw proof
  method: AuthenticationMethod | null
  assurance: { level: 'aal1' | 'aal2' | null, phishingResistant: boolean } | null
  policyRevision: string | null
  correlationId: string
  causationId: string | null
  counts?: Record<string, number>      // aggregate maintenance only
  credential?: { credentialId: string, kind: string, expiresAt: string, endedHow?: string }
}
```

Never present: credentials, codes, tokens, secrets, email addresses or IP addresses.

#### 4.17.2 Vocabulary

`account-registered`, `account-deleted`, `account-locked`, `email-verified`, `signed-in`, `sign-in-failed`, `signed-out`, `session-revoked`, `reauthenticated`, `password-changed`, `password-reset-requested`, `password-reset-completed`, `credentials-recovered`, `mfa-enrolled`, `mfa-removed`, `backup-code-used`, `backup-codes-regenerated`, `federated-identity-linked`, `federated-identity-unlinked`, `break-glass-provisioned`, `break-glass-enrolled`, `break-glass-rotated`, `service-credential-issued`, `service-credential-revoked`, `service-credential-expiring`, `service-token-issued`, `retention-applied`, `identifier-changed`, `session-expired`, `passkey-enrolled`, `passkey-removed`, `federation-trust-withdrawn`, `break-glass-used`, `service-credential-rotated`, `service-credential-expired`, `service-token-revoked`, `guest-challenge-issued`, `guest-session-established`, `guest-session-revoked`, `guest-session-linked`, `policy-activated`, `policy-rejected`, `admission-refused`, `restriction-applied`, `security-notice-failed`, `recovery-reconciled`. All carry the `authentication.` prefix.

Events record an observed transition or failed attempt, never an intention.

#### 4.17.3 Delivery

| Rule | Behaviour |
|---|---|
| Capture | Each event is written to the outbox in the same transaction as its state change; if capture fails, the change does not commit and new sign-in or privileged effects are refused. Revocation and denial are never blocked by a failing downstream sink |
| `relay({ deliver, limit? })` | Reads up to `limit` (default 100, max 1 000) undelivered envelopes in sequence order, calls `deliver(envelopes) → Promise<{ eventId, receipt: string }[]>`, marks acknowledged ones delivered, returns `{ delivered, pending, oldestPendingAt }` |
| Semantics | At least once; consumers deduplicate by `eventId`, keep per-subject order by `sequence`, detect gaps and reconcile with `reconcileAuthenticationEvidence`. Never infer an active state from an event's absence; a late event never restores access |
| Recovery fact | Relay `credentials-recovered` to Identity's credential-recovery record |

#### 4.17.4 Diagnostics

`authentication.diagnostic.<suffix>`: `proof-rejected`, `throttled`, `provider-unavailable`, `store-unavailable`, `time-untrusted`, `policy-invalid`, `delivery-delayed`, `reconciliation-failed`, `migration-failed`, `evidence-capture-failed`, `integrity-violation`, `revocation-uncertain`, `maintenance-completed`, `readiness-changed`. They carry source, version, time, duration, correlation and a safe operation or dependency category; never IP, email, token, session handle, secret or stack. A logging failure never reverses an effect.

### 4.18 Scheduled work

`composeAuthentication` returns these tasks for the host's one scheduler. Correctness of expiry, replay and revocation never depends on them: every request checks deadlines itself.

| Task name | `every` | Does |
|---|---|---|
| `authentication.expire` | `1m` | Expire challenges, sessions, service credentials and guest grants |
| `authentication.deliver` | `1m` | Retry pending mail intents (backoff to 15 min; `delivery-delayed` after 15 min) |
| `authentication.reconcile` | `1m` | Reconcile Identity standing changes, pending reservations and evidence gaps |
| `authentication.retention` | `1d` | Apply retention (holds respected); warn of service credentials expiring within 14 days |

Each run processes 100 records by default (at most 1 000), holds a lease of at most 60 seconds, never overlaps itself for the same scope, resumes from its cursor after a missed run and stops new batches on `signal` abort. Result: `{ committed: Record<string, number>, pending: number, cursor: string | null }`.

## 5. Permissions

Authentication declares these permissions as `AUTHENTICATION_PERMISSIONS` (`{ name, description, risk, effect }`, exported from `./contracts`; reading permissions are `view`, the rest `change`), ready for Authorisation's catalogue, and asks `access.decide` about them. Names use Authorisation's published `resource:action` form. Self-service needs none: it is bound to the caller's own session or challenge.

| Permission | Risk | Effect |
|---|---|---|
| `authentication.policy:read` | High | Read the effective policy and provenance of a scope |
| `authentication.policy:manage` | Critical | Validate a policy change for Configuration; never commits policy |
| `authentication.sessions:revoke` | Critical | Revoke another principal's sessions in the exact authorised scope |
| `authentication.operations:read` | High | Security summaries, health and other actors' operation receipts |
| `authentication.data:manage` | Critical | Apply or release restrictions and holds; export another principal's data under a qualified rights request |
| `identity.service-identities:manage` (Identity's, asked through the service identity port) | High | List, issue, rotate and revoke the service identity's credentials on its owning group |

High permissions need AAL2; critical ones need AAL2, phishing-resistant proof within 900 seconds and an exact, non-wildcard grant. No organisational role is assumed, and group or tenant authority never extends to another person's installation-wide credentials. Every protected host operation must call `requireAuthenticatedPrincipal` (or the IAM composition's caller resolution) and pass the assertion to Authorisation.

## 6. Screens

Optional. Configure them in `nuxt.config.ts`, or switch them off with `presentation: false` (no pages or components) or `pages.enabled: false` (components only).

| Key | Default path | Audience and purpose |
|---|---|---|
| `signIn` | `/sign-in` | Anonymous: password, second factor, passkey and provider sign-in |
| `signUp` | `/sign-up` | Eligible applicant: create an account |
| `verifyEmail` | `/verify-email` | Confirm an address from the emailed link (POST on confirmation) |
| `forgotPassword` / `resetPassword` | `/forgot-password` / `/reset-password` | Request and complete a reset |
| `mfa` | `/mfa` | Enrol a second factor or step up; no general navigation while partial |
| `security` | `/account/security` | Own password, authenticators, backup codes, passkeys, providers and sessions |
| `breakGlassEnrol` | `/break-glass/enrol` | One-time passkey enrolment from the fragment token |
| `guest` | `/guest/access` | Guest challenge redemption and its state |
| `serviceCredentials` | `/authentication/service-credentials/:id` | Scoped credential management |
| `operations` | `/authentication/operations` | Security summary, backlog and readiness |
| `policy` | `/authentication/policy` | Effective policy and the Configuration change entry |

`routes.afterSignIn` and `routes.afterSignOut` default to `/`. Moving a page also moves its route.

**Components:** `AuthenticationSignInForm`, `AuthenticationSignUpForm`, `AuthenticationForgotPasswordForm`, `AuthenticationResetPasswordForm`, `AuthenticationMfaPanel`, `AuthenticationTotpEnrolment`, `AuthenticationBackupCodes`, `AuthenticationReauthenticate`, `AuthenticationSecuritySettings`, `AuthenticationBreakGlassEnrolment`, `AuthenticationProviderButtons`, `AuthenticationField`, `AuthenticationAlert`. None renders page chrome.

**`AuthenticationReauthenticate`** is embeddable. Its optional property `requirement: AuthenticationRequirement` (§4) states the proof needed; without it, recent proof at the policy's required level. It emits `completed`, without payload, only after the rotated session satisfies the requirement, and `cancelled` when the person abandons it. It performs no other navigation and keeps no draft of the calling action.

**Styling:** only the `SemanticPresentationTheme` vocabulary, provided by Theme Manager. Without it the pages work unstyled; with it, add the sources after Theme Manager's:

```css
@import "@nuxt-layers/theme-manager/presentation.css";
@import "@nuxt-layers/authentication/tailwind.css";
```

The host's theme must keep these pairings at WCAG AA in light and dark mode: `pen-muted-default` and `pen-error-default` on `fill-base-default` (4.5:1); `edge-error-default` on `fill-input-default` and `edge-base-active` on `fill-base-default` (3:1). Correct a theme in its Theme Definition, never through Theme Manager's private `--ui-*` variables.

**Messages:** keys `authentication.*`; error keys `authentication.error.<code>`. Override or add locales in `app.config.ts` under `authentication.messages['<locale>']['<key>']`; resolution is host override, then the locale, then en-GB, then the key with a visible diagnostic. The en-GB catalogue is `AUTHENTICATION_MESSAGES_EN_GB` from `./presentation`, and it also ships as `i18n/en-GB/` and native help under `help/en-GB/` with contexts `authentication.sign-in`, `.registration`, `.verification`, `.recovery`, `.mfa`, `.passkeys`, `.sessions`, `.provider-links`, `.guest`, `.service-credentials`, `.emergency`, `.policy`, `.operations`, `.privacy` and `.integration`.

**Logo:** served at `/authentication-logo.png`. Beside the visible text "Authentication" use `alt=""`; alone, `alt="Nuxt Layers Authentication"`.

## 7. Headless surface

Any screen, the layer's or the host's, must:

- **Not reveal accounts:** show sign-up, sign-in, recovery and identifier outcomes without revealing whether an account exists;
- **Show secrets once:** show TOTP seeds, backup codes and new service secrets once, never store them, and clear them on navigation or sign-out;
- **Send people to MFA:** send a session below the required level to enrolment or step-up, using `authentication-signed-in` for that page;
- **Confirm before changing:** require explicit confirmation and fresh proof before sensitive changes, and explain `reauthentication-required`;
- **Use safe redirects:** honour a `redirect` query only through `safeRedirectPath`;
- **Require user verification for passkeys:** run ceremonies through `useAuthentication()`; an authenticator that does not verify the user is refused;
- **Keep tokens out of URLs:** read break-glass, guest, reset and verification proofs from the URL fragment or a one-time exchange, post them in a body, and never mutate on GET;
- **Keep federation outcomes coarse:** show `cancelled`, `link-required`, `link-failed` or `failed`, nothing more specific;
- **Render every state:** loading, empty, denied, pending, success, expired, stale and unavailable; keep safe input after a recoverable failure but clear proofs;
- **Stay accessible:** WCAG 2.2 AA in light and dark mode, password-manager and paste support, no puzzles or transcription where a permitted alternative exists.

## 8. You will hit this

- **MFA is required by default.** A password sign-in is `aal1`, so `requireAuthenticatedPrincipal` refuses it until a second factor. Pass `{ minimumLevel: 'aal1' }` only where intended.
- **Identifiers:** store `principalId`, never an email address. Identifiers are opaque; do not parse them.
- **Domains:** passkeys need a registrable domain, not an IP address.
- **Provider callbacks:** register `<base URL>/api/authentication/federation/callback/<id>` with each provider. Facebook identities can only be linked.
- **Sensitive actions** (password change, TOTP removal, backup-code regeneration, passkey removal, provider link or unlink, identifier change) answer `reauthentication-required` after `reauthentication.maxAgeSeconds`.
- **Critical permissions** need phishing-resistant proof: a passkey within 15 minutes.
- **Service tokens** are bearer tokens for the host's own routes, never sessions; they never satisfy a human assurance requirement.
- **Proxies:** set `NUXT_AUTHENTICATION_TRUST_PROXY=true` only behind a proxy that overwrites `X-Forwarded-For`; otherwise all clients share one throttle.
- **Server-side rendering:** a host's own calls to `/api/authentication` during SSR must use `useRequestFetch()` so the session cookie is forwarded.
- **Database role:** connect as a role that owns only the `authentication` schema; never expose that schema through a hosted provider's data API, and never run a hosted provider's own authentication service alongside.

  ```sql
  create role authentication_app login password '<generated secret>';
  create schema if not exists authentication authorization authentication_app;
  revoke all on schema public from authentication_app;
  ```

- **Compromised-password check:** the default `range` check sends five characters of a SHA-1 prefix to the configured range service; treat that service as a classified third party, or disable it with a risk treatment.
- **Your own adapters:** the host tests its database, mail, Identity, access and relay wiring and its route protection; Authentication's tests cannot prove them.

## 9. Behaviour

### 9.1 Lifecycles

| Record | States and transitions |
|---|---|
| Session | `pending` (partial sign-in) → `active` → (step-up, rotation) → `signed-out` \| `revoked` \| `expired`. Terminal states are final; restart, restore and policy rollback never revive one. Rotation on sign-in, step-up and privilege change invalidates the old handle; a retry with a stale handle never yields a second session |
| Challenge | `issued` → `verified` → `consumed` \| `cancelled` \| `expired`; consumed at most once across all instances |
| Recovery | `requested` → `authorised` → `consumed` \| `cancelled` \| `expired`; its target never changes |
| Account | `pending` (reserved, unverified) → `active` ⇄ `restricted` → `closed` |
| Authenticator | `pending` → `active` → `revoked` \| `compromised` \| `expired` |
| Service credential | `active` → `retiring` (rotation overlap) → `revoked` \| `expired` |
| Guest grant | `pending` → `active` → `revoked` \| `expired` \| `linked` |
| Emergency enrolment | `issued` → `enrolled` → `rotation-required` (after use) → `issued` |

### 9.2 Revocation

| Trigger | Effect |
|---|---|
| Sign-out or selective revocation | Ends the selected session and its remembered-device trust; idempotent |
| Password change, identifier change, authenticator removal, provider unlink | Ends sessions relying on the replaced proof; the current session is rotated if still permitted. The last usable permitted method cannot be removed |
| Recovery, suspected compromise, emergency rotation | Ends all the principal's sessions and remembered trust and revokes affected authenticators; fresh enrolment and proof required |
| Identity pause, suspension, closure request or closure; service identity deleted; guest grant revoked by its source | Ends general sessions and tokens; only the standing-specific routes remain; a new sign-in is needed after restoration |
| Policy strengthened, credential expired, provider trust withdrawn | Reassessed at next use: refused, restricted to enrolment or step-up, or revoked; never extended |
| Service credential revoked or expired | Its tokens end immediately |

Local sign-out never waits for a provider; remote logout is reported separately and never promised.

### 9.3 Consistency, concurrency and idempotency

- Unique enrolment, challenge consumption with its resulting session, rotation, revocation, counters and their events commit atomically in PostgreSQL. No authentication state lives in a cache.
- Cross-owner steps (registration, recovery, withdrawal, closure) use versioned reservations, receipts and reconciliation; a partial outcome is reported as `partial`, never as success.
- A failed or uncertain write never creates proof. A timeout with an uncertain commit returns `outcome-unknown`.
- Mutations with an existing target take `expectedRevision` where stated; a stale revision is `conflict`.
- Revocation epochs and terminal states are monotonic across replicas, restarts and restores; a restore either replays current revocations or invalidates all restored sessions, tokens and challenges.
- Several instances may run against one schema; migrations serialise under an advisory lock. No sticky sessions are needed.

### 9.4 Timeouts, limits and degradation

| Condition | Behaviour |
|---|---|
| External call (Identity, access, mail, provider, compromised-password check) | 5-second timeout; affected operation fails closed |
| Whole operation | 10 seconds, excluding human interaction |
| Password hashing | Bounded queue of 100; overload answers 503 `unavailable` with `retryAfterSeconds` before expensive work; hash cost is never lowered |
| Database unavailable | `unavailable`; nothing is admitted |
| Identity unavailable | `authority-unavailable`; no sign-in, no protected resolution |
| Time untrusted | `time-untrusted` |
| Mail unavailable | Requests accepted uniformly; intents retried; passkey sign-in unaffected |
| Provider unavailable | That provider's flows fail with outcome `failed`; native sign-in unaffected |
| Compromised-password service unavailable | Password set or change refused with `unavailable`; sign-in unaffected |
| Access port absent or failing | **H** operations it decides are refused; self-service unaffected |
| Event relay target unavailable | Events wait in the outbox; revocation still takes effect |

Design target per installation: 10 000 principals, 1 000 concurrent sessions, 50 session resolutions and 10 password verifications per second on a four-vCPU, 8 GiB reference host; p95 session resolution ≤ 150 ms and native sign-in ≤ 1 s.

## 10. Security and privacy

- **Transport and cookies.** Browser mutations need an exact allowed `Origin` (or validated `Referer`), else `origin-rejected`. Cookies are first-party, `HttpOnly`, `SameSite=Lax`, `Path=/`, and `Secure` with the `__Secure-` prefix over HTTPS: `authentication.session_token` always; short-lived ceremony cookies during second factor, provider and passkey flows; `authentication.trust_device` only when enabled and chosen. No browser storage. Cookie-bearing and secret-bearing responses are `no-store`.
- **Secrets at rest.** Passwords use a maintained memory-hard adaptive hash; backup codes, service secrets and tokens are keyed digests; TOTP seeds and protected dispatch payloads are encrypted with installation-managed keys. Nothing is recoverable in plaintext.
- **Passkeys.** User verification is required; the exact relying party and origin are checked.
- **TOTP.** Six digits, 30-second steps, one adjacent step tolerated; a used step is never accepted again.
- **Abuse controls.** Throttling per installation, identifier, client and operation, with bounded escalating delay; no indefinite attacker-induced lockout; recovery has independent limits.
- **Personal data.** Authentication stores sign-in identifiers, session user-agent summaries and, for at most `retention.throttleHours`, client addresses in throttle records. It stores no name, picture or other profile attribute: an engine `name` stays `''` and `image` `null`.
- **Retention.** Defaults: completed or expired challenge secrets immediately (metadata 30 days); throttle data 24 hours; ended sessions 90 days; service token metadata 30 days; recovery facts and security events 365 days; operation receipts 30 days. Disposal of a hold-relevant record needs the legal-hold port to answer `held: false`; revocation never waits for hold checks.
- **Export.** Versioned JSON or CSV of the principal's own metadata, never secrets, verifiers, tokens, keys or IP addresses.
- **Assurance targets.** OWASP ASVS 5.0 Level 2 with relevant Level 3 controls; NIST SP 800-63B-4 terminology. No certification or blanket conformance is claimed.

## 11. Contracts consumed and provided

Provider contracts were reconciled at the revisions recorded in [RESOURCES.md](RESOURCES.md). "Open" names what still needs agreement; none of it is a licence to substitute a permissive stub.

| Counterpart | Direction and interface | Information and owner | Requirement | On failure or absence | Reconciliation |
|---|---|---|---|---|---|
| Identity | consumed: provisioning (§3.3) and service identities (§3.4) | Principal ID, standing, service identity facts: Identity | Required; service identities optional | Fail closed (`authority-unavailable`) | Agreed with Identity contract 1. Open: no reservation cancellation (the design expects unused reservations to be expired on request) and no standing revision |
| Identity | provided: `credentials-recovered` for `recordIdentityCredentialRecovery({ identityId, recoveredAt, correlationId })`; `discardAuthenticationAccount` for `identity.provisioning-expired`; `deleteAuthenticationAccount` for closure; `revokeAuthenticationSessions`; `rotateAuthenticationBreakGlass` | Recovery and credential facts: Authentication | The host or IAM composition relays; never a reverse call during resolution | Reconciled through `listAuthenticationCredentialRecoveries` | Compatible with Identity contract 1 |
| Authorisation | consumed: `authorise` through the access port (§3.7) | Decisions: Authorisation | Optional | **H** operations refused | Compatible by adapter with Authorisation contract 4 |
| Authorisation, Identity, Configuration and every protected artefact | provided: `authentication-assertion`, `reauthentication` (§4.15.1) | Assertion: Authentication | Callers pass the verified assertion on | `unavailable` | Compatible for people; Authorisation v5 accepts null assurance in the verified service assertion. Identity service standing uses §3.4; Configuration workload reads require its additive scoped effective-settings facet. Never cast to a human subject. |
| IAM Integration | composes Authentication; consumes `admission-reservation` | Reservations: Authentication | Order Identity → Authentication → Authorisation | Refuse the effect | Open: IAM Integration's contract was not reconciled |
| Clock and Infrastructure | consumed: `current-time` and time-quality evidence (§3.5) | Time: Clock; evidence: the installation | Required | `time-untrusted` | Compatible with Clock 1.3 and the development `utc-assurance` schema 1. Open: evidence for other environments |
| Configuration | the host reads effective values with `getConfiguration({ keys, visibility: 'server' })` and calls `activateAuthenticationPolicy` (§2.3) | Values and revisions: Configuration; meaning and validation: Authentication | Optional | Last valid revision stays | Compatible with Configuration contract 1 by host adapter; Configuration offers no push delivery. A host declares the `authentication.*` settings and validates them with `resolveAuthenticationPolicy` |
| Error Normalisation | consumed: `normaliseError` (§4.16) | Source catalogue: Authentication | Required | Generic safe error | Agreed with Error Normalisation 0.1.0 catalogue schema 1 |
| Cryptographic | consumed: cryptographic profiles, authenticated encryption, content digests | Algorithms: Cryptographic; keys: installation | Required | Affected operations refused | Open: its contract 1 is a target without implementation; the key facility and authority inputs Authentication's composition would pass are not yet fixed. |
| Mailer | consumed through the host's `mail` port (§3.6) | Delivery: Mailer; challenge state: Authentication | Conditional | Intents retried | Open: its contract 1 candidate is synthetic-only and differs in shape |
| Attendance (guest source) | provided: guest operations (§4.10), called by the source | Eligibility: Attendance; grant and session: Authentication | Optional | Guest mode off | Agreed in design (ADR-0023); neither side implemented. Open: how Attendance's recipient reference becomes a `deliveryTarget` |
| Integrations, external providers | consumed: provider connection and operation evidence | External accounts: providers | Optional | Provider disabled | Open: no published contract; providers are configured directly (§2.1) |
| Privacy, Legal Compliance, Profile | consumed: legal-hold restriction | Holds: their owner | Optional | Hold-relevant disposal refused | Open: the design names Privacy and Legal Compliance; Identity's published design places holds on people with Profile |
| Scheduler | runs `tasks` (§4.18) | Task handlers: Authentication | Optional | Maintenance waits | Uses the ADR-0012 shape |
| Audit, Logging, Reporting, Notifications, Observability, Message Queue | consume `relay` envelopes and diagnostics | Source facts: Authentication | Optional | Outbox holds events | Not blocking dependencies; never called during resolution |
| Theme Manager, UI | consumed by presentation: `SemanticPresentationTheme` | Theme: Theme Manager | Optional | Pages unstyled but functional; headless unaffected | In use |
| Profile | none for attributes | — | — | Authentication never reads or writes profile data | — |

There is no dependency cycle: Audit, Configuration, Logging, Notifications, Reporting and Message Queue consume assertions but are never called while one is resolved. Initialise Clock and Identity before Authentication, and Authentication before Authorisation-dependent management and consumers.

## 12. Compatibility and versioning

- Releases are suspended; hosts follow `master` (ADR-0008). The package version stays `0.0.0`.
- The contract major version changes when a public member is removed, changes meaning or shape, or narrows accepted input. Version 2 is breaking against version 1 in: the composition entry point, port shapes (§3), tightened policy bounds (§2.2), permission-based access, service and remembered-device assurance (§4.15.1), principal kinds admitted by default (§4.2), `GET /verify-email` and the event envelope (§4.17).
- During migration, version 1 functions, ports and event delivery remain available alongside version 2 until the owner approves their removal; each is then deprecated in `CHANGELOG.md` before removal.
- Additions (new optional fields, events, error codes, endpoints) are compatible. Consumers must ignore unknown fields and treat an unknown error code by its HTTP category.
- `capability.json` describes the implemented contract version, `1`, until version 2 is implemented and accepted.

## 13. Test doubles

`./testing` exports `createAuthenticationTestDouble(options)` and port fixtures. Until it is available (see Status), a consumer may write its own double. Any double must:

- **Refuse operational use:** construct only under test configuration (`NODE_ENV=test` or an explicit test flag), register no HTTP routes in a production build, and never accept real credentials;
- **Return the real shapes:** `AuthenticatedPrincipal`, receipts, pages and error bodies exactly as in §§4–6, including `assurance`, `standing`, `revisions` and `expiresAt`;
- **Model refusals:** `unauthenticated`, `session-expired`, `insufficient-assurance`, `reauthentication-required`, `account-restricted`, `forbidden`, `rate-limited`, `unavailable`, `time-untrusted` and `authority-unavailable` when scripted;
- **Model state:** sessions that expire, rotate and are revoked; single-use challenges; restricted standings; guest and service kinds with `level: null`;
- **Keep anonymous outcomes uniform** for sign-up, sign-in and recovery;
- **Grant nothing:** no permission, tenant or profile data, and no bypass flag usable outside tests.

## 14. Acceptance

The implementation conforms when independent verification shows, against real PostgreSQL 18 and conforming providers:

1. a consumer composes it from this document alone with one call and at most 50 lines, in headless and presentation modes, with no private import;
2. every operation, endpoint, error and event behaves as stated, including uniform anonymous outcomes, single consumption under concurrency and fail-closed behaviour for each absent or failing port;
3. revocation, expiry, recovery, Identity restriction and provider withdrawal take effect across replicas, restarts and restores, with no session revived;
4. negative cross-account, cross-group and cross-service tests pass across typed operations, HTTP, cursors, screens and reports, and no secret appears in URLs, logs, events or browser storage;
5. pages meet WCAG 2.2 AA in light and dark mode, keyboard and screen reader, with complete en-GB messages;
6. design targets in §9.4 are measured on the reference host.

A part of version 2 is accepted only when implemented and verified as stated here.

## Recruitment guest source binding (target compatibility 2)

Register `recruitment` as an explicit guest source, not a generic permission to issue challenges. Use the existing trusted-source `issueGuestChallenge` with `AuthenticationGuestEligibility` (§3.8) mapping Recruitment revision to sourceRevision, ownerGroupId to owningGroupId and sourceSequence unchanged. Purpose, resourceRef, installation, tenant, group, expiry and permittedOperations (maximum 20) bind the exact source-owned eligibility. For this source deliveryTarget is a qualified email address represented by `{ channel: 'email'; address: string }`; source validates the address and approves the specific one-time delivery purpose, Authentication sends through its existing mail port, never as arbitrary mail relay. No raw token returned to Recruitment. A telephone-only applicant uses signed-in or assisted intake instead; no SMS capability inferred. An eligible signed-in applicant does not need a guest grant.

Source workload authentication, current eligibility on every guest operation, sequenced withdrawal and receipt reconciliation, exact resource and operation checks, verified grant/account link and revocation all remain as defined in §§3.8 and 4.10. Do not infer authority from email possession, use guest to grant staff rights, or treat challenge receipt as authentication. Preserve all existing guest source delivery contracts and v1 compatibility; this is an additive v2 target source binding, no callback or runtime dependency on Recruitment.
