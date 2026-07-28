# repo_tool — Flutter monorepo CI & release helpers

Automation scripts for managing and testing a Flutter samples monorepo. They
run CI checks (`dart analyze`, `dart format`, tests) across every package
listed in the workspace, update Dart SDK constraints ahead of a release,
clean build artifacts, and build/test the platform-specific `add_to_app`
samples on Android and iOS.

## Requirements

- Dart SDK (see `environment` in `pubspec.yaml` for the required version)
- Flutter installed and available on `PATH`
- A POSIX-compatible shell (Linux/macOS) for the `.sh` scripts. On Windows,
  run them via `bash` or use the Dart scripts directly.
- `android_ci_script.sh` additionally requires Android SDK/Gradle, and
  `ios_ci_script.sh` requires Xcode, CocoaPods, and `xcpretty` — both are
  intended for CI runners, not everyday local use.

## Key files

- `ci_script.dart` — The main CI entry point. Reads the `workspace` list from
  the root `pubspec.yaml`, runs `flutter pub get` once, then for each
  package runs `dart analyze --fatal-infos --fatal-warnings`, `dart format .`,
  and `flutter test`/`dart test` (Dart-only packages that don't depend on
  `flutter` use `dart test`). Packages listed in the root `skip_ci` key, or
  in a channel-specific `skip_ci_<channel>` key matching the current Flutter
  channel, are skipped.
- `ci_with_channel.dart` — Local convenience wrapper around the same CI
  logic that can run it across multiple Flutter channels in one pass,
  switching channels before each run and restoring the original channel
  afterward. Not intended for use in GitHub Actions.
- `release.dart` — Release preparation tool. For every workspace package it
  updates the `environment.sdk` constraint to match the currently installed
  Dart SDK, then runs `dart analyze`, `dart format`, and `flutter test`
  (skipped for packages without a `test` directory), writing a timestamped
  log to `logs/`. Supports `--dry-run` to preview the commands without
  executing them.
- `clean_all.dart` — Runs `flutter clean` in every workspace package that
  has its own `pubspec.yaml`, skipping any that don't. Resolves the
  `flutter` binary relative to the running Dart SDK, falling back to `PATH`.
- `android_ci_script.sh` — Builds and tests the Android `add_to_app`
  samples (prebuilt module, plugin, fullscreen, multiple Flutters) and, when
  Firebase Test Lab credentials are present, runs Espresso/e2e integration
  tests via `gcloud firebase test android run`.
- `ios_ci_script.sh` — Builds the equivalent iOS `add_to_app` samples with
  `xcodebuild`/CocoaPods for both Debug and Release configurations.
- `pubspec.yaml` — Project metadata and dependencies (`args`, `io`, `path`,
  `yaml`, `yaml_edit`).

## Quickstart

1. Ensure Dart and Flutter are installed and available on your `PATH`.

2. From the repository root, run the CI script:

```bash
dart run ci_script.dart
```

3. To preview the SDK-constraint and test changes the release updater would
   make, run in dry-run mode:

```bash
dart run release.dart --dry-run
```

   Run it for real (writes a log to `logs/`) by omitting the flag:

```bash
dart run release.dart
```

4. Clean all workspace packages:

```bash
dart run clean_all.dart
```

5. Run CI locally across specific channels:

```bash
dart run ci_with_channel.dart -c stable,beta
```

6. Execute the platform CI helpers directly (CI/CD environments only, see
   Requirements above):

```bash
bash android_ci_script.sh
bash ios_ci_script.sh
```

## Notes

- All Dart scripts expect to be run from the repository root, next to the
  root `pubspec.yaml` that declares the `workspace` list.
- `ci_script.dart` and `release.dart` both honor per-package skips: add
  package paths to `skip_ci` (always skipped) or `skip_ci_<channel>`
  (skipped only on that Flutter channel) in the root `pubspec.yaml`.
- `release.dart` exits non-zero if any package fails analysis, formatting,
  or tests, and lists the failed projects in its summary.
- `android_ci_script.sh` and `ios_ci_script.sh` are scoped to the
  `add_to_app` sample projects and are meant to run in a CI environment with
  the relevant mobile toolchains preinstalled.

## Contributing

- Open a pull request with improvements or bug fixes. Follow the
  repository's existing coding style and make focused, minimal changes.
