# ADR-0022: Multi-device session management

**Status:** Accepted
**Date:** 2026-12-10

## Context

A field supervisor typically carries their phone and sometimes also logs in from the web dashboard — these are legitimate, simultaneous sessions, not a conflict to resolve by logging the other one out.

## Decision

The refresh token from ADR-0019 is 1:1 with each session/device, not with the user — a `sessions` table (`user_id`, `device_info`, `refresh_token_hash`, `created_at`, `last_used_at`, `revoked_at`). Logging in on a new device creates an additional session; it never invalidates existing ones.

Push tokens (FCM) live in a separate `device_push_tokens` table (`user_id`, `device_id`, `token`), upserted per device — logging in on a new device never overwrites another device's push token.

The web dashboard exposes an "active sessions" screen (device, last activity) where the user can log out a specific device, which revokes that device's refresh token and deletes its push-token record.

## Consequences

A single compromised session (e.g. a lost phone) can be revoked without logging the user out everywhere else. Push notifications can be sent to every device of a user without one device's registration stepping on another's. The cost is a few more tables and an "active sessions" UI to build and maintain, in exchange for not forcing a cascading logout every time someone logs in from a new device.

## Alternatives considered

- A single refresh token or push token per user — rejected: forces a cascading logout when logging in on another device, and breaks multi-device push.
