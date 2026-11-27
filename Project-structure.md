Velella keeps the standard layout of an Android Gradle project, inherited from Jellyfin for Android TV. The code
namespace stays `org.jellyfin.androidtv`; the application id is `com.velella.app`.

## Root

```text
velella/
├── app/                      the TV app
├── design/                   design tokens and shared Compose components
├── playback/
│   ├── core/                 playback engine, independent of server and player
│   ├── jellyfin/             Jellyfin server integration (streams, play sessions, media segments)
│   └── media3/
│       ├── exoplayer/        Media3 ExoPlayer backend
│       └── session/          Media3 media session
├── preference/               preference store library
├── baselineprofile/          baseline profile generator (startup performance)
├── buildSrc/                 build logic shared by the modules
├── gradle/                   Gradle wrapper and version catalog (libs.versions.toml)
├── config/                   static analysis: detekt.yaml, android-lint.xml
├── .github/                  workflows, issue and pull request templates, release notes template, images
├── CHANGELOG.md              changes per release
├── FORK.md                   origin, license and GPL-2.0 change notice
├── README.md, LICENSE
└── build.gradle.kts, settings.gradle.kts, gradle.properties, gradlew, gradlew.bat, .editorconfig
```

## Inside a module

| Folder | Content |
|---|---|
| `src/main/java` or `src/main/kotlin` | Source code (Kotlin, plus the remaining Java files in `app`) |
| `src/main/res` | Android resources: `drawable`, `layout`, `values`, `font`... |
| `src/main/AndroidManifest.xml` | Manifest |
| `src/debug`, `src/release` | Code and resources of one build type only (the codec benchmark lives in `debug`) |
| `src/test/kotlin` | Unit tests, mirroring the package structure |
| `build.gradle.kts` | The module's build script |

## Packages in `app`

| Package | Content |
|---|---|
| `auth` | Servers, accounts, sign in |
| `data` | Repositories, models, services |
| `di` | Koin modules (dependency injection) |
| `integration` | Android TV integration: home-screen channels, screensaver (dream), Shield-specific hints |
| `preference` | App preferences and their constants |
| `ui` | Screens: browsing, details, home, live TV, playback, settings, search... |
| `update` | Built-in updater from GitHub Releases |
| `util` | Helpers: device profile, SDK queries, images |

## Naming conventions

- **Kotlin and Java files:** PascalCase, named after their main declaration (`TrackPreselection.kt`); files of
  top-level functions use camelCase (`deviceProfile.kt`), as upstream does. Java logic added by the fork goes in a
  `*Helper.kt` companion of the Java file.
- **Resources:** snake_case. The fork's own resources carry an `velella_` prefix (`ic_velella_lock.xml`,
  `dimens_velella_osd.xml`, `velella_card_progress`), so they stand apart from upstream's.
- **Leanback overrides:** files named exactly like a Leanback resource (`lb_*`) replace the library's version; they look
  unused to Android lint but are not.
- **Strings:** upstream's `values*/strings.xml` stay as they are; Velella's strings live in
  `values/strings_velella.xml` (English) and `values-it/strings_velella.xml` (Italian), with the same keys in the same
  order.
- **Tests:** `<Subject>Test.kt` with kotest `FunSpec`, in the package of the code they test.
- **Workflows:** `app-*.yaml` for checks on every push, `velella-release.yaml` for releases.
- **Formatting:** `.editorconfig`: tabs, lines up to 140 characters, no wildcard imports.
