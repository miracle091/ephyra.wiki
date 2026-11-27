What Velella changes compared with the official Jellyfin for Android TV app. For the version that brought each change,
see the [changelog](https://github.com/miracle091/velella/blob/velella/main/CHANGELOG.md).

## No Google services

- No Google Play Services, Firebase, Play Core or Cast SDK. A build check fails if one ever enters the dependencies,
  so the same APK runs on stock Shield software and on GMS-free builds.
- Updates come from GitHub Releases through the built-in updater, not from a store.

## Built for the Shield

- Android 11 (minSdk 30) or later, ARM only: arm64-v8a, plus armeabi-v7a for the 32-bit Shield TV 2019 tube.
- A baseline profile lets Android compile the startup code ahead of time, sideloaded APKs included.
- R8 strips debug logging from release builds.

## Playback

- Hardware video decoders come first. For H.264, HEVC, VP9 and Dolby Vision the software decoders are skipped when a
  hardware one exists, so a failing decoder ends in an error instead of a stuttering software decode.
- Software decoders are off by default: AV1, which no Shield decodes in hardware, is transcoded by the server. With
  them on, software AV1 is capped at 1080p.
- Refresh-rate switching is on by default ("Scale on device", so the Shield can still upscale) and keeps the native
  resolution.
- The playback buffer is capped at a quarter of the app's memory (48–192 MB).
- The player's top panel shows how the server delivers the stream (direct play, direct stream, transcoding) and why it
  converts.
- Audio and subtitle menus list the tracks in your preferred languages first; the details screen has Audio and
  Subtitles buttons whose choice goes with the first playback request; the next episode keeps the same tracks.
- Audio: bitstream for every format the output can pass through, even with "Prefer FFmpeg for audio"; AC3/E-AC3
  before AAC when the server converts audio; DTS core follows the DTS setting.
- Dolby Vision profile 7 is sent as HDR10 on displays without Dolby Vision; an "Out-of-spec Dolby Vision" override
  exists (off by default).
- Rotated videos in MKV, TS or WebM and Blu-ray transport streams (`.m2ts`) go through the server, which handles them.
- The skip button for intros stays 15 s (configurable), dims after 3 s and can be called back while the segment lasts.
- "Stop at the end of the season" (off by default) keeps autoplay inside the season.
- A video paused for 2 minutes shows a long pause screen with its progress instead of the screensaver.

## Live TV

- Live player with a LIVE badge, channel number, a seek bar over the programme on air and a "Next:" line.
- Failed or stuck live streams are retried before giving up.
- The Live TV screen is laid out like the home: a spotlight of the programmes on air (an "On air" tag with the time left,
  channel, Watch and Details) that moves on when a programme ends, then "TV and recordings" (guide, recordings,
  scheduled, recorded series), favourite channels and recordings.
- Guide with rounded cells, quarter-hour minimum cells, the programme on air in a lighter cell that fills as it goes with
  an "On air" tag and the time left, past programmes faded, scrolling long names; it updates each minute and moves on
  by itself at each half hour; optional "Restore last channel".
- Live TV recordings can be deleted (when the server allows it); library media can never be deleted from the app.

## Interface

- Velella design system: night blue backgrounds, one accent colour, a solid white focus, pill-shaped buttons and
  rounder cards, in the Dark, Black (OLED), Abyss, Coral and Medusa themes, with a separate accent colour setting.
- The Atkinson Hyperlegible font, designed for reading from a distance.
- Home: a full-width spotlight with the newest unwatched films and series (logo or scrolling name, overview, Play,
  Details and Favorite as icon buttons in a fixed place, dashes that fill as each title's time passes), a lighter default
  set of rows (Libraries, Continue watching, Next episode, Latest) ending with a "See all" card, cards that fill a row,
  32dp margins, no backdrops behind the rows; the Live TV recordings folder is not listed among the libraries.
- Library cards show a title's backdrop, photo libraries a photo, Live TV a channel logo.
- Details: tagline, info row with ratings, a "Next" card on series, compact cast cards, an optional compact episode
  list.
- Settings in a two-pane panel.
- A minimal clock screensaver that moves against burn-in.
- "Blur unwatched episodes" (off by default) hides spoilers on episode cards.

## Memory

- The image memory cache is sized at 15% of the app's memory class; images are requested at display size.
- Screens tie their background work to their lifecycle, so it stops when the screen closes.
- Home-screen channels and Watch Next are off by default, so the background worker makes no server calls for them.

## Identity

- The app is called Velella, with its own logo, and installs next to the official app (`com.velella.app`).
- The server sees the client as Velella; per-library view settings are saved under the client id `velella`.
- About → Licenses lists every bundled library, including native ones (FFmpeg, libass and its dependencies).
- The interface keeps every language of the official app; Velella's own texts are in English and Italian.
