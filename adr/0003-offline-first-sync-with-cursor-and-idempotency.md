# ADR-0003: Offline-first sync with cursor and idempotency

**Status:** Accepted
**Date:** 2026-12-10

## Context

Field devices (mines, roads) can go without signal for several days at a time. The data they collect is compliance evidence and must not be lost silently, including when the same mutation gets retried after a flaky connection.

## Decision

Pull is done by incremental version cursor; push carries an `idempotency_key` per mutation. The retry window is 15 to 30 days. Conflicts are flagged for manual review instead of being silently overwritten.

## Consequences

The sync protocol is more involved than a plain timestamp-based sync, but it tolerates multi-day offline gaps and duplicate retries without data loss, and it surfaces conflicting edits instead of making a silent, possibly wrong, choice between them.

## Alternatives considered

- Device clock timestamp as the cursor — rejected: device clocks drift and can be wrong, which breaks incremental pull correctness.
