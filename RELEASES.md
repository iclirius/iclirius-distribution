## v1.0.0-rc.74 — published prerelease
Status: published prerelease; this is not V1 STABLE and does not certify all
71 original requirements. RC74 packages the accepted pilot05b.4 code under a
coherent release identity with reproducible wheel provenance, an offline
dependency bundle and a hash-verifying installer.

- Source commit: `7fb39563355ee01140fd12775eb4b52cd9799eeb`
- Bundle: `iclirius-1.0.0-rc.74-macos-arm64.tar.gz`
- Bundle SHA-256: `c29522a63da7d1029484ae88936f3de2346fd713453f0a7bd2b50db45f3e56f4`
- Wheel: `iclirius_openclaw-1.0.0rc74-py3-none-any.whl`
- Wheel SHA-256: `e0940bdd247de8c1902ded56ae452f1c2601a755086e9db2d2dbc6bb1a41c37c`
- Installation instructions, SHA256SUMS and bundle manifest are attached to
  [the GitHub prerelease](https://github.com/iclirius/iclirius-distribution/releases/tag/v1.0.0-rc.74).

The starter profile enables Agent and local Qwen. Historical MEMORY,
Telegram, Council, WRITE/EXECUTE, external model escalation, web, runtime
bridge and bulk BOOK ingestion remain disabled. It does not initialize a new
MEMORY vault or migrate production stores. Real BOOK, CORE-4 and Ledger
compatibility is not certified. P03/D1 remains NO-GO; F12-R02 remains pending.
RC73 production is unchanged.

---

---

## v1.0.0-rc.55

Published prerelease (2026-10-24). The existing release contains the wheel
asset; its published SHA-256 is preserved here. No source revision or bundle
digest is asserted because they were not verified in the release metadata
used for this reconciliation.

- Wheel: `iclirius_openclaw-1.0.0rc55-py3-none-any.whl`
- Wheel SHA-256: `47b17ba854ffe65745d7bca7b1b0a6da83bafba40acf6a913187a17ebb382f42`

---

## v1.0.0-rc.39

Pristine-node observability fix. Package installation and observational commands remain read-only on an unconfigured machine; identity, trust, membership, service, and runtime artifacts are created only by explicit lifecycle commands. RC38 remains immutable. Physical Mac C pristine retest is pending.

Source revision: `68ea6c7a8949bfbdaf955f4d278a2adcb940536a`

Artifacts:
- `iclirius-1.0.0-rc.39.tar.gz` — SHA-256: `0efd317794f4697e5c7ad443ec3ad482db2b425a472081cf3d7b7c7a30cc087f`
- `iclirius_openclaw-1.0.0rc39-py3-none-any.whl` — SHA-256: `661350ba318678d25cc66b292c5cdbed6ff237da721ef5c3f078de82e8dbe844`

## v1.0.0-rc.38

CLUSTER-4.7 deterministic N-node simulation package for CLUSTER-4.8 physical preparation. Includes the canonical trusted-node ordering correction from `6aa4fff`; RC37 remains immutable. No physical enrollment or third-Mac state is included.

Source revision: `42756be301bef8b1972c37b702e6b0e2b6ec040e`

Artifacts:
- `iclirius-1.0.0-rc.38.tar.gz` — SHA-256: `3e7c9e5da6ff94c0cdc71025ecbeaa9fb8cf2192853b35fa5221444e2dc6b985`
- `iclirius_openclaw-1.0.0rc38-py3-none-any.whl` — SHA-256: `40bb2d1a8641b21f79a5b15149f579dbb8b06d2fda781a75f524cef93c4eeb78`

## v1.0.0-rc.37

CLUSTER-4.6 packaged real-cluster observability. Includes the normalized
cluster-status CLI/TUI/Doctor projection and shared authenticated presence
freshness projection. Mac A→Mac B passed from the source checkout; Mac B→Mac A
requires physical validation after this Homebrew artifact is installed.

Source revision: `7518c169dd1e908989d40f5ff0db331d34290593`

Artifacts:
- `iclirius-1.0.0-rc.37.tar.gz` — SHA-256: `f52daf87cf41b30a04b4fb1792e294a92f2fe2c91dd4e3d9de08c1ae4a8ac9c2`
- `iclirius_openclaw-1.0.0rc37-py3-none-any.whl` — SHA-256: `d35e6caa21313067f15d730144913774dfa3323a969cc21bf24012a8884ecca7`

## v1.0.0-rc.36

Bonjour resolution output preservation. `dns-sd -L` may print a complete
resolution and remain alive until interrupted; RC36 preserves that bounded
output instead of falling back to the service instance name. Multi-node
physical discovery remains pending.

Source revision: `f2cb8a6d8fbcb1c1356c5350c405a34c448e55c7`

Artifacts:
- `iclirius-1.0.0-rc.36.tar.gz` — SHA-256: `df7a9d1073cf1fe7014fe787674db5f6843f9ab3f1379a943ebf4c757938d773`
- `iclirius_openclaw-1.0.0rc36-py3-none-any.whl` — SHA-256: `fbeb220b405c16d9ef59b2797a969e83a36e7b85882d02e97abd15d0e9b7ee71`

## v1.0.0-rc.35

Production Bonjour discovery correction. The browse parser now recognizes
macOS `_iclirius._tcp.` registration records, and shortened TXT fingerprints
remain non-authoritative hints before pinned Ed25519 TLS verification. Final
CLUSTER-3 physical acceptance remains pending until both Macs are retested.

Source revision: `3a23ce2ffd4459251e5000381bd0bcb109e2e87c`

Artifacts:
- `iclirius-1.0.0-rc.35.tar.gz` — SHA-256: `8bc8f3875f586f733f45afbdfc5df479f995aa960f7aca432f1b17a6a039301a`
- `iclirius_openclaw-1.0.0rc35-py3-none-any.whl` — SHA-256: `44294249dce10760dba09d63476ca986ed931ae8627e5e94c2a2ad952c9a3e4a`

## v1.0.0-rc.34

Managed service migration and repair recovery. Validates and atomically
regenerates LaunchAgents for source-checkout to Homebrew and Cellar upgrades,
rejects test-derived log paths, and requires a live verified runtime before
repair succeeds.

Source revision: `f1b6486ddcacc1c4f695221d98a625cdcb27eb85`

Artifacts:
- `iclirius-1.0.0-rc.34.tar.gz` — SHA-256: `59aab7be0a90a09091a33c8951f803143f966c53aa1ecba4d6e0c0842b6c3137`
- `iclirius_openclaw-1.0.0rc34-py3-none-any.whl` — SHA-256: `e6b2b5d35f808b630a5959c5f62c5b63ea35adba43875981440e85532463c3db`

## v1.0.0-rc.33

Bonjour registration contract fix. The secure publisher now passes `_iclirius._tcp` as the native registration type and `local.` as its domain, matching macOS `dns-sd -R`. Startup diagnostics capture bounded native output when registration fails. Physical CLUSTER-3 acceptance remains pending.

Source revision: `64abcd44d90c7dd956ed237955947956eade4cc6`

Artifact: `iclirius-1.0.0-rc.33.tar.gz`
SHA-256: `7badff79b2d224b9732533fe3e43a6f6a6c6e69bd92a4ce1ba5c72d320abd96f`

Wheel: `iclirius_openclaw-1.0.0rc33-py3-none-any.whl`
SHA-256: `889b23744583e72a8854d3caeb81f84f56d0e40523f438b73f16d3a790fc82da`

## v1.0.0-rc.32

Secure discovery readiness candidate. A live TLS listener with a failed Bonjour publisher is now reported as DEGRADED with a bounded failure reason, and Doctor/repair expose the issue. Runtime state roots are propagated consistently. Physical CLUSTER-3 acceptance remains pending.

Source revision: `3cee4c0ef05143b317c3449b2217190fd980e1de`

Artifact: `iclirius-1.0.0-rc.32.tar.gz`
SHA-256: `f63fbe86293f0e280981ab36da0be01ef7206bc4eef3d06c1948e8075112aedc`

Wheel: `iclirius_openclaw-1.0.0rc32-py3-none-any.whl`
SHA-256: `8d2d8f0f83fb3f522811adb75ab6c2ca9ac8d914c1a91dc94b3492b3ba6bc137`

## v1.0.0-rc.31

Managed secure Bonjour lifecycle. RC30 physical validation found that the TLS listener could be live while launchd failed to publish `_iclirius._tcp.local.` because `dns-sd` was resolved only through the shell PATH. RC31 resolves the system tool explicitly, owns publisher lifecycle with the secure listener, and adds bounded mobility diagnostics. Physical CLUSTER-3 acceptance remains pending.

Source revision: `9768123033f4ca84a4e79597482cfe8334ce422f`

Artifact: `iclirius-1.0.0-rc.31.tar.gz`
SHA-256: `82532cf184f846474e05c5fa97ac191276a38d781a9de046cd10f80290272ea8`

Wheel: `iclirius_openclaw-1.0.0rc31-py3-none-any.whl`
SHA-256: `40b3fbdb92539033ec002cbb191c3326beb0074a764cdc661ddc23fc1b0cb74f`

## v1.0.0-rc.30

CLI discovery dispatch fix. RC29's endpoint-mobility import shadowed the
module-level `discover` binding and caused `node discover --json` to fail before
discovery ran. RC30 fixes the production dispatch path while preserving
authenticated trusted endpoint mobility.

Source revision: `f802542b68b472a85204f0bd3dc54e938a50c1b0`

Artifact: `iclirius-1.0.0-rc.30.tar.gz`
SHA-256: `97c949009e77a78fdb3e5ca5ef8c929211d1ab8657d64b618ab608fca16e073f`

## v1.0.0-rc.29

Trusted endpoint mobility candidate. A stale address for an already trusted
peer is refreshed only after bounded Bonjour discovery and an authenticated
TLS 1.3 PING/PONG using the pinned Ed25519 identity. The managed secure
listener advertises its actual 18891 endpoint; enrollment remains separate.

Source revision: `57a5b230c3edd2fe0e588eb89f40f71a841e90c5`

Artifact: `iclirius-1.0.0-rc.29.tar.gz`
SHA-256: `00c83a9ddfc88f629f7de4469c42ac741b74051aeb5c76b790e95f1badb2e877`

## v1.0.0-rc.2

Release candidate with Doctor deep diagnostics, NodeCapabilityProfile, role-aware node repair/bootstrap, Ed25519 node identity, TLS node transport, explicit pairing, and authenticated ping/pong. Remote execution, heartbeat, capability exchange, and real two-Mac acceptance remain future work.

Artifact: `iclirius-1.0.0-rc.2.tar.gz`
SHA-256: `5422e2d7f4c78ac496cd21870cab87e72df50237a61634cec7aca47d4c4251e`
## v1.0.0-rc.76 — published prerelease

Status: published prerelease; not V1 STABLE and not certification of all 71 original requirements.

- Source commit: `db91d1d50cdfa972ae224d4bb166a9aaa57a1a24`
- Bundle: `iclirius-1.0.0-rc.76-macos-arm64.tar.gz`
- Bundle SHA-256: `357784f289ab47b5491ec1edf3c9eff5fdbdd17274f213c0ec82343540d6c2db`
- Wheel: `iclirius_openclaw-1.0.0rc76-py3-none-any.whl`
- Wheel SHA-256: `e753f8403db5f0065bdd7e5bcfa23934ab84be7e74920cc1c7f4a85dab424a43`
- [GitHub prerelease and attached checksums, provenance, manifest, notes, and installation guide](https://github.com/iclirius/iclirius-distribution/releases/tag/v1.0.0-rc.76)

The independent RC76 MEMORY vault and recovery from a copied vault were demonstrated by the Owner. MEMORY remains disabled in the daily profile because Keychain access from the sandbox is pending. The author-filter limitation in the BOOK catalog is known; WEB research is not enabled. Telegram polling, Council, WRITE/EXECUTE, external model escalation, runtime bridge, and bulk BOOK ingestion remain disabled in the example profile. RC75 remains the private rollback baseline. This release is not V1 STABLE.

---
