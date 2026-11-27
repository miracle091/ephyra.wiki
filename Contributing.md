## Reporting problems

Open an issue in [this repository](https://github.com/miracle091/velella/issues) with the Velella version (Settings →
About), the Shield model, the server version and what you did. For playback problems, the play method shown in the
player's top panel and the media info of the file help a lot.

## Code changes

- Write new code in Kotlin. In a Java file, put new logic in its `*Helper.kt` companion.
- Follow `.editorconfig` (tabs, 140 columns, no wildcard imports) and the [Project structure](Project-structure)
  conventions.
- Never add Google Play Services, Firebase, Play Core, Cast SDK or other closed-source dependencies: the build fails if
  one appears. New dependencies must be compatible with the GPL-2.0.
- Detect hardware features at runtime (`MediaCodecList`); hardcode only known device quirks.
- Prefer server transcoding over software decoding on the device.
- Add user-visible texts to `strings_velella.xml` in English and Italian; never edit `strings.xml`.
- Add a kotest test for logic changes.
- Run the full check before committing: `./gradlew assembleDebug detekt lint test`. Fix the code; do not loosen
  `config/detekt.yaml` or `config/android-lint.xml`.

## Commits

- Prefix every commit with `velella:` and write the title in the imperative: `velella: Fix the guide background after
  the player`. The prefix keeps the fork's commits apart from upstream history.
- Keep one change per commit.
- Add the change to the `[Unreleased]` section of `CHANGELOG.md` in the same commit, under Added, Changed, Deprecated,
  Removed, Fixed or Security.

## Releases

1. Move the `[Unreleased]` entries of `CHANGELOG.md` under a new `[x.y.z] - YYYY-MM-DD` heading and add its compare link.
2. Bump the version, commit, and push a `vX.Y.Z` tag: the release workflow builds, signs and publishes it, with
   release notes made from `.github/release-template.md` and the version's changelog section.

Existing tags are never moved or rewritten.

## License

Velella's own changes are licensed under the GPL-2.0 or, at your option, any later version. By contributing you agree
to license your changes under the same terms.
