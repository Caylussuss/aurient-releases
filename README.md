# Aurient Android releases

This public repository hosts downloadable Aurient Android APK releases. Each version lives at `android/v<version>/aurient.apk` (for example, `android/v1.2.3/aurient.apk`).

## Upload a new APK using GitHub's website

1. Open [Caylussuss/aurient-releases](https://github.com/Caylussuss/aurient-releases).
2. Open the `android/` folder.
3. Select **Add file → Create new file**.
4. In the filename field, enter `v<version>/.gitkeep` (for example, `v1.2.3/.gitkeep`). This creates the version folder. Use the exact same version as the Android APK's version name.
5. Commit the new file to `main`.
6. Open the new `android/v<version>/` folder.
7. Select **Add file → Upload files**.
8. Drag the APK into the upload area, or choose it from your device.
9. Make sure the uploaded file is named exactly **`aurient.apk`**. Rename the APK to `aurient.apk` before uploading if necessary.
10. Confirm the destination path is exactly **`android/v<version>/aurient.apk`**. The folder must be named `v` followed by the version, and must match the version in the app's release record.
11. Enter a commit message such as `Upload Android v1.2.3`, then choose **Commit changes** to `main`.

Do not upload the APK directly into `android/`, and do not use a different APK filename.

## Download URL

Use this direct-download URL pattern in Aurient:

`https://github.com/Caylussuss/aurient-releases/raw/main/android/v<version>/aurient.apk`

Replace `<version>` with the folder version, without angle brackets. Example:

`https://github.com/Caylussuss/aurient-releases/raw/main/android/v1.2.3/aurient.apk`
