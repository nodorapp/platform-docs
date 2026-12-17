# ADR-0039: Web auth — Firebase Google sign-in only, same backend JWT exchange as mobile

**Status:** Accepted
**Date:** 2026-12-16

## Context

Mobile (ADR-0029) uses Firebase Auth for identity, verified by the backend via JWKS, exchanged
at `POST /auth/login` for the backend's own short-lived access JWT plus a per-device rotating
refresh token (`sessions` table). The user confirmed web should reuse this same exchange
architecture — not reinvent auth — but corrected an assumption on the identity side: **Google
sign-in only**, no email/password option, for web.

Web introduces one real difference from mobile: there is no OS-level secure keychain
(`flutter_secure_storage`'s equivalent) in a browser. Whatever token-storage choice is made here
carries an XSS trade-off mobile didn't have to make.

## Decision

- Firebase Auth, **Google provider only**, via Firebase's web SDK's popup sign-in
  (`signInWithPopup`). Originally built with redirect sign-in (fewer popup-blocker issues in
  corporate environments the console targets) but switched after it broke in local dev:
  `getRedirectResult()` depends on a cross-domain storage relay with the Firebase `authDomain`
  that current Chrome's third-party storage partitioning breaks on `localhost` — sign-in
  completes against Google with no error, then silently bounces back to the login screen with
  `getRedirectResult()` resolving `null`. Popup avoids that relay: the result comes back
  directly from the call that opened it. If popup-blocker friction in some corporate network
  turns out to matter in practice, that's a reason to revisit, not a reason this was wrong to
  fix now.
- The resulting Firebase ID token is exchanged at the same `POST /auth/login` the backend already
  exposes for mobile — no backend change needed for the exchange endpoint itself.
- Token storage: the backend's **access JWT (15 min TTL) is kept in memory only** (a module-level
  variable / React context, never `localStorage`) — lost on full page reload, which is
  acceptable given its short TTL and that it's silently reacquired via refresh. The **refresh
  token is kept in `localStorage`** for this first version, accepting the XSS exposure trade-off
  explicitly rather than silently, because moving it to an httpOnly cookie requires a backend
  change (the login/refresh endpoints would need to `Set-Cookie` instead of returning the token
  in the JSON body, plus CORS `credentials: include` wiring) that is not yet scoped. This is
  flagged as a deliberate "revisit before this console handles anything more sensitive than it
  does today" item, not a permanent decision.
- Logout clears both and calls the backend to invalidate the session, same as mobile.
- No Apple/email-password/magic-link for web in this version — if a non-Google sign-in is needed
  later (e.g. a customer without a Google account), that's a new ADR, not an assumed extension of
  this one.

## Consequences

- Reuses backend auth surface area as-is; zero backend work needed to ship this.
- The `localStorage` refresh-token trade-off is a real, named risk (XSS → stolen refresh token →
  attacker can mint new access tokens until the session is revoked). Mitigated short-term by:
  keeping the console's own dependency surface small and audited, and by the access JWT's short
  TTL limiting the blast radius of a stolen access token specifically (the refresh token is the
  actual prize, which is why moving it server-side is flagged as the next hardening step).
- Restricting to Google-only sign-in is simpler to build and matches what was actually confirmed
  as needed now; it does force every console user to have a Google account, which is a real
  constraint on who can be invited as an org admin — worth confirming this is acceptable for all
  expected customers, not just the ones onboarded so far.

## Alternatives considered

- **httpOnly cookie for the refresh token from day one** — more secure, rejected only for
  sequencing reasons (needs a backend change not yet scoped), not on principle; this is the
  likely next step once the console handles more than it does today.
- **Hybrid Google + email/password, like mobile's original plan allowed for** — rejected per the
  user's explicit correction: web is Google-only.
