# Iclirius Distribution

Public distribution-only repository for Iclirius release artifacts. The Iclirius source repository remains private. Release assets contain software and locked public dependencies only; they do not contain owner data, books, MEMORY, Ledger, CORE-4, credentials or machine snapshots.

## Current prerelease

[1.0.0-rc.74](https://github.com/iclirius/iclirius-distribution/releases/tag/v1.0.0-rc.74) is a prerelease candidate, not V1 STABLE and not a certification of all 71 original requirements.

- Source commit: `7fb39563355ee01140fd12775eb4b52cd9799eeb`
- macOS Apple Silicon offline bundle: `iclirius-1.0.0-rc.74-macos-arm64.tar.gz`
- Bundle SHA-256: `c29522a63da7d1029484ae88936f3de2346fd713453f0a7bd2b50db45f3e56f4`
- Wheel SHA-256: `e0940bdd247de8c1902ded56ae452f1c2601a755086e9db2d2dbc6bb1a41c37c`
- Checksums, bundle manifest and clean-install instructions are attached to the release.

The starter profile enables Agent, local Qwen, read-only Planner and Task Engine. Historical MEMORY, Telegram, Council, WRITE/EXECUTE, external model escalation, web, runtime bridge and bulk BOOK ingestion remain disabled. It does not initialize a replacement MEMORY vault or migrate production data. Real BOOK, CORE-4 and Ledger compatibility remains uncertified. P03/D1 remains NO-GO and F12-R02 remains pending.

See [release notes](https://github.com/iclirius/iclirius-distribution/releases/tag/v1.0.0-rc.74) and [release history](RELEASES.md).

## Previous published prereleases

- `1.0.0-rc.55` (2026-10-24): wheel SHA-256 `47b17ba854ffe65745d7bca7b1b0a6da83bafba40acf6a913187a17ebb382f42`.
- `1.0.0-rc.39` (2026-09-25): bundle SHA-256 `0efd317794f4697e5c7ad443ec3ad482db2b425a472081cf3d7b7c7a30cc087f`; wheel SHA-256 `661350ba318678d25cc66b292c5cdbed6ff237da721ef5c3f078de82e8dbe844`.

Older tags and assets are unchanged.
