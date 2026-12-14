# SportyBot for Android - releases

Public download and update channel for the SportyBot Android app. The app's
source code is private; this repository only hosts release APKs.

## Install

1. Open the [latest release](../../releases/latest) and download the `.apk`.
2. Open the file. Android asks once for permission to install apps from your
   browser/file manager - allow it, then confirm the install.
3. If an older SportyBot is installed, the new APK updates it in place. Uninstall
   only if Android rejects the signature (that means it was built with a
   different key).

## Updates

Installed copies of SportyBot 2.1.1 and newer check this repository's latest
release automatically and offer an **Update** button in the app header. The APK
is verified with SHA-256 when GitHub publishes a digest, then installed over the
existing app, so slots and settings are kept.

Android always shows its own install confirmation for sideloaded apps; that
cannot be skipped.

## Notes

- Every APK here is signed with the same release key, so updates install in
  place. Do not install SportyBot builds from anywhere else.
- Not distributed through Google Play.
- Tags follow the app version: `v2.1.1` -> versionName 2.1.1.
