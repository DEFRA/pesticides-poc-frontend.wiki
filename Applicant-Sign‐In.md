External applicants (growers, agents, businesses) sign in to the Pesticides Future State
service via **Defra Customer Identity (Azure AD B2C)**, which brokers to GOV.UK One Login /
Government Gateway. Our app is the OIDC relying party.

> Internal staff use a separate journey — see **[[Case Officer Sign-In]]**.

## Shared authentication model (applies to both journeys)

- Both populations converge on **one shared session** (`@hapi/yar`), tagged with a `provider` field so guards, views and sign-out are IdP-agnostic.
- **Authentication ≠ authorisation.** Role → scope is resolved downstream by `get-permissions`; it is **not** trusted from the raw IdP token.
- Guards: `requireAuth` (→ neutral chooser), `requireApplicant`, `requireCaseOfficer`. A non-entitled authenticated user gets **404** on protected pages (no information disclosure).
- **Modes:** `mock` (default; local identities, no credentials) and `live` (real IdP).

## Flow (live)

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

## Security — ID-token verification (fail-closed)

- **RS256 signature** verified against the provider **JWKS**; the token must name its signing key (`kid`) and match — **no "use the only key" fallback**.
- Algorithm **allow-list** (RS256/384/512) blocks `alg:none`.
- **Unconditional** `iss` / `aud` / `nonce` checks (a missing expectation or missing claim fails, not passes).
- `exp` **required**; `nbf` / `iat` validated within a 60s clock-skew tolerance.
- Errors: **401** = token/verification failure · **422** = incomplete/invalid config.
- Identity is taken from the **ID token only** (access token is an opaque bearer credential).

## Claims → profile

`sub`, `contactId`, `currentRelationshipId` → organisation, `relationships` → organisations[],
`roles`, `amr` (broker used — informational, never gated on), `sessionId`. Role is fixed to
**applicant** (this IdP never mints a case officer). Claim names are config-overridable
(`DEFRA_ID_CLAIM_*`) so the mapping matches the live token without code changes.

## Onboarding decisions (Customer Identity call, 30 Jun 2026)

| Item                    | Decision                                                                                                                |
| ----------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| Authenticator assurance | **Single factor** for the MVP. CIDM requests MFA-or-not from the broker; One Login only forces MFA at account creation. |
| Auto-enrolment          | **Yes** — Applicant role auto-granted on first sign-in (no approval gate).                                              |
| Organisation picker     | **Yes** — populates `currentRelationshipId` / `relationships`.                                                          |
| Customer Sync           | **No** for now (token carries enough); decide before go-live.                                                           |
| Environments            | **dev + test → CIDM UAT**; **perf-test → stub (not CIDM)**; pre-prod/prod blank for now.                                |

## Configuration (`auth.defraId`)

| Env var                                               | Purpose                                                            |
| ----------------------------------------------------- | ------------------------------------------------------------------ |
| `DEFRA_ID_AUTH_MODE`                                  | `mock` (default) or `live`                                         |
| `DEFRA_ID_WELL_KNOWN_URL`                             | OIDC discovery document                                            |
| `DEFRA_ID_CLIENT_ID`                                  | client id (also sent as an additional scope)                       |
| `DEFRA_ID_CLIENT_SECRET`                              | confidential-client secret — **CDP Secrets only, never committed** |
| `DEFRA_ID_SERVICE_ID` / `DEFRA_ID_POLICY`             | Defra Identity authorize params (`serviceId`, `p`)                 |
| `DEFRA_ID_PUBLIC_BASE_URL` / `DEFRA_ID_REDIRECT_PATH` | build the redirect URI (`…/auth/defra-id/callback`)                |
| `DEFRA_ID_SIGN_OUT_REDIRECT_URL`                      | post-logout redirect                                               |
| `DEFRA_ID_CLAIM_*`                                    | override claim names to match the live token                       |

## Running locally (mock)

No credentials needed (`DEFRA_ID_AUTH_MODE=mock`, the default). **Start → callback →
`/register/type`** using a local mock applicant identity.

## Testing

Vitest + v8 coverage: config, start/complete flows, claim mapping, ID-token verification
(signature, `kid`, alg, `iss`/`aud`/`nonce`, `exp`/`nbf`/`iat`), guards and the mock
end-to-end journey. **SonarCloud** gate enforced on new code (≥90% coverage, 0 new issues).

## Code map

| Area                                         | Path                                 |
| -------------------------------------------- | ------------------------------------ |
| Shared OIDC plumbing + ID-token verification | `src/server/auth/oidc-common.js`     |
| Customer Identity client / routes            | `src/server/auth/defra-id/`          |
| Session, guards, `applyProfile`              | `src/server/auth/session.js`         |
| Mock identities                              | `src/server/auth/mock-identities.js` |
| Config (`auth.defraId`)                      | `src/config/config.js`               |

## Status & open items

- Verification hardening in **PR #8** (open); mock flow works end-to-end; live pending onboarding (first env CPDEV/UAT).
- Confirm with Customer Identity: `offline_access`/refresh-token expectation, exact live claim names, returning-applicant key (`sub` vs `contactId`).

## References

- Ticket **EQ-256**. Design notes: `docs/auth/AUTH-ARCHITECTURE.md` (in the repo). The detailed URL/handler + function-by-function journey is maintained as a local working note (not committed).
