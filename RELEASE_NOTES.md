# Engivaro v1.0.2 Early Access

Android build **44** · **41.08 MiB** · ARM64 · Android 7.0 or later

- **Encrypted backups by default.** New local exports use password-protected AES-256-GCM. Older unencrypted backups remain supported, and restoration requires preview and confirmation. Keep your password and any local model files separately.
- **Bounded PDF processing.** File-size, page, image, temporary storage and time limits reduce resource exhaustion risk. Signed-build testing confirmed offline timetable OCR, both 3–5 PM lab alternatives in the representative scan, and indexing of a scanned Study page.
- **Offline AI safeguards.** Model imports check GGUF metadata, tensor bounds, file size and available memory before native loading. Structured calculator proposals are validated and require your approval. AI explanations may be inaccurate.
- **Updater safeguards.** Engivaro checks release metadata and download links against the official GitHub repository. Downloads use a browser and Android's installation confirmation.

An in-place update from signed v1.0.1 build 43 preserved all compared backup payloads on the Android 12 test handset. The signed build exported an encrypted archive and passed incorrect-password, tamper and legacy-preview checks. Full encrypted and legacy restoration was exercised with disposable data in optimized QA. [Installation and backup guide](https://github.com/soumalya-9/engivaro/blob/v1.0.2/INSTALL.md) · [Privacy notice](https://soumalya-9.github.io/engivaro/privacy/)

## Early Access limitations

- Native PDF and GGUF processing still runs under the app's UID. Native process isolation and a hard native model-load deadline remain open.
- Cross-device encrypted restoration remains unverified. Installed model retention and real offline generation on this signed build were not verified. Optimized QA exercised offline inference. Review AI answers and correct OCR results before relying on them.
- The signed app handled GitHub rate limiting. Successful live update retrieval and the browser download handoff remain unverified. You can download the APK directly from this release.
- The APK and native libraries passed 16 KiB alignment checks. Actual ARM64 16 KiB runtime compatibility remains unverified.
- Manual TalkBack speech and focus validation is deferred. The previously reported Play Protect warning has not been confirmed resolved. Keep Play Protect enabled.

Verify the APK with the attached `SHA256SUMS` before installing.
