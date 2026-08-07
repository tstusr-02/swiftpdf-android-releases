# SwiftPDF for Android — Releases

This repo exists only to host public release downloads for SwiftPDF's
in-app updater. It contains no source code.

Source: https://github.com/tstusr-02/swiftpdf-android (private)

## Release convention

- **Tag** = the app's `versionCode` (a plain integer), e.g. `6`.
- **Asset** = the release APK, `app-release.apk`.
- Published by the source repo's `.github/workflows/release.yml` on
  every `v*` tag push.

The app checks `GET /repos/tstusr-02/swiftpdf-android-releases/releases/latest`
(no auth needed — this repo is public) and compares the tag against
its own `BuildConfig.VERSION_CODE`.
