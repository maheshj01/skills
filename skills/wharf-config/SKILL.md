---
name: wharf-config
description: >-
  Create or update a Flutter project's wharf.yaml from the build setup it
  already has: Makefile targets, shell scripts, fastlane lanes, CI workflows
  (GitHub Actions, Codemagic, Bitrise), package.json/melos/just scripts,
  dart-define files and version constants. Use when the user asks to set up,
  migrate to, fill in, sync or fix wharf.yaml, to "make wharf use my Makefile",
  to move release builds or --dart-define values into wharf, or to pick the
  wharf account / Android package name for a project.
---

# wharf.yaml from an existing setup

Turn the release steps a project already runs (usually by hand or from a
Makefile) into its `wharf.yaml`, so `wharf release` / `wharf upload` do the
same thing. Work from the app's project root, not the wharf clone.

## 1. Check the starting point

```bash
wharf --version                 # wharf installed? If not: see the Install section of https://github.com/maheshj01/wharf
ls pubspec.yaml wharf.yaml      # must be a Flutter project root
```

- **No `wharf.yaml`:** run `wharf init` first. It writes the commented
  template, uses `fvm flutter` when the project has `.fvmrc`/`.fvm/`, and fills
  in `android.package_name` from Gradle. Then edit that file.
- **`wharf.yaml` exists:** edit it in place. Keep the user's comments and
  ordering. Never run `wharf init --force` on it (that discards their edits).

## 2. Read the sources

Start with the files the user names. If they name none, look for these and
tell the user which ones you found before mapping anything:

| Where | What to take from it |
| --- | --- |
| `Makefile`, `*.mk`, `justfile`, `Taskfile.yml` | Release targets for iOS/Android and the targets they call |
| `scripts/`, `tool/`, `bin/` `*.sh` | Build/release scripts called from the above |
| `fastlane/Fastfile` | `build_app`/`gym`, `sh("flutter build …")`, pre/post lanes |
| `.github/workflows/*.yml`, `codemagic.yaml`, `bitrise.yml` | Build steps, `--dart-define`s, flavor and target choices |
| `package.json`, `melos.yaml` | `scripts` that wrap `flutter build` |
| `--dart-define-from-file` targets (`*.json`, `.env*`) | Note the path only; do not copy values (see Secrets) |
| `android/app/build.gradle(.kts)` | `applicationId`, flavors, `applicationIdSuffix` |
| `ios/ExportOptions.plist` | If present, `--export-options-plist` for `flutter build ipa` |
| `lib/**/constants*.dart`, `lib/**/version*.dart`, etc. | Hard-coded app version strings |

Follow each release target to the end: expand make variables, the scripts it
calls and the targets it depends on. For each platform, write down:

1. The build command and every flag (`--release`, `--obfuscate`,
   `--split-debug-info`, `--flavor`, `-t`, `--build-number`, …).
2. Every `--dart-define` and where its value comes from (literal, make
   variable, environment variable, interactive question).
3. Steps before the build (pod install, codegen, `flutter clean`, l10n).
4. Steps after the build (dSYM / symbol upload, Crashlytics, copying artifacts).
5. Version bumping (sed on `pubspec.yaml`, edits to constants files).
6. Upload steps (`altool`, `pilot`, `upload_to_play_store`, Play API calls).

## 3. Map onto wharf.yaml

Schema (every key optional; full template: `wharf.example.yaml` in the wharf
repo, or the file `wharf init` writes):

```yaml
account: default                 # or {ios: <name>, android: <name>}
android:
  package_name: com.example.app
release:
  dart_defines: {NAME: value}    # every build
  prompts:                       # yes/no asked each release → NAME=true|false
    - {name: NAME, prompt: "Question?", default: false}
  ios:     {command, args, dart_defines, before, after}
  android: {command, args, dart_defines, before, after}
version:
  files:
    - {path: lib/constants.dart, pattern: "appVersion = '{version}';"}
```

| Found in the old setup | Goes to |
| --- | --- |
| `flutter build ipa …` / `flutter build appbundle …` | `release.<platform>.command` (keep the `flutter build <type> --release` part; use `fvm flutter` if they did) |
| Other build flags | `release.<platform>.args`, one per item |
| `--dart-define=X=v` used by both platforms | `release.dart_defines` |
| `--dart-define=X=v` for one platform only | `release.<platform>.dart_defines` |
| A define chosen interactively, or by `make release DEBUG=1`-style switches | `release.prompts` (true/false only) |
| Pre-build steps | `release.<platform>.before` (a failure stops the release) |
| Post-build steps | `release.<platform>.after` (a failure only warns) |
| Version sed on `pubspec.yaml` | Drop it: wharf bumps `pubspec.yaml` itself |
| Version written into other files | `version.files` |
| Upload commands | Drop them: that is `wharf upload ios` / `wharf upload android` |
| Which App Store Connect team / Play account | `account` (see Credentials) |
| `applicationId` set from a variable, or a flavor suffix | `android.package_name` with the final ID |

**Inline or wrap?** Inline the steps (the table above) when the target is a
straightforward `flutter build`. Wrap the existing target instead, with
`command: make release_ios`, when it is long, does things wharf has no slot
for, or is also run by CI and must stay the single source of truth. With a
wrapped command, wharf appends no `--dart-define`s; pass values in as
`${NAME}`, e.g. `command: make release_ios ENV=${ENV}`. If the target also
bumps the version or uploads, tell the user it will now happen twice and
suggest removing those steps from it. Ask the user when it is unclear.

**Flavors:** wharf has one build per platform. Ask which flavor is the store
release, and put `--flavor <name>` and `-t lib/main_<name>.dart` in `args`.

## 4. How wharf runs it (get these right)

- Commands and hooks run through `/bin/sh` from the project root, so `&&`,
  pipes and `$VAR` work. Each `before`/`after` entry is a separate shell:
  write `cd ios && pod install` as one entry, not two.
- Defines merge in this order, later wins: `release.dart_defines`, the
  platform's `dart_defines`, prompt answers.
- For `flutter …` / `fvm flutter …` commands each define is appended as
  `--dart-define=NAME=value`, after `args`. Non-flutter commands get none.
- `${NAME}` in `command`, `args`, `before` and `after` is replaced with that
  define's value. Any other `${...}` is left alone.
- **`args` items and define values are single-quoted for the shell.**
  `$API_KEY` there is passed literally and never expanded. To use an
  environment variable, put it in `command` (or a hook), which is not quoted:
  `command: flutter build ipa --release --dart-define=API_KEY=$API_KEY`.
- `version.files` patterns are the literal line text with `{version}` where
  the version goes. It is replaced with the full `x.y.z+build`. A file that
  holds only `x.y.z` or only the build number cannot be expressed; say so and
  leave it to the user's existing step (e.g. an `after`/`before` hook).
- Quote YAML values containing `: `, ` #`, or starting with `{`, `[`, `*`,
  `&`, `!`, `%`, `@` or a quote. Prefer double quotes for patterns that
  contain single quotes.

## 5. Secrets and credentials

`wharf.yaml` is committed. Never put API keys, tokens, passwords, signing
passwords or other secret define values in it.

- Secret define → keep it out. Use `--dart-define-from-file=<gitignored file>`
  in `args`, or `$ENV_VAR` in `command` as above. Check the file is gitignored
  (`git check-ignore <path>`); if not, tell the user.
- Store keys are not project config. They live in
  `~/.wharf/accounts/<name>/` (`.env`, `AuthKey_<KEY_ID>.p8`,
  `google-play-service-account.json`). Do not copy keys or `.env` values out of
  the project, fastlane or CI files into `wharf.yaml`.
- To set `account`, list account names only, without reading their files:
  `ls ~/.wharf/accounts`. If there is more than one, ask which one this app
  uses (they can differ per store). Omit `account` when it is `default`.

## 6. Check the result

```bash
wharf release --dry-run            # prints each platform's before/build/after
wharf release ios --dry-run
wharf release android --dry-run
wharf version show
```

Compare each printed build line with the old one, flag by flag and define by
define. Fix differences or explain them. Do not run a real `wharf release` or
`wharf upload` unless the user asks: they bump the version, build, and on a
`release/v*` branch commit and push.

## 7. Report back

- The `wharf.yaml` diff.
- A short mapping: each old step → where it went (file:line → key), or
  "dropped: handled by `wharf upload`/version bump".
- Anything not migrated and why (secrets, version formats wharf can't write,
  extra flavors, steps with no slot).
- Suggested follow-ups, such as removing duplicate version/upload steps from
  the Makefile, or pointing old targets at wharf (`release_ios: ; wharf release ios`).

## Example

Makefile:

```make
FLUTTER = fvm flutter
DEFINES = --dart-define=API_URL=https://api.example.com

release_ios:
	cd ios && pod install
	$(FLUTTER) build ipa --release --obfuscate --split-debug-info=build/symbols $(DEFINES) --dart-define=PLATFORM=ios
	./scripts/upload_dsym.sh

release_android:
	$(FLUTTER) build appbundle --release --flavor prod -t lib/main_prod.dart $(DEFINES) --dart-define=SENTRY_DSN=$$SENTRY_DSN
```

wharf.yaml:

```yaml
release:
  dart_defines:
    API_URL: https://api.example.com
  ios:
    command: fvm flutter build ipa --release
    args: [--obfuscate, --split-debug-info=build/symbols]
    dart_defines:
      PLATFORM: ios
    before:
      - cd ios && pod install
    after:
      - ./scripts/upload_dsym.sh
  android:
    # SENTRY_DSN comes from the environment, so it stays in the (unquoted) command.
    command: fvm flutter build appbundle --release --dart-define=SENTRY_DSN=$SENTRY_DSN
    args: [--flavor, prod, -t, lib/main_prod.dart]
```

`wharf release --dry-run` then prints:

```
iOS:
  before: cd ios && pod install
  build:  fvm flutter build ipa --release --obfuscate --split-debug-info=build/symbols --dart-define=API_URL=https://api.example.com --dart-define=PLATFORM=ios
  after:  ./scripts/upload_dsym.sh

Android:
  build:  fvm flutter build appbundle --release --dart-define=SENTRY_DSN=$SENTRY_DSN --flavor prod -t lib/main_prod.dart --dart-define=API_URL=https://api.example.com
```
