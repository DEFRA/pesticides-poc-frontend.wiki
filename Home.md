# Pesticides Future State — Frontend

The HSE/CRD Pesticides "Future State" service frontend, built on the **DEFRA CDP Node.js
Frontend Template** (Hapi) and running on the **Core Delivery Platform (CDP)**. This page
covers the framework, CDP integration and session services that both sign-in journeys build
on; the two journeys themselves are documented on their own pages (see the end).

## 1. Framework (Hapi + CDP Frontend Template)

- **Hapi** server (Node ≥24, ESM), plugin-based. A **router** plugin registers the feature plugins (auth, registration, admin, etc.).
- **Views:** Nunjucks + **GOV.UK Frontend / Design System**; static assets served from `/public`.
- **Config:** [convict](https://github.com/mozilla/node-convict), env-driven (12-factor) — see `src/config/config.js`.
- **Layout:** `src/server` (server, router, plugins, common helpers), `src/config`, `src/server/common/helpers`.

## 2. CDP integration

- Deployed as a **container** on CDP across environments (dev / test / perf-test / prod).
- **Config split:** non-secret settings via env / `cdp-app-config`; **secrets via the CDP Portal Secrets page — never committed to the repo**.
- **Secure context:** `ENABLE_SECURE_CONTEXT` loads CDP's internal CA bundle for outbound TLS (enabled in production).
- **Outbound proxy:** honoured via `HTTP_PROXY` where the platform requires it.
- **Logging:** structured **ECS JSON** in production (`LOG_FORMAT=ecs`), pretty logs locally; sensitive headers (`authorization`, `cookie`) redacted in prod.
- **Tracing:** propagates the CDP request id header (`x-cdp-request-id`).
- Health-check endpoint and graceful start/stop for the platform.

## 3. Session configuration & services

| Concern           | How                                                                                              |
| ----------------- | ------------------------------------------------------------------------------------------------ |
| Session           | **`@hapi/yar`** — one session object per user, stored server-side                                |
| Server-side store | **`@hapi/catbox`**; engine = **Redis** in production, in-memory locally (`SESSION_CACHE_ENGINE`) |
| Cache helper      | `src/server/common/helpers/session-cache/cache-engine.js`                                        |
| Redis             | host / TLS / single-instance-vs-cluster configurable; key prefix `pesticides-poc-frontend:`      |
| Cookie            | encrypted with `SESSION_COOKIE_PASSWORD` (≥32 chars, secret); `Secure` in prod; TTL 4h           |
| Cache TTL         | session cache TTL 4h                                                                             |

The authentication feature persists a **single session object** under one `yar` key, carrying
a `provider` field plus the resolved profile, role and scope.

## 4. Authentication — shared model

Two user populations authenticate through two identity providers but converge on that **one
shared session**. **Authentication (who you are) is kept separate from authorisation (what
you may do).**

- Role → scope is resolved **downstream** by `get-permissions` — never trusted from the raw IdP token.
- Guards: `requireAuth` (role-agnostic → neutral chooser), `requireApplicant`, `requireCaseOfficer`. A non-entitled authenticated user gets **404** (no information disclosure).
- **Modes:** every provider defaults to **`mock`** (local identities, no credentials) so the service runs for demos/user research; **`live`** talks to the real IdP once configured.

```mermaid
flowchart TD
    H[Home / sign-in chooser] -->|Applicant| DFLOW[Defra Customer Identity<br/>OIDC auth-code + PKCE]
    H -->|Case officer| EFLOW[Microsoft Entra ID<br/>OIDC auth-code + PKCE]
    DFLOW --> AP[applyProfile → getPermissions<br/>one shared session]
    EFLOW --> AP
    AP -->|role = applicant| REG[/register/type/]
    AP -->|role = case_officer| ADMIN[/admin/applications/]
```

## 5. The two login tiers

| Tier             | Users                                  | Identity provider                            | Page                                  |
| ---------------- | -------------------------------------- | -------------------------------------------- | ------------------------------------- |
| **Applicant**    | external (growers, agents, businesses) | Defra Customer Identity (Azure AD B2C), OIDC | **[[Applicant Sign-In]]** (EQ-256)    |
| **Case officer** | internal DEFRA/HSE staff               | Microsoft Entra ID, OIDC (auth-code + PKCE)  | **[[Case Officer Sign-In]]** (EQ-257) |

## References

- DEFRA CDP Node.js Frontend Template.
- Tickets: **EQ-256** (applicant), **EQ-257** (case officer).
- Design notes: `docs/auth/AUTH-ARCHITECTURE.md`.
