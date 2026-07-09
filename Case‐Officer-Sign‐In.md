# Case-Officer Sign-In — Microsoft Entra ID (EQ-257)

Internal DEFRA/HSE staff sign in to the Pesticides Future State service via **Microsoft
Entra ID** using **OIDC (authorization-code + PKCE)** — the same shared OIDC plumbing and
JWKS ID-token verification as the applicant journey.

> **Protocol decision.** Case-officer sign-in is **OIDC** (authorization-code + PKCE),
> agreed with the architect and team on 2026-07-07 as the Defra standard for new
> applications per the CCoE workforce-identity guardrail pattern.

> External applicants use a separate journey — see **[[Applicant Sign-In]]**.

## Shared authentication model (applies to both journeys)

- Both populations converge on **one shared session** (`@hapi/yar`), tagged with a `provider` field so guards, views and sign-out are IdP-agnostic.
- **Authentication ≠ authorisation.** Role → scope is resolved downstream by `get-permissions`; it is **not** trusted from the raw IdP token.
- Guards: `requireAuth` (→ neutral chooser), `requireApplicant`, `requireCaseOfficer`. A non-entitled authenticated user gets **404** on protected pages (no information disclosure).
- **Modes:** `mock` (default; local identities, no credentials) and `live` (real IdP).

## OIDC — we are the relying party (RP)

```mermaid
sequenceDiagram
    autonumber
    actor U as Case officer
    participant App as Frontend (Hapi, RP)
    participant Entra as Microsoft Entra ID
    U->>App: GET /auth/entra/sign-in
    App->>Entra: 302 /authorize (PKCE S256, state, nonce)
    U->>Entra: authenticate (Entra Conditional Access / MFA)
    Entra-->>App: form_post /auth/entra/callback (code, state)
    App->>Entra: POST /token (code + PKCE verifier)
    Entra-->>App: id_token (+ access token)
    App->>App: verifyIdToken (JWKS) → map claims → applyProfile
    App-->>U: 302 /admin/applications
```

## Security

- **ID-token verification (fail-closed)** via the shared `verifyIdToken`: **RS256** signature against the tenant **JWKS** (token must name its `kid`; no "use the only key" fallback), algorithm allow-list (blocks `alg:none`), and **unconditional** `iss` / `aud` / `nonce` checks; `exp` required, `nbf` / `iat` within a 60s skew.
- Errors: **401** = token/verification failure · **422** = incomplete/invalid config.
- **Role enforcement:** `case_officer` is granted **only when the ID token's `roles` claim carries the app role** (`hasCaseOfficerRole`); otherwise the user cannot pass the `/admin/*` guard.
- Identity is taken from the **ID token only** (the access token is an opaque bearer credential).
- MFA / assurance is applied by **Entra Conditional Access** at the tenant level (this is workforce identity — distinct from the applicant single-factor decision).

## Claims → profile

`oid | sub` → subject, `email | preferred_username` → email, app **`roles`** → roles.
Role is set to **case_officer only when the app role is present**; the IdP otherwise yields
an authenticated user with no case-officer entitlement.

## Configuration (`auth.entra`)

| Env var                                         | Purpose                                                                  |
| ----------------------------------------------- | ------------------------------------------------------------------------ |
| `ENTRA_AUTH_MODE`                               | `mock` (default) / `live`                                                |
| `ENTRA_TENANT_ID`                               | tenant (directory) id — OIDC endpoints derived from the tenant authority |
| `ENTRA_CLIENT_ID`                               | app registration (client) id                                             |
| `ENTRA_CLIENT_SECRET`                           | confidential-client secret — **CDP Secrets only, never committed**       |
| `ENTRA_PUBLIC_BASE_URL` / `ENTRA_REDIRECT_PATH` | build the redirect URI (`…/auth/entra/callback`)                         |
| `ENTRA_SIGN_OUT_REDIRECT_URL`                   | post-logout redirect                                                     |
| `ENTRA_CASE_OFFICER_ROLE_VALUE`                 | app-role value that grants `case_officer` (default `case_officer`)       |

## Running locally (mock)

No credentials needed (`ENTRA_AUTH_MODE=mock`, the default).
**Start → callback → `/admin/applications`** as a mock case officer.

## Testing

Vitest + v8 coverage: Entra config, start/complete flows, claim→profile mapping with role
enforcement, ID-token verification (signature, `kid`, alg, iss/aud/nonce, exp/nbf/iat),
routes and the mock journey. **SonarCloud** gate enforced on new code.

## Code map

| Area                                         | Path                             |
| -------------------------------------------- | -------------------------------- |
| Entra OIDC client / routes                   | `src/server/auth/entra/`         |
| Shared OIDC plumbing + ID-token verification | `src/server/auth/oidc-common.js` |
| Session, guards, `applyProfile`              | `src/server/auth/session.js`     |
| Config (`auth.entra`)                        | `src/config/config.js`           |

## Status & open items

- OIDC Entra client + JWKS `verifyIdToken` built and shared with the applicant path.
- **App registration onboarding in progress** (PPP-Future-State, DefraDev non-prod): register the OIDC **Web** redirect URI `…/auth/entra/callback` (the currently-registered redirect URI points to a different, unused path), and define + assign the **`case_officer` App role**.
- Secret stored in **CDP Secrets** (not code); rotate before production.

## References

- Ticket **EQ-257**. Design notes: `docs/auth/AUTH-ARCHITECTURE.md`.
