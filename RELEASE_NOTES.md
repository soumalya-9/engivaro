# Engivaro v1.0 Early Access

Engineer your future.

Engivaro is a free engineering student workspace for Android. It includes scientific and engineering calculators, unit conversion, a formula library, circuit simulation, academic tools, notes and PDF reading, and optional on-device AI. It works without an account. AI model weights are available separately.

## Download and install

This candidate is version `1.0.0-rc.1`, build `42`, for ARM64 Android 7.0 and later. Its verified device was a Redmi Note 9 Pro Max running Android 12. The APK is 44.34 MiB.

- APK: `Engivaro-v1.0.0-rc.1-arm64.apk`
- SHA-256: `62828f2cb3c76f5209f6d820107e177601db57d15ceefb26d340a2b3b30312da`
- Signing certificate SHA-256: `d8e1546dad52bda4208d978a94d3a4431a78f608f20c7b89649ee9ebe98a1d6d`

If you use a debug-signed Engivaro test build, export a full backup with PDFs and verify it before removing the old app. Android requires a compatible signer to update the same app in place. Keep the backup outside Engivaro's private storage and keep separate copies of any AI models you wish to reimport. Manual backups are unencrypted.

## Known limitations for v1.0

- Automatic timetable recognition failed in the production build. Use **Schedule** to add or edit classes manually.
- Scanned-document OCR did not extract readable text from the validation fixture. The tested text-based PDF rendered and was indexed successfully. For scans, use an existing text-based copy or add the relevant text as a note. OCR fixes are planned for v1.0.1.
- The ARM64 native libraries and APK passed 16 KiB alignment checks. Runtime compatibility on an ARM64 Android device with 16 KiB pages is unverified.
- Manual TalkBack speech and focus checks are deferred and remain unverified.

## Privacy and credits

See the accompanying privacy notice and third-party licence texts. The APK bundles Bouncy Castle 1.87. An in-app licence heading still says 1.72.

- Created by Soumalya Gantait.
- © 2026 Soumalya Gantait.
- Contact engivaro@outlook.com.
