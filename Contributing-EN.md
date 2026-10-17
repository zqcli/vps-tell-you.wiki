[中文](Contributing) · **English**

# Contributing

**Purpose**: explain how to set up a development environment, which checks to run before you commit, how to change UI text (the two ARB files), how to contribute to the provider directory, and the pull request workflow. The project is open source under the **MIT** license; issues and PRs are welcome.

## 1. Development setup

1. Install **Flutter 3.47.6** (stable, Dart 3.13.5).
2. Clone and fetch dependencies (the default branch is `dev`):
   ```sh
   git clone https://github.com/zqcli/vps-tell-you.git
   cd vps-tell-you
   flutter pub get --enforce-lockfile
   ```
3. Run it:
   - iOS / Android: connect a device as in [Install](Install-EN) and run `flutter run -d <device ID>`;
   - Linux desktop (for native development and verification): needs clang, CMake, Ninja, pkg-config, the GTK 3 development packages, `libsecret-1-dev`, the OpenSSL CLI and a SQLite runtime, then `flutter run -d linux`. Credentials on Linux need an unlocked Secret Service (such as GNOME Keyring).

Code layout (`lib/`): `core` (theme and `core/ui` widgets, date / Money value types), `data` (SQLite, schema and migrations), `servers`, `finance`, `security`, `connections` (SSH / SFTP / TCP), `providers`, `settings`, `l10n`, with the entry point `app.dart` (the shell and the tab pages are split into `home_shell.dart` and `tools_page.dart`). How the UI components are used is described in `lib/core/ui/README.md`. There is a single local database and no backend.

## 2. Checks before you commit

```sh
dart format --output=none --set-exit-if-changed lib test
flutter analyze
python3 tool/build_catalog.py --check
VPS_SSH_FIXTURE_PYTHON="$PWD/.ssh-test-venv/bin/python" flutter test
```

The full test suite needs a local SSH protocol fixture (Python 3.10+; it binds only to loopback ephemeral ports, never runs a shell / exec, and creates no OS accounts):

```sh
python3 -m venv .ssh-test-venv
.ssh-test-venv/bin/python -m pip install -r test/support/ssh_fixture/requirements.txt
```

If the dependency is missing, tests **fail loudly** instead of silently skipping. CI (GitHub Actions) runs the same checks on PRs and on pushes to `dev`, plus `flutter build linux --release`. If formatting fails, fix it with `dart format lib test`.

## 3. UI text (l10n) rules

The UI supports Simplified Chinese and English through Flutter's official `gen-l10n`:

1. **Always change both ARB files**: `lib/l10n/app_zh.arb` (the template) and `lib/l10n/app_en.arb`. Keys, placeholders and ICU plural structure must match.
2. After editing, run `flutter gen-l10n` and commit the changes in `lib/l10n/generated/` with it. `untranslated_messages.json` should stay `{}`.
3. Never hard-code UI strings or decide state by comparing translated text. Long-lived errors and statuses use `LocalizedMessage`; don't store a string in the current language ahead of time.
4. English follows iOS style: Title Case for buttons, titles and menu items; sentence case for field labels, hints and footnotes; use `’` (a curly apostrophe) rather than ASCII `'` (which is an escape character in ICU); American spelling; the product name is `VPS Tell You`; see the glossary in `docs/LOCALIZATION.md`.
5. Keep the safety meanings: archiving doesn't cancel billing; payments are bookkeeping; secrets aren't exported; a changed host key blocks authentication; backups are unencrypted; valuations and rates are reference only.
6. `test/localization_catalog_test.dart` checks that both languages have the same keys, that English isn't missing anything, and that no un-migrated Chinese UI text remains in the source.

## 4. Contributing to the provider directory

Provider data lives in `catalog/` and isn't bundled with the app. Steps:

1. Create `catalog/providers/<id>/provider.json` and optionally `logo.png` (256×256, ≤ 64 KiB, transparent or white background);
2. Run `python3 tool/build_catalog.py` to validate and regenerate `catalog/index.json`;
3. Commit `providers/<id>/` together with `index.json`; CI runs `--check` to make sure `index.json` is current.

An `<id>` never changes and is never reused once published (`[a-z0-9-]{2,40}`, equal to the folder name). Field rules, logo specs, the source record (`catalog/SOURCES.md`) and the trademark note are in [catalog/README.md](https://github.com/zqcli/vps-tell-you/blob/dev/catalog/README.md); the user-facing description is in [Providers](Providers-EN). Only submit assets you have the right to use.

## 5. Pull request workflow

1. Open an issue describing what you want to do (small fixes can go straight to a PR).
2. Fork the repository and branch from `dev`.
3. Keep changes focused. Commit messages follow the existing style: `feat(scope): …`, `fix(scope): …`, `docs: …`, `test: …`, `chore: …`.
4. When behavior changes, update tests and docs. User-visible changes need an entry in both `CHANGELOG.md` and `CHANGELOG.en.md` (the format is in the comment at the top of the file).
5. Database schema changes must add a transactional migration and verify old data, and must **never auto-delete and recreate the database**. The migration chain currently runs up to **schema v14** (it adds the saved-proxies table and `ssh_configurations.proxy_id`; see `lib/data/ledger_schema.dart`, with the number in `LedgerStore.schemaVersion`). The upgrade tests that start from real old DDL are `test/schema12_*`, `schema13_*` and `schema14_store_migration_test.dart`; add one like them for a new migration. When you add or upgrade a direct dependency, update `docs/LICENSES.md` and the open-source component list on the About page.
6. Run the checks from section 2, open a PR against `dev`, and say what you changed, how you verified it and what you couldn't verify (for example no real device).
7. Never commit real passwords, private keys, API tokens, user databases or credential files; the `.fixture` private keys in tests are synthetic.

When maintainers release, they change `kAppVersion` in `lib/core/app_info.dart` and `version` in `pubspec.yaml` together.

## 6. License

Contributions are released under the [MIT License](https://github.com/zqcli/vps-tell-you/blob/dev/LICENSE) (Copyright (c) 2026 zqcli and contributors). Third-party components keep their own licenses, listed in `docs/LICENSES.md`; names and logos in `catalog/` belong to their owners and are used for identification only.

Back to [Home](Home-EN) or read the [FAQ](FAQ-EN).
