# Changelog

All notable changes to the SEZOY Client Connector binaries are documented
here. Versions follow semantic versioning; the version reported by a binary
(`--version`) is the release tag without the leading `v`.

## v0.1.2 — second public binary release (2026-12-16)

Second public release of the prebuilt connector binaries (six assets:
Windows/WinPE and Linux musl, each for i686, x86_64 and arm64). Built from
`tekdt/sezoy-connector` at commit `3d6eab4`. This is a full release (not a
pre-release), so the SEZOY boot server fetches it on demand from
`releases/latest` and verifies each asset against its published sha256
`digest`.

### Performance (Range download path, GAP-127)

- Parallel Range fetching with a producer pool, ticket-flight limiting and
  BDP-window growth from the first reads.
- Token-bucket handling of SaaS `429 rate_limited` responses with a
  two-level cache, replacing retry storms against the ticket endpoint.
- 1 MiB pieces and refill-on-failure pacing to cut ticket churn.

### Reliability

- Ticket requests retry with backoff and honour server `Retry-After`
  (clamped to a safe range); DNS resolution retries while DHCP settles in
  WinPE.
- iSCSI authority fixed to the dedicated connector port; local bind
  validation accepts only that fixed port.
- Multi-tunnel striping and a pipelined bidirectional relay on a
  multi-threaded runtime.

### Logging

- All log and error strings in English; tokens and tickets are never logged.

### SHA-256 of release assets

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