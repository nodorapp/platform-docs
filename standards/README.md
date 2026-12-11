# Engineering standards

These apply across the stack (Go backend, Python worker, Flutter mobile, Astro/React web — see ADR-0004, ADR-0005, ADR-0006). Per-language specifics live in their own file; this page covers what's common to all of them.

## Language

English only, for code (identifiers, comments, docstrings), commit messages, PR descriptions, and all `platform-docs/` content. See ADR-0024. Product-facing copy (in-app text, marketing, support) is translated separately per market and is not covered by this rule.

## Formatting and linting

Every language in this stack has one standard auto-formatter and one standard linter, both enforced in CI (ADR-0023) as a required check:

| Language | Formatter | Linter |
| --- | --- | --- |
| Go | `gofmt` / `goimports` | `golangci-lint` |
| Python | `ruff format` | `ruff check` |
| Dart | `dart format` | `flutter analyze` |
| TypeScript/JavaScript | Prettier | ESLint |

A PR with lint or format violations does not merge. This is a cheap, mechanical check with no judgment call involved, unlike test coverage (see `testing.md`), which is why it's a hard gate and coverage isn't.

## Commits and PRs

Commit titles and PR titles follow [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <description>
```

- `type` — one of `feat`, `fix`, `docs`, `refactor`, `test`, `build`, `ci`, `chore`. Use `feat`/`fix` only for user-visible behavior; structural or internal-only changes are `refactor`.
- `scope` — optional, the module or area touched (e.g. `adr`, `standards`, `billing`, `sync`, `mobile`). Omit it if the change is repo-wide.
- `description` — imperative mood ("add", not "added"/"adds"), lowercase, no trailing period, ideally ≤ 72 characters.
- A `BREAKING CHANGE:` footer or a `!` after the type/scope (`feat(sync)!: ...`) marks a breaking change.

Example: `docs(adr): translate ADRs to English and add code standards`

Beyond the title:

- Commit messages and PR descriptions are in English (ADR-0024) and explain *why*, not just *what* — the diff already shows what changed.
- A PR should map to one ADR-sized concern where possible; unrelated changes go in separate PRs.

## Testing

See `testing.md` for the shared testing policy (coverage target, what's exempt, and why it's a goal and not a gate).

## Per-language standards

- [`go.md`](go.md) — backend (ADR-0004, ADR-0016)
- [`python.md`](python.md) — worker (ADR-0004)
- [`dart-flutter.md`](dart-flutter.md) — mobile (ADR-0005)
- [`javascript-typescript.md`](javascript-typescript.md) — web (ADR-0006)
