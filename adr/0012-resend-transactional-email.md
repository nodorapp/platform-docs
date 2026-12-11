# ADR-0012: Transactional email — Resend

**Status:** Accepted
**Date:** 2026-12-10

## Context

Transactional email (welcome, purchase, invitations) is needed at MVP volume, with room to grow.

## Decision

Resend for welcome/purchase/invitation emails, behind an in-house `EmailProvider` interface.

## Consequences

Resend has a better free tier and developer experience than Mailgun at MVP volume. The `EmailProvider` interface means the provider can be swapped (e.g. to Amazon SES) once volume grows enough to make that worthwhile, without that decision needing to be made now.

## Alternatives considered

- Mailgun — rejected: weaker free tier/DX than Resend at this volume.
- Amazon SES from day one — rejected: more setup overhead than needed before volume justifies it; left as the likely future migration target behind the `EmailProvider` interface.
