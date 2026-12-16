# Aurient Android releases

This public repository hosts downloadable Aurient Android APK releases. Each version lives at `android/v<version>/aurient.apk` (for example, `android/v1.2.3/aurient.apk`).

## Upload a new APK using GitHub's website

1. Open the [android folder](https://github.com/Caylussuss/aurient-releases/tree/main/android).
2. Select **Add file → Upload files**.
3. Drag your APK into the upload area, or choose it from your device.
4. Before committing, make sure the uploaded file is named exactly **`aurient.apk`**. Rename it before upload if necessary.
5. Create the destination folder as **`v<version>`**, matching the version exactly (for example, `v1.2.3`). Do not put the APK directly in `android/`.
6. Confirm the final path is **`android/v<version>/aurient.apk`**.
7. Enter a commit message such as `Upload Android v1.2.3`, then choose **Commit changes** to `main`.

The version folder and the version in the app's release record must match. Keep the filename exactly `aurient.apk`.

## Download URL

Use this direct-download URL pattern in Aurient:

`https://github.com/Caylussuss/aurient-releases/raw/main/android/v<version>/aurient.apk`

Replace `<version>` with the folder version, without angle brackets. Example:

`https://github.com/Caylussuss/aurient-releases/raw/main/android/v1.2.3/aurient.apk`

