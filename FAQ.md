### Does Velella replace the official Jellyfin app?

No. It has its own package name (`com.velella.app`) and signing key, so both apps can be installed side by side. Logins
and settings are not shared between them.

### Wasn't this app called Ephyra?

Yes, up to version 0.5.0. It was renamed to Velella so it is not confused with
[midasvo/ephyra](https://github.com/midasvo/ephyra), a different Jellyfin client for phones, tablets and Android TV
(a fork of Findroid). The rename came with a new package name, `com.velella.app`, so Velella installs as a new app
next to Ephyra: sign in again, set it up, then uninstall Ephyra.

### Which server version do I need?

Jellyfin server 12.0 or newer, since Velella 0.5.0. Older servers cannot connect.

### Does it work on devices other than the Shield TV?

It may run on other ARM Android TV devices with Android 11 or later, but they are not tested, and some defaults
(hardware decoders first, software decoders off) assume a Shield. x86 devices are not supported.

### Does it need Google Play Services?

No. Velella contains no Google services, so it works on GMS-free AOSP and LineageOS builds too.

### Why is it not on Google Play or F-Droid?

Velella is distributed only through GitHub Releases. Install it by sideloading and update it from Settings → About or
with Obtainium; see [Installation](Installation).

### Why does an AV1 video get transcoded?

No Shield TV has a hardware AV1 decoder. Software decoders are off by default, so the server transcodes AV1. You can
turn software decoders on in the playback settings; software AV1 is then capped at 1080p.

### Dolby Vision plays as HDR10 on my TV. Why?

The Shield's Dolby Vision profile 7 handling applies only when the display reports Dolby Vision. On an HDR10 display the
stream is sent as HDR10. The "Out-of-spec Dolby Vision" setting overrides this. Dolby Vision is a feature of the 2019
Shield models only.

### How do trailers play?

In the app, through [Invidious](https://docs.invidious.io/), never through YouTube. The trailer button asks your own
Invidious instance first, if you set one in Settings > Playback > Trailers, then the public instances. Public instances
are few and often down, so a trailer may not play without your own. Nothing is fetched until you press the button. Local
trailers play from your server as before, and come first: when an item has one, Invidious is never asked. To have them
for the whole library, download them next to the media with a tool such as [Trailarr](https://nandyalu.github.io/trailarr/)
(it needs Radarr or Sonarr). Trailers hosted on other sites are not shown.

### Can I delete films or episodes from the app?

No. Only live TV recordings can be deleted, and only when the server allows the user to.

### Where do I report a bug?

In [this repository's issues](https://github.com/miracle091/velella/issues). The Jellyfin project does not support this
fork, so please do not report Velella problems there.

### How do I improve a translation?

The interface's translations come from the official app. Velella's own texts exist in English and Italian; other
languages show them in English.
