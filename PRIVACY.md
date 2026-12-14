# Engivaro privacy notice

Effective date — 15 December 2026. Applies to Engivaro v1.0.2.

## What stays on your device

Engivaro is maintained by Soumalya Gantait. It works without an account. If you provide a student name, engineering branch or semester, Engivaro stores that information on your device. It also stores your timetable, attendance, grades, calculator history, saved circuits, notes, PDFs, preferences, AI conversations and installed models locally. Engivaro uses these records to provide the tools you choose and to restore your work when you reopen the app.

You can remove study materials, conversations and installed models in the app. Study items in Trash remain recoverable until permanently deleted. Android's Clear storage option or removing the app clears its private storage. Files you exported or shared can remain at their destination.

## Offline AI, OCR and optional network access

AI answers, document extraction, OCR, search and indexing run on your device. Engivaro has no cloud inference service and does not send prompts, document text or OCR inputs and outputs to one. Google states that ML Kit processes OCR inputs and outputs on the device. When connected, the SDK may check for updates and compatibility information and send diagnostics and usage information to Google. Google's disclosure for bundled ML Kit features describes device and app information, per-installation identifiers, operation timings, input and output sizes, and error codes. [Google ML Kit terms and privacy](https://developers.google.com/ml-kit/terms) · [ML Kit data disclosure](https://developers.google.com/ml-kit/android-data-disclosure)

Optional model downloads start when you choose to download a model. They use HTTPS and contact Hugging Face or its download infrastructure, which can receive normal request information such as your IP address and the requested file. Engivaro checks each curated model download against the file size and SHA-256 digest listed in the app. You can also import a local model and use an installed model offline. [Hugging Face privacy policy](https://huggingface.co/privacy)

When the app is open and online, Engivaro checks the public GitHub releases API for updates. Automatic checks are enabled by default and can be turned off in Settings. You can also check manually. GitHub receives standard network information such as your IP address and the request metadata. Engivaro compares your installed version and device architecture locally. It does not send either value, your academic records, documents or AI conversations to GitHub for update checks. If you choose to download an update, your browser opens the official GitHub APK link and Android asks you to confirm installation. [GitHub Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement)

## Backups and sharing

Manual backups can contain academic records, notes, settings and saved AI conversations. You choose whether to include PDF files. Downloaded models and document indexes stay outside the backup.

Engivaro encrypts new backups by default using AES-256-GCM and the password you choose. Password verification and encryption take place on your device. Engivaro does not store your backup password, and it cannot recover a forgotten password. You can choose an unencrypted export, and you can still restore older unencrypted backups. Anyone with access to an unencrypted archive can read it.

Engivaro verifies the backup and shows a preview before asking you to confirm replacement of your records. It keeps a temporary local recovery copy during restoration. Engivaro configures Android to exclude its private data from Android-managed backup and device transfer.

You choose where to save or share files. If you choose an online file provider or another app, that provider handles the transferred content under its own terms. Email and Instagram links open the relevant app or website when you select them. If you email Engivaro, the recipient receives your address and the information you choose to send so they can respond.

## Reminders and questions

Class reminders are scheduled on the device. Engivaro uses notification and alarm permissions for delivery and restores scheduling after device restart where Android allows it. Internet permission supports update checks, optional model downloads and network activity by bundled SDKs.

For privacy questions, contact engivaro@outlook.com.
