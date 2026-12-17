# Changelog

All notable changes to the SEZOY Client Connector binaries are documented
here. Versions follow semantic versioning; the version reported by a binary
(`--version`) is the release tag without the leading `v`.

## v0.2.0 (2026-12-17)

Full release (not a pre-release): the SEZOY boot server fetches it from
`releases/latest` and verifies each asset against its published sha256
`digest`.

### Fixes

- Fixed authentication failures on already-registered machines after
  reinstalling the operating system or replacing the boot media.

### Assets

Six connector binaries (asset hashes below, also published as the GitHub
release `digest` of each asset).

| Asset | SHA-256 |
| --- | --- |
| `sezoy-connector-i686.exe` | `b5e5b0a7f0ea9b86cea28f6a07904af9a4e9c7d684594de09ca50c176e8634d9` |
| `sezoy-connector-x86_64.exe` | `3dc93528862a3bbae1fe6f929771363bc89a268d1e4b066df2c84f6aceb15471` |
| `sezoy-connector-arm64.exe` | `d6599f08cd242f738c1f11ce03a7dcb5d43a4abc5cc6ba497e1cf29cbf217114` |
| `sezoy-connector-i686` | `e54af4a9cb53f7b71adc9f68c73ccf66be455d7313a7d596971912d4218f0026` |
| `sezoy-connector-x86_64` | `25ef2f12e32883bb8825cfad759bd0683e412382e034fe323d642522e1f34658` |
| `sezoy-connector-arm64` | `d236da657d1df8c88a4cdd70527c01e5f74ae46db3941bcd2c4548a4b7d39d8a` |

## v0.1.2 (2026-12-16)

Full release (not a pre-release): the SEZOY boot server fetches it on
demand from `releases/latest` and verifies each asset against its
published sha256 `digest`.

### Fixes

- Fixed slow or failed downloads on slow networks.
- Fixed connection failures while the network is still being set up
  after boot.
- Fixed failed connections after the server was busy or rate-limited.

### Assets

| Asset | SHA-256 |
| --- | --- |
| `sezoy-connector-i686.exe` | `9c3c78b50dedf689bdcaf584f3def30616025042c917d4653bf0d9bfefdce98a` |
| `sezoy-connector-x86_64.exe` | `782b5e92b60859660bd15319f90ebaa8e57b1571d01209c212c67147e2f34e61` |
| `sezoy-connector-arm64.exe` | `463dbe761b0615d253ec4573498e7e7a12bc83dc1c6f30b1a6bb3b9436fd444d` |
| `sezoy-connector-i686` | `7a835c55df608bc562755b111bb8f919f74ce20e8be1496ff480f56a3ec88c0d` |
| `sezoy-connector-x86_64` | `a2e396784ed43275db930d8a171efbc3e1a20a37e7d7104c8914acdb33400be4` |
| `sezoy-connector-arm64` | `cc1e8c4ea0aedab184839788cdc5c6ca8454b996efea30c8d9de2d3bf96ab141` |

The Windows binaries are static-CRT builds for WinPE; the Linux binaries are
fully static musl builds (no `PT_INTERP`, no `PT_DYNAMIC`) for the minimal
Stage 1 environment.

## v0.1.1 — first public binary release (2026-11-30, pre-release)

Initial beta of the connector binaries (six assets). Superseded by `v0.1.2`;
use that release. This entry is kept for history only and lists no hashes.