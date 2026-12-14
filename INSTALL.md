# Install Engivaro Early Access

Build 44 requires an ARM64 Android device running Android 7.0 or later. Production validation used Android 12. APK and native library alignment passed, and ARM64 16 KiB runtime compatibility remains unverified.

1. Download `Engivaro-v1.0.2-arm64.apk` and `SHA256SUMS` from the [v1.0.2 Early Access release](https://github.com/soumalya-9/engivaro/releases/tag/v1.0.2).
2. Verify SHA-256. On Windows, run `Get-FileHash .\Engivaro-v1.0.2-arm64.apk -Algorithm SHA256`. On macOS or Linux, run `shasum -a 256 Engivaro-v1.0.2-arm64.apk`. Compare the result with the attached checksum.
3. Open the APK and confirm installation in Android. If prompted, allow installation from the app opening the file. You can turn that permission off afterward.
4. Open Engivaro. Onboarding is optional and no account is required.

## Updating in place

Export and verify a full backup with PDFs from **Settings → Backup and restore**. Keep separate copies of AI model files. Open the new APK while the production-signed app is still installed, and accept Android's update prompt. The in-place update from production-signed 1.0.1 was verified. Installed-model retention remains unverified.

## Backups and migration

Engivaro 1.0.2 encrypts new exports by default. Enter and confirm a backup password privately and store it separately. To check a backup, choose it in **Backup and restore**, unlock it if prompted, inspect the preview, and cancel. Legacy unencrypted archives remain readable and restorable. Keep them private. Backups exclude AI model weights. Cross-device encrypted restoration remains unverified.

A debug-signed build uses a different signer. Before removing one, keep two private verified copies of a full backup with PDFs outside the app. Removing the app erases private storage. After installing the signed release, choose the backup, review the preview and explicitly confirm restoration. Reopen the app to check your records and reimport models separately.

If Play Protect blocks installation, leave it enabled and report the exact warning, Android version and APK source. Use only the official GitHub download.
