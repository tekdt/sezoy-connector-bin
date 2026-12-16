# Changelog

All notable changes to the SEZOY Client Connector binaries are documented
here. Versions follow semantic versioning; the version reported by a binary
(`--version`) is the release tag without the leading `v`.

## v0.1.1 — first public binary release (2026-12-16)

First public release of the prebuilt connector binaries (six assets:
Windows/WinPE and Linux musl, each for i686, x86_64 and arm64). Built from
`tekdt/sezoy-connector` at commit `b66cbaa`. The SEZOY boot server fetches
the latest release on demand and verifies each asset against its published
sha256 `digest`.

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
| `sezoy-connector-i686.exe` | `be936024f5031930abb9517a38691e2333ced4454b1a6f6585eea492eb20a30d` |
| `sezoy-connector-x86_64.exe` | `03ea74b0a3c424879487f07c9e61177a3fc43befe71c91fa5129228f4f390227` |
| `sezoy-connector-arm64.exe` | `3ca3db0838401a5e2d0b527c1caab6aed5b92c5eb706f7850f5fc287b551f859` |
| `sezoy-connector-i686` | `68cbed31ec71494ea7bdd0d84a2cb5fb674ee7fec999b8d6f788d7717effa330` |
| `sezoy-connector-x86_64` | `e748727d0910c571eab191df5c1477a1708766ff35a6334fb48c55eceef3a25a` |
| `sezoy-connector-arm64` | `f7e103acc9071246a5493230ec76147395d5ff64f73f92a8243c2e81a9936c29` |

The Windows binaries are static-CRT builds for WinPE; the Linux binaries are
fully static musl builds (no `PT_INTERP`, no `PT_DYNAMIC`) for the minimal
Stage 1 environment.
