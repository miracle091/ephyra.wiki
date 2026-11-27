### Does Ephyra replace the official Jellyfin app?

No. It has its own package name (`com.ephyra.app`) and signing key, so both apps can be installed side by side. Logins
and settings are not shared between them.

### Is this the Ephyra for phones and tablets?

No. [midasvo/ephyra](https://github.com/midasvo/ephyra) is a different Jellyfin client with the same name, a fork of
Findroid for phones, tablets and Android TV. This app is a fork of the official Jellyfin for Android TV app, made only
for the NVIDIA Shield TV, and is being renamed to **Velella** so the two are no longer confused. The two apps have
different package names and install side by side.

### Which server version do I need?

Jellyfin server 12.0 or newer, since Ephyra 0.5.0. Older servers cannot connect.

### Does it work on devices other than the Shield TV?

It may run on other ARM Android TV devices with Android 11 or later, but they are not tested, and some defaults
(hardware decoders first, software decoders off) assume a Shield. x86 devices are not supported.

### Does it need Google Play Services?

No. Ephyra contains no Google services, so it works on GMS-free AOSP and LineageOS builds too.

### Why is it not on Google Play or F-Droid?

Ephyra is distributed only through GitHub Releases. Install it by sideloading and update it from Settings → About or
with Obtainium; see [Installation](Installation).

### Why does an AV1 video get transcoded?

No Shield TV has a hardware AV1 decoder. Software decoders are off by default, so the server transcodes AV1. You can
turn software decoders on in the playback settings; software AV1 is then capped at 1080p.

### Dolby Vision plays as HDR10 on my TV. Why?

The Shield's Dolby Vision profile 7 handling applies only when the display reports Dolby Vision. On an HDR10 display the
stream is sent as HDR10. The "Out-of-spec Dolby Vision" setting overrides this. Dolby Vision is a feature of the 2019
Shield models only.

### Can I delete films or episodes from the app?

No. Only live TV recordings can be deleted, and only when the server allows the user to.

### Where do I report a bug?

In [this repository's issues](https://github.com/miracle091/ephyra/issues). The Jellyfin project does not support this
fork, so please do not report Ephyra problems there.

### How do I improve a translation?

The interface's translations come from the official app. Ephyra's own texts exist in English and Italian; other
languages show them in English.
