# TALI Guide website

The download page for **TALI Guide**, the tour guide's Android app for TALI
climber trackers (BSIT capstone project).

- Website: https://canedoalbert6-droid.github.io/tali-guide/
- Download the newest app: https://github.com/canedoalbert6-droid/tali-guide/releases/latest/download/TALI-Guide.apk

This repository holds only the website and the app releases. The app's
source code is kept private.

## Publishing a new version of the app

1. In the app project, raise the version in `pubspec.yaml` (for example
   `1.0.2+3`: the number after `+` must go up every time) and in
   `lib/app_version.dart`.
2. Build it: `flutter build apk --release`
3. Copy `build/app/outputs/flutter-apk/app-release.apk` and rename the copy
   to **`TALI-Guide.apk`** (the website's download button uses this name).
4. Publish the release (from the folder with the renamed file):

   ```
   gh release create v1.0.2 TALI-Guide.apk --repo canedoalbert6-droid/tali-guide --title "TALI Guide 1.0.2" --notes "- First change
   - Second change"
   ```

The website updates by itself: the download button always gets the newest
release, and the version, size, date and "What's new" list are read from
it. Write the notes as `- ` lines; they become the "What's new" list.

Always sign with the same key (the app project's `android/key.properties`),
so phones can install the update over the old version and keep their hikes.

## Fonts

Overpass and Source Serif 4, under the SIL Open Font License (see
`assets/fonts/`).
