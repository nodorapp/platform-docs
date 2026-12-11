# Python standards — worker

Applies to the Python worker (ADR-0004): PDF generation and image processing, communicating with the Go backend over Redis Streams.

## Formatting and linting

- `ruff format` for formatting, `ruff check` as the linter (covers what flake8/isort/pyupgrade used to be split across). One tool instead of three keeps the config and the CI step simple.
- Type hints on function signatures for anything that isn't an obvious one-liner; `mypy` (or `ruff`'s type-aware rules, once stable enough) checked in CI as a non-blocking report for now — promote to a hard gate once the codebase's type coverage makes that practical.

## Structure

- The worker is intentionally thin: it consumes jobs from Redis Streams, does PDF/image work, and writes results back. It does not reimplement business rules that belong in the Go backend's domain core (ADR-0016) — if a decision needs RBAC or entitlement logic, that belongs in Go, not here.
- Group code by job type (e.g. `pdf/`, `images/`), not by technical layer — there's no hexagonal split needed for a worker this size.

## Testing

- `pytest` as the test runner, `pytest-cov` for coverage.
- Tests for PDF/image jobs assert on the actual output (a generated PDF's structure/text, an image's dimensions/format) rather than mocking the rendering library itself — the rendering is the thing being tested.
- See `testing.md` for the 80% coverage target and why it isn't a merge gate.

## Dependencies

- Pin versions (`requirements.txt`/`pyproject.toml` with locked versions) — image/PDF libraries are exactly the kind of dependency where an unpinned minor bump silently changes output.
