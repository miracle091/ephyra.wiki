## Requirements

- JDK 21 and the Android SDK (Android Studio includes both).
- Git, to clone the repository: `git clone https://github.com/miracle091/velella.git`.

## Build a debug APK

```shell
./gradlew assembleDebug
```

The APK ends up in `app/build/outputs/apk/debug/`. Debug builds use the id `com.velella.app.debug`, so they install next
to a release build. With a device or emulator connected, `./gradlew installDebug` installs it.

## Run the checks

The full check that CI runs:

```shell
./gradlew assembleDebug detekt lint test
```

| Task | What it checks | Configuration |
|---|---|---|
| `detekt` | Kotlin static analysis, no warnings allowed (`maxIssues: 0`) | `config/detekt.yaml` |
| `lint` | Android lint in every module | `config/android-lint.xml` |
| `test` | Unit tests (kotest and mockk) | — |

Tests of one module: `./gradlew :app:testDebugUnitTest` (or `:preference:test`); one class:
`./gradlew :app:testDebugUnitTest --tests "<package.Class>"`.

## Release builds

Releases are built by the `velella-release.yaml` workflow when a `v*` tag is pushed. It runs the full check, signs the
APK with the fork's key (kept in a protected `release` environment) and publishes the APK, `version.txt`, the R8
mapping and SHA-256 checksums to GitHub Releases. The release notes are written from `.github/release-template.md`
with the version's section of `CHANGELOG.md` (a pre-release without its own section uses `[Unreleased]`); the
workflow stops if a release has no section.

For the layout of the code, see [Project structure](Project-structure).
