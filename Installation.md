## Requirements

- An NVIDIA Shield TV (2015, 2017, 2019 or 2019 Pro) with Android 11 (Shield Experience 9), or a GMS-free AOSP or
  LineageOS build for it. Other ARM Android TV devices with Android 11 or later may work but are not tested.
- A Jellyfin server, version **12.0 or newer** (since Velella 0.5.0). If the server is too old, the app says which
  version it needs.

## Install

Velella is installed by sideloading only: it is not on Google Play, F-Droid or any other store.

1. Download `velella-v<version>.apk` from [Releases](https://github.com/miracle091/velella/releases). Each release also
   lists the SHA-256 checksums.
2. Install it with a file manager on the Shield, or over ADB from a computer:

   ```shell
   adb install velella-v<version>.apk
   ```

The package name is `com.velella.app`, so Velella installs **next to** the official Jellyfin app instead of replacing it.
Logins and settings do not carry over between the two apps.

Releases are signed with the fork's own key: Android will not install a Velella APK over the official app, or the
other way round.

## Updates

- **Built in:** Settings → About → Check for updates downloads the latest release and installs it after the system's
  confirmation. A daily check (on by default, can be turned off in Settings → About) shows a notice on the home screen
  when a new version is out. No Google Play involved.
- **Obtainium:** add `https://github.com/miracle091/velella` to [Obtainium](https://github.com/ImranR98/Obtainium) to
  get updates from the same GitHub releases.

What each version changed is in the [changelog](https://github.com/miracle091/velella/blob/velella/main/CHANGELOG.md).

## Debug builds

Builds made with `./gradlew assembleDebug` use the id `com.velella.app.debug`, so they install next to a release
build. See [Building](Building).
