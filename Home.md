# Authentication — Applicant & Case Officer

Sign-in for the Pesticides Future State service on the Defra CDP platform. Two user
populations authenticate through two identity providers but converge on **one shared
session**; **authentication** (who you are) is kept strictly separate from
**authorisation** (what you may do).

| Population | Identity provider | Protocol | Ticket | State |
| --- | --- | --- | --- | --- |
| **External applicant** | Defra Customer Identity (Azure AD B2C) | OIDC (auth-code + PKCE) | EQ-256 | Mock working; live-ready pending onboarding |
| **Internal case officer** | Microsoft Entra ID | SAML 2.0 (production) / interim OIDC | EQ-257 | SAML SP built; onboarding pending |

> **Modes:** every provider defaults to **`mock`** (local demo identities, no credentials) so the service runs for demos/user research out of the box. **`live`** talks to the real IdP once configured.

---

## 1. Architecture (shared foundation)

- A single session object (one `@hapi/yar` key) carries a `provider` field so guards, views and sign-out work regardless of which IdP authenticated the user.
- **Authorisation is resolved downstream** via `get-permissions` (role → scope + label) — it is **not** trusted from the raw IdP token.
- Route guards: `requireAuth` (role-agnostic → neutral chooser), `requireApplicant`, `requireCaseOfficer`. A non-entitled but authenticated user gets **404** on protected pages (no information disclosure).
- Post-login redirect is role-aware and blocks open redirects (`//host`, `/\host`).
- Shared OIDC plumbing (discovery, PKCE, token exchange, JWKS ID-token verification) lives in one framework-agnostic module reused by both IdP clients.

```mermaid
flowchart TD
    H[Home] -->|Applicant| DSI[/auth/defra-id/sign-in/]
    H -->|Case officer| ESI[/auth/entra/sign-in/]
    DSI --> DFLOW[Defra Customer Identity<br/>OIDC auth-code + PKCE]
    ESI --> EFLOW[Microsoft Entra ID<br/>SAML 2.0 / interim OIDC]
    DFLOW --> AP[applyProfile → getPermissions<br/>one shared session]
    EFLOW --> AP
    AP -->|role = applicant| REG[/register/type/]
    AP -->|role = case_officer| ADMIN[/admin/applications/]
```

---

## 2. Applicant sign-in — Defra Customer Identity (EQ-256)

External applicants (growers, agents, businesses) sign in via **Defra Customer Identity
(Azure AD B2C)**, which brokers to GOV.UK One Login / Government Gateway. Our app is the
OIDC relying party.

### Flow (live)

```mermaid
sequenceDiagram
    autonumber
    actor U as Applicant
    participant App as Frontend (Hapi)
    participant B2C as Customer Identity (B2C)
    U->>App: GET /auth/defra-id/start
    App->>B2C: 302 /authorize (PKCE S256, state, nonce, serviceId, policy)
    U->>B2C: authenticate + pick organisation
    B2C-->>App: form_post /auth/defra-id/callback (code, state)
    App->>B2C: POST /token (code + PKCE verifier)
    B2C-->>App: id_token, access, refresh
    App->>App: verifyIdToken (JWKS) → mapClaims → applyProfile
    App-->>U: 302 /register/type
```

### Security — ID-token verification (fail-closed)

- **RS256 signature** verified against the provider **JWKS**; the token must name its signing key (`kid`) and match — **no "use the only key" fallback**.
- Algorithm **allow-list** (RS256/384/512) blocks `alg:none`.
- **Unconditional** `iss` / `aud` / `nonce` checks (a missing expectation or missing claim fails, not passes).
- `exp` **required**; `nbf` / `iat` validated within a 60s clock-skew tolerance.
- Errors: **401** = token/verification failure · **422** = incomplete/invalid config.
- Identity is taken from the **ID token only** (the access token is an opaque bearer credential).

### Claims → profile

`sub`, `contactId`, `currentRelationshipId` → organisation, `relationships` → organisations[], `roles`, `amr` (broker used — informational, never gated on), `sessionId`. Role is fixed to **applicant** (this IdP never mints a case officer). Claim names are config-overridable (`DEFRA_ID_CLAIM_*`) so the mapping matches the live token without code changes.

### Onboarding decisions (Customer Identity call, 30 Jun 2026)

| Item | Decision |
| --- | --- |
| Authenticator assurance | **Single factor** for the MVP (farmers/rural population). CIDM requests MFA-or-not from the broker; One Login only forces MFA at account creation. |
| Auto-enrolment | **Yes** — Applicant role auto-granted on first sign-in (no approval gate). |
| Organisation picker | **Yes** — populates `currentRelationshipId` / `relationships`. |
| Customer Sync | **No** for now (token carries enough); decide before go-live. |
| Environments | **dev + test → CIDM UAT**; **perf-test → stub (not CIDM)**; pre-prod/prod blank for now. |

### Configuration (`auth.defraId`)

| Env var | Purpose |
| --- | --- |
| `DEFRA_ID_AUTH_MODE` | `mock` (default) or `live` |
| `DEFRA_ID_WELL_KNOWN_URL` | OIDC discovery document |
| `DEFRA_ID_CLIENT_ID` | client id (also sent as an additional scope) |
| `DEFRA_ID_CLIENT_SECRET` | confidential-client secret — **CDP Secrets only, never committed** |
| `DEFRA_ID_SERVICE_ID` / `DEFRA_ID_POLICY` | Defra Identity authorize params (`serviceId`, `p`) |
| `DEFRA_ID_PUBLIC_BASE_URL` / `DEFRA_ID_REDIRECT_PATH` | build the redirect URI (`…/auth/defra-id/callback`) |
| `DEFRA_ID_SIGN_OUT_REDIRECT_URL` | post-logout redirect |
| `DEFRA_ID_CLAIM_*` | override claim names to match the live token |

**Status:** verification hardening in **PR #8** (open); mock flow works end-to-end; live pending Customer Identity onboarding (first env CPDEV/UAT).

---

## 3. Case-officer sign-in — Microsoft Entra ID (EQ-257)

Internal DEFRA/HSE staff sign in via **Microsoft Entra ID**. Production direction is
**SAML 2.0 SSO** (aligned to the Defra CCoE guardrail pattern); an interim OIDC client
exists with the same JWKS hardening as EQ-256.

### SAML — we are the Service Provider (SP)

```mermaid
sequenceDiagram
    autonumber
    actor U as Case officer
    participant SP as Frontend (SP)
    participant IdP as Entra (IdP)
    U->>SP: GET /auth/entra/saml/start
    SP->>IdP: 302 AuthnRequest (HTTP-Redirect: deflate + base64)
    U->>IdP: authenticate (Entra Conditional Access / MFA)
    IdP-->>SP: POST /auth/entra/saml/acs (SAMLResponse)
    SP->>SP: validate response (fail-closed) → map attributes → applyProfile
    SP-->>U: 302 /admin/applications
```

- **Fail-closed** SAMLResponse validation via `@node-saml/node-saml` (422 on failure).
- **Role enforcement:** `case_officer` is granted **only when the assertion carries it**; otherwise the user cannot pass the `/admin/*` guard.
- Attribute mapping tolerates both friendly keys and the standard SAML claim URIs.
- **Known POC gap:** `ValidateInResponseTo` is `never` (no shared request-id store yet) — to be enabled with a catbox/Redis store before production.

### Configuration (`auth.entraSaml` / `auth.entra`)

| Env var | Purpose |
| --- | --- |
| `ENTRA_SAML_MODE` | `mock` / `live` |
| `ENTRA_SAML_IDP_ENTITY_ID` / `ENTRA_SAML_IDP_SSO_URL` / `ENTRA_SAML_IDP_CERTIFICATE` | Entra IdP metadata |
| `ENTRA_SAML_SP_ENTITY_ID` / `ENTRA_SAML_ACS_PATH` | our SP entity id + ACS path (`/auth/entra/saml/acs`) |
| `ENTRA_SAML_SIGN_OUT_REDIRECT_URL` | post-logout redirect |
| `ENTRA_*` (tenant/client/secret) | interim OIDC path; case-officer role value shared from `auth.entra` |

**Status:** SAML SP scaffold + validation + tests built on `feature/eq-257-entra-live`; PR to follow; onboarding via the CCoE Entra pattern (App Registration + Enterprise Application).

---

## 4. Running locally (mock mode)

No credentials needed — both providers default to `mock`.

- Applicant: **Start → callback → `/register/type`** using a local mock identity.
- Case officer: **Start → callback → `/admin/applications`** as a mock case officer.

## 5. Testing

- Vitest + v8 coverage. Auth suites cover config, start/complete flows, claim mapping, ID-token verification (signature, `kid`, alg, iss/aud/nonce, exp/nbf/iat), guards and the mock end-to-end journeys.
- **SonarCloud quality gate** enforced on new code (≥90% coverage, 0 new issues, complexity ≤10).

## 6. Code map

| Area | Path |
| --- | --- |
| Shared OIDC plumbing + ID-token verification | `src/server/auth/oidc-common.js` |
| Applicant (Customer Identity) client / routes | `src/server/auth/defra-id/` |
| Case officer (Entra OIDC) client / routes | `src/server/auth/entra/` |
| Case officer (Entra SAML SP) | `src/server/auth/entra-saml/` |
| Session, guards, `applyProfile` | `src/server/auth/session.js` |
| Mock identities | `src/server/auth/mock-identities.js` |
| Config (`auth.*` blocks) | `src/config/config.js` |

## 7. Open items / next steps

- Merge PR #8 (JWKS verification); follow with the `amr` and docs branches.
- Open the EQ-257 SAML PR.
- Customer Identity: complete CPDEV onboarding; confirm `offline_access`/refresh-token expectation, exact live claim names, and returning-applicant key (`sub` vs `contactId`).
- Entra SAML: enable `InResponseTo` validation with a shared store before production.

## 8. References

- Tickets: **EQ-256** (applicant), **EQ-257** (case officer).
- Design notes: `docs/auth/AUTH-ARCHITECTURE.md`; applicant journey map: `docs/auth/applicant-journey-url-handler-map.md`.
