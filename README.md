# repo_tool — Flutter monorepo CI & release helpers

This repository contains small automation scripts used to manage and test a
Flutter samples monorepo. The scripts help run CI tasks across workspace
packages, update SDK constraints for packages, clean build artifacts, and run
release-related checks.

## Requirements

- Dart SDK (see `environment` in `pubspec.yaml` for the required version)
- Flutter installed and available on `PATH` for Flutter-specific commands
- A POSIX-compatible shell (Linux/macOS). On Windows, run the shell scripts
  using `bash` or use the Dart scripts directly.

## Key files

- `android_ci_script.sh` — Android-specific CI helper (shell script).
- `ios_ci_script.sh` — iOS-specific CI helper (shell script).
- `ci_script.dart` — Runs `dart analyze`, `dart format`, and tests across
  workspace packages. Intended for CI usage.
- `ci_with_channel.dart` — Convenience tool to run CI locally on specific
  Flutter channels (e.g., `stable`, `beta`).
- `clean_all.dart` — Runs `flutter clean` in every package listed in the root
  workspace.
- `release.dart` — Higher-level updater that adjusts SDK constraints,
  runs analysis/format/tests, and logs the results to `logs/`.
- `pubspec.yaml` — Project metadata and dependencies.

## Quickstart

1. Ensure Dart and Flutter are installed and available on your `PATH`.

2. From the repository root, run the CI script:

```bash
dart run ci_script.dart
```

3. To preview changes the release updater would make, run in dry-run mode:

```bash
dart run release.dart --dry-run
```

4. Clean all workspace packages:

```bash
dart run clean_all.dart
```

5. Run CI locally across specific channels (example):

```bash
dart run ci_with_channel.dart -c stable,beta
```

6. Execute shell helpers directly:

```bash
bash android_ci_script.sh
bash ios_ci_script.sh
```

## Notes

- Most scripts expect to be executed from the repository root containing
  `pubspec.yaml`.
- Scripts that call `flutter` require the Flutter SDK to be installed and on
  the `PATH`.
- `release.dart` writes logs to the `logs` directory and supports a
  `--dry-run` flag to show what would be executed without making changes.

## Contributing

- Open a pull request with improvements or bug fixes. Follow the repository's
  existing coding style and make focused, minimal changes.
