# Microsoft Entra ID (EQ-257)

Internal DEFRA/HSE staff sign in to the Pesticides Future State service via **Microsoft
Entra ID** using **OIDC (authorization-code + PKCE)** — the same shared OIDC plumbing and
JWKS ID-token verification as the applicant journey.

> **Protocol decision.** Case-officer sign-in is **OIDC** (authorization-code + PKCE),
> agreed with the architect and team on 2026-07-07 as the Defra standard for new
> applications per the CCoE workforce-identity guardrail pattern.

> External applicants use a separate journey — see **[[Applicant Sign-In]]**.

> **Now provided by the reusable plugin.** As of the 0.16.0 line, sign-in is no
> longer implemented in this repo — it is provided by
> **[`@defra/hapi-oidc-auth`](https://github.com/DEFRA/hapi-oidc-auth)** (see its
> [wiki](https://github.com/DEFRA/hapi-oidc-auth/wiki)). The local
> `src/server/auth/` was removed and the app now registers the plugin. The
> security model, routes and claim handling below still apply — the code now lives
> in the plugin, and this repo only **wires it in** (see *Code map* and
> [[Home]] → Plugin integration).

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

These env vars feed the host `config` (`auth.entra`), which is passed to the
plugin as its `entra` register option (`config.get('auth.entra')`). The env-var
names are the host's; the plugin's own option names are documented in the
[plugin Configuration page](https://github.com/DEFRA/hapi-oidc-auth/wiki/Configuration).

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

The Entra implementation now lives in the **plugin**; this repo only wires it in.

| Area | Where it lives now |
| ---- | ------------------ |
| Entra OIDC client / routes | `@defra/hapi-oidc-auth` → `src/entra/` |
| Shared OIDC plumbing + ID-token verification | `@defra/hapi-oidc-auth` → `src/oidc-common.js` |
| Session, guards, `applyProfile` | `@defra/hapi-oidc-auth` → `src/session.js` |
| **Host wiring — plugin registration** | `src/server/plugins/router.js` (`hapiOidcAuth`, `options: { entra: config.get('auth.entra') }`) |
| **Host wiring — views** | `src/config/nunjucks/nunjucks.js` (adds plugin `viewsPath`) |
| **Host wiring — header account** | `src/config/nunjucks/context/context.js` (`buildAccount`) |
| Config (`auth.entra`) | `src/config/config.js` |

## Status & open items

- ✅ **Live-verified on CDP dev** — case officer signs in via Entra and lands on `/admin/applications`, running on the plugin build (0.16.0).
- ✅ Entra OIDC client + JWKS `verifyIdToken` now shipped by the plugin.
- **App registration onboarding** (PPP-Future-State, DefraDev non-prod): dev redirect URI `…/auth/entra/callback` registered + `case_officer` App role assigned. **Per-environment app registration still needed for test** (one app registration per app × environment).
- Secret stored in **CDP Secrets** (not code); rotate before production.

## References

- Ticket **EQ-257**.
- Plugin: [`@defra/hapi-oidc-auth`](https://github.com/DEFRA/hapi-oidc-auth) · [wiki](https://github.com/DEFRA/hapi-oidc-auth/wiki) · [The Two Journeys](https://github.com/DEFRA/hapi-oidc-auth/wiki/The-Two-Journeys) · [Host Requirements](https://github.com/DEFRA/hapi-oidc-auth/wiki/Host-Requirements)
