# ADR 0012: Neon for Postgres and authentication

| | |
|---|---|
| **Status** | Proposed |
| **Date** | 2026-12-12 |
| **Deciders** | Shreyas Vaid |
| **Supersedes** | ADR-0004 |
| **Superseded by** | — |

## Context
ADR-0004 proposed Supabase Auth and left open where Postgres and photo storage would live. Postgres is now hosted on Neon. Supabase would then be used for sign-in only, which adds a second vendor and a known risk: free Supabase projects pause after inactivity, and a paused project takes sign-in down. Neon offers managed authentication (Managed Better Auth, "Neon Auth") on the same project as the database.

Users sign in with email and Sign in with Apple (PRD FR-1). The FastAPI service must verify every request's token itself (ADR-0003). The app runs on web as well as iOS and Android (ADR-0013).

## Options considered
1. **Neon Postgres + Supabase Auth** (ADR-0004 as written): Supabase has well-tested Expo support, including native Apple sign-in. Two vendors; the free project's pause policy is a sign-in outage risk.
2. **Neon Postgres + Neon Auth**: one vendor and one dashboard; users are stored in the project's own database (`neon_auth` schema); free up to 60,000 monthly active users per project. No documented Expo or React Native guide, and only a supported subset of Better Auth plugins can be enabled.
3. **Neon Postgres + self-hosted Better Auth**: any plugin, including Better Auth's Expo plugin. Better Auth is a TypeScript library, so it needs a second server process next to the Python API.
4. **Neon Postgres + Clerk**: polished mobile SDKs; another vendor with its own pricing.

## Decision (proposed)
Option 2. Postgres 17 or newer runs on a Neon project in an AWS region close to the API host. Neon Auth issues JWTs; the FastAPI service verifies each one and maps its subject to a `users` row, as ADR-0004 described for Supabase.

Checked against Neon documentation on 2026-12-12:
- The JWKS is published at `<NEON_AUTH_BASE_URL>/.well-known/jwks.json`. Tokens are signed with EdDSA (Ed25519) only.
- `iss` and `aud` are both the **origin** of the auth URL (scheme and host), not the full URL.
- Access tokens expire after 15 minutes. The client SDK refreshes them when `getSession()` is called; the session itself is an opaque HTTP-only cookie, not a JWT.
- `sub` is the user's ID in `neon_auth.user`. Custom claims are not supported.
- Apple is a supported provider with our own Services ID, `.p8` key, Team ID and Key ID; its return URL must be HTTPS.
- Managed auth runs in AWS regions only and is unavailable on projects with IP Allow or Private Networking.

To settle before this ADR is accepted (the Phase 0 spike):
1. A web build signs in by email and calls `GET /v1/me`; FastAPI verifies the token with PyJWT, algorithm `EdDSA`, issuer and audience set to the auth URL's origin.
2. The same works from iPhone Safari, where third-party cookies are blocked: the session cookie belongs to Neon's domain, not the app's.
3. An Expo dev build on a real iPhone signs in and gets a token. If no working native flow exists without custom Better Auth plugins, this ADR is rejected and Option 1 (ADR-0004) is revived.
4. Whether the API's `DATABASE_URL` is the pooled (PgBouncer, transaction mode) or direct URL. The pooled URL needs psycopg's `prepare_threshold=None`. Migrations use the direct URL.
5. That `ALTER ROLE … SET` timeouts persist on Neon (`just db-check` against the Neon branch).

## Consequences
- One vendor for the database and sign-in; one free-tier pause risk instead of two. A Neon compute that has scaled to zero wakes on the next connection, so it slows the first request rather than blocking sign-in.
- The API never sees passwords. Sign-in depends on Neon's availability, as data access already does.
- The API allows only `EdDSA`. PyJWT supports it through the `cryptography` package, already installed with `pyjwt[crypto]`.
- Fifteen-minute tokens mean the client must fetch a fresh one before each request rather than store one.
- Users live in `neon_auth.user`; our `users` table keeps `auth_provider_id` (the token's `sub`) and never reads that schema, so switching providers later stays a mapping change.
- Photo storage is still open (Cloudflare R2 or another S3-compatible store); it is decided in the proof-photos spec.
