<p align="center">
  <img src="assets/engivaro-hero.svg" alt="Engivaro. Engineer your future." width="100%">
</p>

<h1 align="center">The offline workspace for engineering students</h1>

<p align="center">Work through equations, simulate circuits and keep classwork organised on your Android phone.</p>

<p align="center">
  <a href="https://github.com/soumalya-9/engivaro/releases/download/v1.0.0-rc.1/Engivaro-v1.0.0-rc.1-arm64.apk"><img src="assets/download-android.svg" alt="Download the signed Android APK" width="208"></a>
  <a href="https://github.com/soumalya-9/engivaro/releases/tag/v1.0.0-rc.1"><img src="assets/early-access.svg" alt="View v1.0 Early Access release and checksum" width="158"></a>
</p>

<p align="center">
  <a href="#install">Install</a> · <a href="#features">Features</a> · <a href="#screenshots">Screenshots</a> · <a href="#known-limitations">Known limitations</a> · <a href="#feedback">Feedback</a>
</p>

## Install

Visit the [official Engivaro website](https://soumalya-9.github.io/engivaro/) for screenshots, installation help and release information.

1. Download the **44.34 MiB** signed APK onto an **ARM64 Android** phone. Early Access is **1.0.0-rc.1**, build **42**, and requires Android 7.0 or later. It was tested on Android 12.
2. Compare the APK's SHA-256 with the [published checksum](https://github.com/soumalya-9/engivaro/releases/download/v1.0.0-rc.1/SHA256SUMS). Open the APK and follow Android's installer prompts.
3. Open Engivaro. Onboarding is optional and no account is required.

Coming from a debug-signed build? Export and verify a full backup before removing it. [Installation, checksum and migration instructions](INSTALL.md)

## Features

- **Calculate.** Work with fractions, complex numbers, matrices, calculus and statistics. Use discipline-specific calculators, convert units and look up formulas with worked examples.
- **Simulate circuits.** Build schematics and explore DC, AC, frequency sweeps and transient waveforms with educational component models.
- **Manage coursework.** Plan classes with the manual timetable editor, track attendance, and calculate SGPA and CGPA. Organise notes and PDFs and export a local backup.
- **Study offline.** Import or download an optional local AI model for chat and text-based study materials. Verified calculator outputs are identified separately from AI explanations.

## Screenshots

<p align="center">
  <a href="assets/screenshots/tools-light.png"><img src="assets/screenshots/tools-light.png" alt="Searchable engineering tools in light theme" width="224"></a>
  <a href="assets/screenshots/scientific-calculator.png"><img src="assets/screenshots/scientific-calculator.png" alt="Scientific calculator in dark theme showing seven plus five equals twelve" width="224"></a>
  <a href="assets/screenshots/electrical-toolkit.png"><img src="assets/screenshots/electrical-toolkit.png" alt="Ohm’s law tool showing a 12 volt result with formula and assumptions" width="224"></a>
</p>

Actual Android captures from the Engivaro validation series. Select an image to view it at full size.

## Measured performance

<p align="center">
  <img src="assets/performance.svg" alt="391 milliseconds median cold activity display, 147 MiB median idle memory, and 8.3 tokens per second in one offline AI benchmark" width="100%">
</p>

Measured on one Redmi Note 9 Pro Max running Android 12 with Early Access build 42. Startup is Android's activity display time. Idle memory is proportional set size (PSS). The AI rate is from one local-model run. Results vary by device and model.

## Known limitations

- **Automatic timetable recognition** failed production validation. Use Schedule to add and edit classes manually.
- **Scanned-document OCR** did not extract readable text from the production test fixture. Text-based PDF rendering and indexing passed.
- **ARM64 with 16 KiB memory pages** passed APK and native library alignment checks. Runtime compatibility remains unverified.
- **Manual TalkBack speech and focus** validation is deferred.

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

Backups can include saved conversations. Model files and document indexes are stored separately. Backups are unencrypted, so keep them in a private location.

</details>

## Roadmap

- **v1.0.1** Restore automatic timetable recognition and scanned-document OCR, and retest both in a production build.
- **Compatibility** Validate the signed ARM64 APK on a device with 16 KiB memory pages.
- **Accessibility** Complete the deferred manual TalkBack speech and focus review.

## Privacy

Academic records, notes, PDFs and AI conversations are stored on your device. The policy explains optional model downloads, manual backups, sharing and SDK network activity. [Privacy policy](PRIVACY.md) · [Third-party licences](licenses/)

## Feedback

[Report a bug or suggest an improvement](https://github.com/soumalya-9/engivaro/issues/new) · [Browse existing issues](https://github.com/soumalya-9/engivaro/issues)

Include your Android version, Engivaro build and steps to reproduce. Leave personal records, backup archives and identifying screenshots out of public issues.

Created by Soumalya Gantait.
