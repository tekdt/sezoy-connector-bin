# sezoy-connector-bin

Prebuilt binaries of the **SEZOY Client Connector** — the minimal local
byte-pipe that runs inside WinPE and Linux Stage 1 and relays traffic to the
SEZOY SaaS control plane.

> **Release artifacts only.** This repository does not contain source code and
> is not meant for development.

## Purpose

The SEZOY installer (MSI / `.deb`) and boot server do **not** embed the
connector: shipping every architecture would add ~8 MB to each package. Instead
they fetch the matching build on demand. The boot server reads
`releases/latest` from this repository, downloads the asset for the target
architecture, verifies the release asset `digest` (sha256) and caches it
locally.

## Release assets

Every release (`vX.Y.Z`) ships six binaries:

| Asset | Platform | Architecture |
| --- | --- | --- |
| `sezoy-connector-i686.exe` | Windows / WinPE | x86 (i686) |
| `sezoy-connector-x86_64.exe` | Windows / WinPE | x86-64 |
| `sezoy-connector-arm64.exe` | Windows / WinPE | ARM64 |
| `sezoy-connector-i686` | Linux (musl) | x86 (i686) |
| `sezoy-connector-x86_64` | Linux (musl) | x86-64 |
| `sezoy-connector-arm64` | Linux (musl) | ARM64 |

The Linux assets are static `*-unknown-linux-musl` builds with no dynamic
loader, so they run in the minimal Stage 1 environment.

## Versioning

Tags follow `vMAJOR.MINOR.PATCH` (semantic versioning). Beta builds are
published as GitHub **pre-releases**.

The version reported by the binary is the same string without the leading `v`:

```
$ ./sezoy-connector-x86_64 --version
sezoy-connector-lab 0.1.0
```

## Usage

```
sezoy-connector <config.json>
sezoy-connector --version
```

## Integrity

Verify a downloaded asset against the sha256 published with the release
(GitHub's per-asset `digest`):

```
sha256sum sezoy-connector-x86_64
```

## License

Apache License 2.0 — see [LICENSE](LICENSE).
