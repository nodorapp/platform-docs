# ADR-0029: Firebase ID token exchanged once for the backend's own session

**Status:** Accepted
**Date:** 2026-12-11

## Context

ADR-0019 decided the backend issues its own short-lived (15 min) access JWT and its own rotating refresh token, stored per-device in the `sessions` table (ADR-0022). Separately, ADR-0028 and the schema (`users.firebase_uid`) establish Firebase Auth as the identity provider. Neither ADR, nor the bootstrap plan, documented how these two connect — no login/exchange endpoint was named anywhere, leaving it unspecified whether the backend's own access JWT ever actually gets minted, and by what endpoint.

## Decision

A client authenticates with Firebase directly (its SDK handles email/password, Google, Apple sign-in, etc.) and obtains a Firebase ID token. It exchanges that token exactly once, at `POST /auth/login`, for the backend's own session: the backend verifies the Firebase ID token against Google's public JWKS, finds or creates the corresponding `users` row by `firebase_uid`, then mints its own access JWT and a new per-device refresh token (ADR-0019, ADR-0022) and returns both. Every other protected endpoint verifies only the backend's own access JWT — never a Firebase ID token directly. `POST /auth/refresh` rotates the refresh token and mints a new access token without going back through Firebase.

Firebase ID token verification needs only Google's public certificates (JWKS), not Firebase Admin SDK service-account credentials — Admin SDK credentials are only required for admin-side actions (minting custom tokens, forced revocation), neither of which this flow needs.

## Consequences

This makes ADR-0019's token design (15-minute JWT, identity only, no roles) exactly implementable: the backend fully controls that token's claims and lifetime, which it couldn't if "the access token" meant Firebase's own ID token (whose lifetime and claims Firebase controls, and which defaults to roughly an hour, not 15 minutes). The cost is one more hop at login (verify Firebase token, then mint our own pair) instead of forwarding Firebase's token everywhere, and the backend now owns a second token-verification path (its own JWT) alongside the Firebase one, used only at login.

## Alternatives considered

- Pass-through: forward the Firebase ID token as Bearer on every request, with the backend's refresh/session system used only for device/push-token tracking. Rejected: doesn't fit ADR-0019's specific "15 min, identity only" JWT description, and ties the API's auth lifetime to Firebase's token lifetime instead of a value the backend controls.
