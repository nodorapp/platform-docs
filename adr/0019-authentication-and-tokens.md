# ADR-0019: Authentication and tokens

**Status:** Accepted
**Date:** 2026-12-10

## Context

Field work cannot depend on holding a live access token: a device can be offline for days (ADR-0003) and must keep writing to its local database regardless of whether that token has expired. Authorization also needs to react quickly when a permission changes (e.g. removing someone from a project).

## Decision

Both clients use a Bearer token (`Authorization` header), not cookies.

- **Access token:** short-lived JWT (15 min), carrying identity only (`user_id`) — no roles or permissions in the payload.
- **Refresh token:** opaque (not a JWT), rotating, hashed server-side, TTL of 60–90 days (longer than the 15–30 day offline retry window from ADR-0003). Stored in Keychain/Keystore via `flutter_secure_storage` on mobile; on web, kept in JS memory, with a cookie that is `httpOnly`/`Secure`/`SameSite=Strict` and used only for the refresh endpoint.

Field work never depends on a live access token: the app writes to the local database regardless of whether the access token has expired; refresh happens transparently only when the device reconnects.

## Consequences

Using an `Authorization` header instead of cookies removes CSRF at the root for both clients — CSRF exploits the browser's automatic cookie sending, which doesn't apply to a header the client has to set explicitly. This shifts the main risk to XSS, mitigated by the access token's short TTL and by keeping it out of `localStorage`.

Keeping roles out of the JWT means a permission change (e.g. removing someone from a project) doesn't take up to 15 minutes to take effect: authorization is checked on every request against Postgres/Redis, not against the token's claims. The cost is an extra authorization lookup per request instead of reading claims directly off the token.

## Alternatives considered

- JWT with embedded roles — rejected: a permission revocation would stay stale in the token until it expires.
- Cookie-based authentication — rejected: reintroduces CSRF.
- "Obfuscating" the JWT — rejected as not addressing the real problem: a JWT is legible by design; what matters is not putting sensitive data in the payload and protecting where the token is stored, not the token's readability itself.
