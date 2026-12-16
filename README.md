# Aurient Android releases

This public repository hosts Android installer releases. The app reads the release manifest directly from GitHub; Supabase is not used for APK hosting or release metadata.

## Publish a new release (click-by-click)

1. Open [Caylussuss/aurient-releases](https://github.com/Caylussuss/aurient-releases).
2. Open the `android` folder.
3. Click **Add file** → **Create new file**.
4. Enter `vX.Y.Z/.gitkeep` (replace `X.Y.Z` with the release version).
5. Click **Commit changes** to create the version folder.
6. Open the new `android/vX.Y.Z` folder.
7. Click **Add file** → **Upload files**.
8. Select the APK from your computer and rename the uploaded file to exactly `aurient.apk`.
9. Click **Commit changes**.
10. Open `android/latest.json` and click the pencil **Edit this file** button.
11. Update `version_name` to the release name, increase `version_code` to the Android APK's integer versionCode, set `apk_url` to the matching direct-download URL below, and update `notes`.
12. Click **Commit changes**. The app checks this manifest for a newer Android release.

## Manifest format

```json
{
  "version_name": "1.0.0",
  "version_code": 1,
  "apk_url": "https://github.com/Caylussuss/aurient-releases/raw/main/android/v1.0.0/aurient.apk",
  "notes": ""
}
```

## Direct download URL pattern

`https://github.com/Caylussuss/aurient-releases/raw/main/android/vX.Y.Z/aurient.apk`

Replace `X.Y.Z` with the folder's version. The GitHub `raw` URL redirects to the binary download. Keep the manifest URL and uploaded folder version in sync.
