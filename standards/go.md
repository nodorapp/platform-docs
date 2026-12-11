# Go standards — backend

Applies to the Go backend (ADR-0004), built as a modular monolith (ADR-0001) with a hexagonal internal structure (ADR-0016).

## Formatting and linting

- `gofmt`/`goimports` on save; CI fails if a file isn't formatted.
- `golangci-lint` as the single linter entry point (wraps `govet`, `staticcheck`, `errcheck`, and the rest of the standard set). Its config lives at the repo root once the backend repo exists; don't add per-package overrides without a reason noted in the config file itself.

## Project structure

- Each business module (Organizations, Projects, Observations, Billing, etc.) keeps its domain core — entities, business rules, RBAC and entitlement checks — behind interfaces (ports), per ADR-0016.
- Adapters (Postgres, Redis Streams, Stripe, HTTP handlers) live outside the domain core and implement its ports. The domain core never imports an adapter package.
- Package names are short, lowercase, no underscores (standard Go convention) — e.g. `billing`, `sync`, not `project_memberships`.

## Errors

- Wrap errors with context using `fmt.Errorf("...: %w", err)` so the chain stays inspectable with `errors.Is`/`errors.As`.
- Domain errors that the API needs to map to a specific HTTP status (e.g. "not found", "forbidden") are typed/sentinel errors defined in the domain core, not string-matched by adapters.

## Logging

- Structured JSON via `log/slog` to stdout, per ADR-0020. No `fmt.Println`/`log.Println` in committed code.

## Testing

- Table-driven tests (`testing` package), no third-party assertion library required — Go's standard library is enough for this codebase's needs.
- Domain logic is tested against fakes implementing the relevant ports, not real Postgres/Redis — that's the reason ADR-0016 exists.
- Coverage via `go test -cover`; see `testing.md` for the 80% target and why it isn't a gate.

## Migrations

- Goose migrations live in the backend repo and run as an explicit CI/CD step before deploy, never on process boot — see ADR-0017 and ADR-0023.
