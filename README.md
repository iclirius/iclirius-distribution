# Iclirius Distribution

Public distribution-only repository for Iclirius. Release assets contain software and pinned public dependencies only; no owner data, books, MEMORY, Ledger, CORE-4, credentials, or machine snapshots are included.

## Current prerelease

[1.0.0-rc.76](https://github.com/iclirius/iclirius-distribution/releases/tag/v1.0.0-rc.76) is a prerelease candidate, not V1 STABLE and not certification of all 71 original requirements.

- Source commit: `db91d1d50cdfa972ae224d4bb166a9aaa57a1a24`
- macOS Apple Silicon offline bundle: `iclirius-1.0.0-rc.76-macos-arm64.tar.gz`
- Bundle SHA-256: `357784f289ab47b5491ec1edf3c9eff5fdbdd17274f213c0ec82343540d6c2db`
- Wheel: `iclirius_openclaw-1.0.0rc76-py3-none-any.whl`
- Wheel SHA-256: `e753f8403db5f0065bdd7e5bcfa23934ab84be7e74920cc1c7f4a85dab424a43`
- Checksums, provenance, bundle manifest, release notes and clean-install instructions are attached to the prerelease.

RC76 provides Agent and local Qwen, with BOOK retrieval/synthesis, CORE-4 and Ledger support when configured with compatible local data. No personal data or books are bundled. The independent RC76 MEMORY vault and recovery process were demonstrated, including Owner recovery from a copied vault without Keychain; MEMORY remains disabled in the daily profile because Keychain access from the sandbox is pending. The generic BOOK catalog route has a known author-filter limitation. WEB research is not enabled.

The example profile also keeps Telegram polling, Council, WRITE/EXECUTE, external model escalation, runtime bridge and bulk BOOK ingestion disabled. A clean install does not migrate or connect to existing personal data. P03/D1 remains NO-GO and F12-R02 remains pending.

See [RC76 release notes and installation guidance](https://github.com/iclirius/iclirius-distribution/releases/tag/v1.0.0-rc.76) and [release history](RELEASES.md).

## Previous public prereleases

- [1.0.0-rc.74](https://github.com/iclirius/iclirius-distribution/releases/tag/v1.0.0-rc.74) — previous public prerelease; historical tag and assets remain unchanged.
- `1.0.0-rc.55` (2026-10-24): wheel SHA-256 `47b17ba854ffe65745d7bca7b1b0a6da83bafba40acf6a913187a17ebb382f42`.
- `1.0.0-rc.39` (2026-09-25): bundle SHA-256 `0efd317794f4697e5c7ad443ec3ad482db2b425a472081cf3d7b7c7a30cc087f`; wheel SHA-256 `661350ba318678d25cc66b292c5cdbed6ff237da721ef5c3f078de82e8dbe844`.

RC75 remains the private daily rollback baseline and is not a public release. Older public tags and assets are unchanged.
