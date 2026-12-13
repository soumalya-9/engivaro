# Install Engivaro Early Access

You need an ARM64 Android device running Android 7.0 or later. The APK was tested on Android 12. Runtime compatibility on ARM64 devices with 16 KiB memory pages is unverified.

1. Download `Engivaro-v1.0.1-arm64.apk` and `SHA256SUMS` from the [1.0.1 Early Access release](https://github.com/soumalya-9/engivaro/releases/tag/v1.0.1).
2. Check the APK checksum. In Windows PowerShell, run `Get-FileHash .\Engivaro-v1.0.1-arm64.apk -Algorithm SHA256` and compare the result with `SHA256SUMS`. On macOS or Linux, use `shasum -a 256 Engivaro-v1.0.1-arm64.apk`.
3. Open the APK on Android. If prompted, allow installation from the app you used to open the file, then install Engivaro. You can turn that permission off afterward.
4. Open Engivaro. Onboarding is optional and the app works without an account.

## Updating from production-signed RC1

Export a fresh full backup with PDFs. Keep separate copies of any AI model files. Open the 1.0.1 APK and accept Android's update prompt while RC1 is still installed. Backed-up records were preserved in the Redmi update test. Installed-model retention remains unverified.

If Play Protect blocks installation, leave it enabled and report the exact warning, Android version and APK source. Use only the official GitHub download.

## Moving from a debug-signed test build

Android requires a compatible signer for in-place updates. Before removing a debug-signed Engivaro installation, export a full backup from **Settings → Backup and restore** with **Include PDF files** enabled. Keep two private copies outside Engivaro and verify that the current app opens the restore preview. Cancel the preview after checking it. Removing the old app erases its private storage.

Install Early Access, then choose the verified archive from **Backup and restore**, inspect the preview, and confirm restoration. Check your records after reopening the app. Keep any AI model files separately for reimport. Backups are unencrypted and do not contain model weights.
