# Engivaro v1.0.1 Early Access

## What changed

- Restored offline OCR in the production Android build for scanned timetable PDFs and scanned pages in Study.
- Improved timetable recognition for merged periods, weekday-column grids, parallel lab groups and repeated pages. Review the preview, correct uncertain labels or times, and select your group before saving.
- Added **Check for updates** in Settings and optional automatic checks while Engivaro is open. Eligible updates show release notes and open the official GitHub download when you choose it. Android asks you to confirm installation.

## Download and install

Version **1.0.1**, build **43**, is a **44.41 MiB** APK for ARM64 devices running Android 7.0 or later. An in-place update from production-signed RC1 passed on a Redmi Note 9 Pro Max running Android 12. The verified backups matched across academic data, settings, the PDF and the saved AI conversation. Export a fresh backup before updating. Debug-signed builds require a separate backup and migration procedure. [Installation guide](https://github.com/soumalya-9/engivaro/blob/main/INSTALL.md)

- APK SHA-256 `519b30f8dd1434354f44f971a5f74f0e301cc4dfaa30562b88ce3230c77e11f8`
- Production signing certificate SHA-256 `d8e1546dad52bda4208d978a94d3a4431a78f608f20c7b89649ee9ebe98a1d6d`

## Early Access limitations

- QA matched all 31 expected weekday and time slots across six synthetic timetable PDFs. The signed app recognised both 3–5 PM lab alternatives in a scanned fixture and indexed an image-only page in Study. Subject, room and group labels can still need correction, especially on poor scans and irregular layouts.
- Offline AI inference ran in the signed build. AI answers can be wrong. Use the deterministic calculators for numerical results. Retention of already-installed AI models during an update remains unverified. Backups exclude model weights, so keep your model files separately.
- The signed app handled GitHub rate limiting. A successful live release metadata response inside the signed app remains unverified. Version filtering and the official download handoff were tested separately. GitHub lists this release as Early Access. The checker filters offers by the installed version's channel, so use the GitHub release page to find later Early Access builds.
- The APK and native libraries passed 16 KiB alignment checks. ARM64 runtime compatibility on a 16 KiB device remains unverified.
- Manual TalkBack speech and focus validation is deferred.
- A Play Protect warning was reported for the previous release. Its status for this build remains unverified.

[Privacy notice](https://soumalya-9.github.io/engivaro/privacy/) · [Previous Early Access release](https://github.com/soumalya-9/engivaro/releases/tag/v1.0.0-rc.1)
