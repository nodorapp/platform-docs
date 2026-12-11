# Dart/Flutter standards — mobile

Applies to the Flutter mobile app (ADR-0005), the single mobile client, built offline-first (ADR-0003).

## Formatting and linting

- `dart format` on save; CI fails if a file isn't formatted.
- `flutter analyze` with the `flutter_lints` package as the baseline rule set — don't disable a lint rule without a comment saying why.

## Structure

- Follow [Effective Dart](https://dart.dev/effective-dart) for naming and style (it's the community default; no reason to deviate).
- Offline-first data access goes through the local database first, always — per ADR-0003 and ADR-0019, the app writes locally and syncs later regardless of network state or token expiry. Don't introduce a code path that silently requires network to function.
- The refresh token and any other sensitive credential are stored via `flutter_secure_storage` (Keychain/Keystore), never in plain `SharedPreferences` — per ADR-0019.

## Testing

- Widget tests (`flutter_test`) for UI behavior; plain Dart unit tests for sync/idempotency logic and anything that doesn't need a widget tree.
- Coverage via `flutter test --coverage`; see `testing.md` for the 80% target and why it isn't a gate.
- Sync conflict handling (ADR-0003) and the offline/online transition get explicit test cases — this is the highest-risk area of the mobile app.

## Dependencies

- Firebase packages (Auth, Crashlytics, Messaging, Remote Config — per ADR-0005) are the default choice for anything they already cover; don't add a second library for the same concern.
