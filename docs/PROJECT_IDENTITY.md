# Rachid Legal Pro — project identity and release safeguards

## Product identity
- Display name: Rachid Legal Pro
- Android application ID: `ma.rachid.legalpro`
- Android namespace: `com.chethan616.clearpdf` (retained from the Artefact-derived source tree for generated Kotlin bindings and existing source packages)
- Minimum Android version: API 29 (Android 10)
- Initial development version: `0.1.0-beta.1`

## Architecture boundary
This repository is an independent application fork built on the open-source Artefact document engine. The existing Kotlin source packages, generated UniFFI bindings, Rust library name and upstream attribution are intentionally retained until a dedicated, tested package migration is performed. The Android application ID is independent, so it installs as a separate app.

## Offline and privacy boundary
The inherited document workspace remains offline-first. Do not add Android `INTERNET` permission, analytics, remote fonts, or network-loaded assets as part of routine product work. Any future optional AI/network feature requires a separately reviewed architecture, explicit user consent before document transmission, and clear disclosure of what leaves the device.

## Signing and distribution
- This app is not an update to Artefact or ClearPDF and must not reuse their signing identity.
- Create and protect a project-owned release keystore outside the repository.
- Store signing material only in private GitHub Actions secrets; never commit keystores, passwords, API keys, or signing files.
- Set `artefact.releaseCertSha256` only after the project's own release certificate has been created and verified.
- Never distribute a debug-signed APK as an official release.
- Keep the app ID `ma.rachid.legalpro` stable after the first public release; changing it creates a different Android application.

## Current implementation status
The current branch establishes the independent application ID, display name, and initial version. The legal case-management modules, legal document templates, local legal database, and product-specific visual identity are not yet implemented. Do not describe this repository as a finished legal case-management application until those features are built and tested.
