# Testing policy

## Coverage target: 80%, as a goal — not a merge gate

Each language's CI workflow (ADR-0023) reports test coverage on every PR. **80% line coverage is the target for the codebase, but it does not block a merge.** A PR that drops coverage, or sits below 80%, is visible to the reviewer and worth a comment, but the decision to merge anyway is the reviewer's call, not an automated check's.

Why a goal and not a gate:

- A hard coverage gate pressures people into low-value tests (asserting a getter returns what was just set) just to move a number, which is worse than having no number at all.
- Some of this codebase is boundary-heavy (Stripe webhooks, DigitalOcean/Postgres/Redis adapters, Flutter platform channels) where a thin integration test is worth more than ten unit tests around a mock, and coverage percentage doesn't distinguish the two.
- The 80% number is a useful default to flag when a module is clearly under-tested, not a target to hit mechanically on every single file.

## What's expected regardless of the percentage

- Domain/business logic behind the hexagonal ports in the Go backend (ADR-0016) is unit-tested against fakes, not real Postgres/Redis — that's the whole point of the ports & adapters split.
- Anything handling money (billing, entitlements), auth (ADR-0019), or sync conflict resolution (ADR-0003) gets tests for its edge cases regardless of what that does to the overall percentage — these are the places a silent bug is expensive.
- A bug fix includes a regression test that fails without the fix.

## Tooling per language

See each language's standards file for its test runner and coverage tool (`go test -cover`, `pytest-cov`, `flutter test --coverage`, Vitest/Jest `--coverage`).
