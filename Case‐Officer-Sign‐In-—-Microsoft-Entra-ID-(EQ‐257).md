# Case-Officer Sign-In — Microsoft Entra ID (EQ-257)

Internal DEFRA/HSE staff sign in to the Pesticides Future State service via **Microsoft
Entra ID**. Production direction is **SAML 2.0 SSO** (aligned to the Defra CCoE guardrail
pattern); an interim OIDC client exists with the same ID-token hardening as the applicant
journey.

> External applicants use a separate journey — see **[[Applicant Sign-In]]**.

## Shared authentication model (applies to both journeys)

- Both populations converge on **one shared session** (`@hapi/yar`), tagged with a `provider` field so guards, views and sign-out are IdP-agnostic.
- **Authentication ≠ authorisation.** Role → scope is resolved downstream by `get-permissions`; it is **not** trusted from the raw IdP token.
- Guards: `requireAuth` (→ neutral chooser), `requireApplicant`, `requireCaseOfficer`. A non-entitled authenticated user gets **404** on protected pages (no information disclosure).
- **Modes:** `mock` (default; local identities, no credentials) and `live` (real IdP).

## SAML — we are the Service Provider (SP)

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

## Security

- **Fail-closed** SAMLResponse validation via `@node-saml/node-saml` (**422** on failure).
- **Role enforcement:** `case_officer` is granted **only when the assertion carries it**; otherwise the user cannot pass the `/admin/*` guard.
- Attribute mapping tolerates both friendly keys and the standard SAML claim URIs.
- MFA / assurance is applied by **Entra Conditional Access** at the tenant level (this is workforce identity — distinct from the applicant single-factor decision).
- **Known POC gap:** `ValidateInResponseTo` is `never` (no shared request-id store yet) — to be enabled with a catbox/Redis store before production.

## Interim OIDC path

An OIDC client (`src/server/auth/entra/`) mirrors the applicant flow (auth-code + PKCE,
`form_post`) with the same JWKS ID-token verification, used while SAML onboarding completes.
The case-officer role value is shared from `auth.entra` so both paths agree on it.

## Configuration (`auth.entraSaml` / `auth.entra`)

| Env var | Purpose |
| --- | --- |
| `ENTRA_SAML_MODE` | `mock` / `live` |
| `ENTRA_SAML_IDP_ENTITY_ID` / `ENTRA_SAML_IDP_SSO_URL` / `ENTRA_SAML_IDP_CERTIFICATE` | Entra IdP metadata |
| `ENTRA_SAML_SP_ENTITY_ID` / `ENTRA_SAML_ACS_PATH` | our SP entity id + ACS path (`/auth/entra/saml/acs`) |
| `ENTRA_SAML_SIGN_OUT_REDIRECT_URL` | post-logout redirect |
| `ENTRA_TENANT_ID` / `ENTRA_CLIENT_ID` / `ENTRA_CLIENT_SECRET` | interim OIDC path — **secrets in CDP Secrets only** |

## Running locally (mock)

No credentials needed (`ENTRA_SAML_MODE=mock` / `ENTRA_AUTH_MODE=mock`, the default).
**Start → callback → `/admin/applications`** as a mock case officer.

## Testing

Vitest + v8 coverage: SAML config, `AuthnRequest` build, response validation (fail-closed),
attribute→profile mapping with role enforcement, routes and the mock journey. **SonarCloud**
gate enforced on new code.

## Code map

| Area | Path |
| --- | --- |
| Entra SAML Service Provider | `src/server/auth/entra-saml/` |
| Entra OIDC (interim) client / routes | `src/server/auth/entra/` |
| Shared OIDC plumbing + ID-token verification | `src/server/auth/oidc-common.js` |
| Session, guards, `applyProfile` | `src/server/auth/session.js` |
| Config (`auth.entra`, `auth.entraSaml`) | `src/config/config.js` |

## Status & open items

- SAML SP scaffold + validation + tests built on `feature/eq-257-entra-live`; PR to follow.
- Onboarding via the CCoE Entra pattern (App Registration + Enterprise Application).
- Enable `InResponseTo` validation with a shared store before production.

## References

- Ticket **EQ-257**. Design notes: `docs/auth/AUTH-ARCHITECTURE.md`.
