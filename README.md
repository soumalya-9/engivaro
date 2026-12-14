<p align="center">
  <img src="assets/engivaro-hero.svg" alt="Engivaro. Engineer your future." width="100%">
</p>

<h1 align="center">The offline workspace for engineering students</h1>

<p align="center">Work through equations, simulate circuits and keep classwork organised on your Android phone.</p>

<p align="center">
  <a href="https://github.com/soumalya-9/engivaro/releases/download/v1.0.2/Engivaro-v1.0.2-arm64.apk"><img src="assets/download-android.svg" alt="Download the signed Android APK" width="208"></a>
  <a href="https://github.com/soumalya-9/engivaro/releases/tag/v1.0.2"><img src="assets/early-access.svg" alt="View v1.0.2 Early Access release and checksum" width="158"></a>
</p>

<p align="center">
  <a href="#install">Install</a> · <a href="#features">Features</a> · <a href="#screenshots">Screenshots</a> · <a href="#known-limitations">Known limitations</a> · <a href="#feedback">Feedback</a>
</p>

## Install

Visit the [official Engivaro website](https://soumalya-9.github.io/engivaro/) for screenshots, installation help and release information.

1. Download the **41.08 MiB** signed APK onto an **ARM64 Android** phone. Early Access **1.0.2**, build **44**, requires Android 7.0 or later. It was tested on Android 12.
2. Compare the APK's SHA-256 with the [published checksum](https://github.com/soumalya-9/engivaro/releases/download/v1.0.2/SHA256SUMS). Open the APK and follow Android's installer prompts.
3. Open Engivaro. Onboarding is optional and no account is required.

Updating from production-signed 1.0.1? Export and verify a fresh backup, then install 1.0.2 in place. Debug-signed builds require migration. [Installation, checksum and migration instructions](INSTALL.md)

## New in 1.0.2

- Password-protected local backups by default, with legacy restore support.
- Resource limits for PDF processing and stricter validation for local AI models and calculator proposals.
- Stronger validation of GitHub release metadata and APK links. [Release notes](RELEASE_NOTES.md)

## Features

- **Calculate.** Work with fractions, complex numbers, matrices, calculus and statistics. Use discipline-specific calculators, convert units and look up formulas with worked examples.
- **Simulate circuits.** Build schematics and explore DC, AC, frequency sweeps and transient waveforms with educational component models.
- **Manage coursework.** Import and review scanned timetables or enter classes manually. Track attendance, calculate SGPA and CGPA, organise notes and PDFs, and export a local backup.
- **Study offline.** Import or download an optional local AI model for chat and text-based study materials. Verified calculator outputs are identified separately from AI explanations.

## Screenshots

<p align="center">
  <a href="assets/screenshots/tools-light.png"><img src="assets/screenshots/tools-light.png" alt="Searchable engineering tools in light theme" width="224"></a>
  <a href="assets/screenshots/scientific-calculator.png"><img src="assets/screenshots/scientific-calculator.png" alt="Scientific calculator in dark theme showing seven plus five equals twelve" width="224"></a>
  <a href="assets/screenshots/electrical-toolkit.png"><img src="assets/screenshots/electrical-toolkit.png" alt="Ohm’s law tool showing a 12 volt result with formula and assumptions" width="224"></a>
</p>

Actual Android captures from the Engivaro validation series. Select an image to view it at full size.

## Measured performance

Build 44 had a **359 ms** median cold activity start and used **126 MiB PSS** in one settled Home snapshot on a Redmi Note 9 Pro Max. The graphic shows the earlier build 42 benchmark.

<p align="center">
  <img src="assets/performance.svg" alt="391 milliseconds median cold activity display, 147 MiB median idle memory, and 8.3 tokens per second in one offline AI benchmark" width="100%">
</p>

Measured on one Redmi Note 9 Pro Max running Android 12 with Early Access build 42. Startup is Android's activity display time. Idle memory is proportional set size (PSS). The AI rate is from one local-model run. Results vary by device and model.

## Known limitations

- **OCR** can misread labels and times on difficult scans. Use the editable preview to correct entries before saving.
- **Offline AI** can give incorrect answers. Installed-model retention during updates remains unverified. Backup files exclude model weights.
- **Backups** passed same-device QA restore checks. Cross-device encrypted restoration remains unverified.
- **Native PDF and GGUF processing** still runs under the app UID. Native process isolation remains open.
- **Update checks** handled GitHub rate limiting. Successful live retrieval and browser download handoff remain unverified.
- **ARM64 with 16 KiB memory pages** passed APK and native library alignment checks. Runtime compatibility remains unverified.
- **Manual TalkBack speech and focus** validation is deferred.
- **Play Protect** warning status for this build remains unverified.

[Early Access release notes](RELEASE_NOTES.md)

## FAQ

<details>
<summary><strong>Does Engivaro cost anything?</strong></summary>

Engivaro is free and works without an account or subscription.

</details>

<details>
<summary><strong>Can I use it without internet access?</strong></summary>

The calculators, manual timetable, notes and PDF tools run locally. AI works offline once you have a compatible model. A model download needs internet access. You can also import a local GGUF file.

</details>

<details>
<summary><strong>Will a backup include my AI models?</strong></summary>

Backups can include saved conversations. Model files and document indexes are stored separately. New backups are encrypted by default. Legacy or explicitly unencrypted exports are readable by anyone with the file.

</details>

## Roadmap

- **Compatibility** Validate the signed ARM64 APK on a device with 16 KiB memory pages.
- **Accessibility** Complete the deferred manual TalkBack speech and focus review.

## Privacy

Academic records, notes, PDFs and AI conversations are stored on your device. The policy explains GitHub update checks, optional model downloads, manual backups, sharing and SDK network activity. [Privacy policy](PRIVACY.md) · [Third-party licences](licenses/)

## Feedback

[Report a bug or suggest an improvement](https://github.com/soumalya-9/engivaro/issues/new) · [Browse existing issues](https://github.com/soumalya-9/engivaro/issues)

Include your Android version, Engivaro build and steps to reproduce. Leave personal records, backup archives and identifying screenshots out of public issues.

Created by Soumalya Gantait.
