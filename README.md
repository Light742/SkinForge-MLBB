# SkinForge MLBB — over-the-air updates

This public repository hosts the update manifest and signed release assets used
by the SkinForge MLBB Android app's built-in updater.

## Update manifest

```text
https://raw.githubusercontent.com/Light742/SkinForge-MLBB/main/update.json
```

`update.json` is fetched by the app on launch (and from **Home → App updates**).
If `versionCode` is newer than the installed app, the app offers a one-tap
download and hands the APK to Android's package installer. The app verifies:

- SHA-256 of the downloaded APK;
- package name and versionCode;
- signing certificate matches the installed app.

## Publishing a new version

1. Build a signed APK with a higher `versionCode` using the same release key.
2. Create a GitHub release whose tag is `v<versionName>` and upload the APK
   asset using the filename `SkinForge-MLBB-<versionName>.apk`.
3. Update `update.json` with the new version, asset URL, SHA-256, size and notes.
4. Existing apps will find it on the next launch or manual check.

The app shares the release signing certificate
`SHA-256 f3f014eb2ca7c4f1cf7247b240dd4749135ea704f1395d579a2ba7c36673258a`.
