# ATAX Remote — macOS Releases

Public binary-only release channel for **ATAX Remote for macOS** (Universal binary: Apple Silicon `arm64` + Intel `x86_64`).

> **Note:** This repository distributes compiled release archives and release metadata only. The application source code is maintained in a private repository.

## Download & Install

1. Check [`latest.json`](./latest.json) or visit the [GitHub Releases](https://github.com/dinilmusick/atax-remote-macos-releases/releases) page and download `ATAX-Remote-macOS-universal.zip`.
2. Verify the archive checksum (see below).
3. Unzip the archive and drag `ATAX Remote.app` into `/Applications`.
4. Launch **ATAX Remote** to show the menu bar status icon and pair your Mac.

## SHA-256 Verification

Before opening the archive, verify its SHA-256 digest against the `sha256` field in [`latest.json`](./latest.json) or the release notes:

```bash
shasum -a 256 ATAX-Remote-macOS-universal.zip
```

Confirm the output hash matches the published `sha256` digest exactly.

## Release Metadata (`latest.json`)

Automated clients and update checkers can poll `latest.json` on the `main` branch for the latest `versionName`, `arch`, `downloadUrl`, `sha256`, `releaseNotes`, and `publishedAt` timestamp.
