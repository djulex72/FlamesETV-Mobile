# Flames eTV Mobile

Free IPTV player for Android phones and tablets (touch-first), based on the open-source [OwnTV Mobile](https://github.com/ahXN00/OwnTV_Mobile) by ahXN00 and its contributors.

Flames eTV Mobile is free to use and share. It is not for sale. The Android TV version is here: [FlamesETV](https://github.com/djulex72/FlamesETV).

## What is this

Flames eTV Mobile is a modified version of OwnTV Mobile v1.1.3 with its own name, logo and look. It supports Live TV with EPG, Movies and Series from your own IPTV playlist.

**Flames eTV does not provide any channels or content.** You need your own playlist from your own provider.

## Changes compared to OwnTV Mobile

- New name, logo, icons and splash screen
- New application ID: `com.flames.etv.mobile` (installs next to the TV version)
- Updates come from this repository's releases
- Telegram card removed from the About screen

All other parts come from OwnTV Mobile and its core libraries, unchanged.

## Install

Download the latest APK: [FlamesETV-Mobile.apk](https://github.com/djulex72/FlamesETV-Mobile/releases/latest/download/FlamesETV-Mobile.apk) and open it on your phone or tablet (allow installs from unknown sources if asked).

On a device with the Downloader app (for example an Android TV box) you can enter the code **7520440** instead.

## Movie and series posters (TMDB key)

Posters and descriptions come from TMDB. The app does not include a TMDB key, so each user adds their own free key once:

1. Create a free account at [themoviedb.org](https://www.themoviedb.org) and request an API key (Settings > API).
2. In the app open **Settings > Content & metadata > Metadata (TMDB) > Get advanced TMDB info**.
3. Enter the **API key (v3)** and save.

This product uses the TMDB API but is not endorsed or certified by TMDB.

## Build from source

Requirements: Android Studio, JDK 17+.

1. Clone this repository.
2. Open it in Android Studio and let Gradle sync.
3. Build the `standard` flavor (ARM, for real devices): `gradlew assembleStandardDebug`. The `x86_64` flavor is for the emulator only.

## License

Flames eTV Mobile is licensed under the **GNU General Public License v3.0**, the same as OwnTV Mobile. See [LICENSE](LICENSE).

- Copyright of the original code remains with OwnTV's authors and contributors.
- The complete source code of this version is in this repository.
- Fonts keep their own licences (see `extras/font-licenses`).
- The flame logo is the property of the Flames eTV author.
