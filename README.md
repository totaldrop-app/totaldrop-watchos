<!-- SPDX-FileCopyrightText: 2026 The TotalDrop Contributors -->
<!-- SPDX-License-Identifier: GPL-3.0-or-later -->

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/totaldrop-app/totaldrop/main/docs/assets/lockup-dark.svg">
  <img src="https://raw.githubusercontent.com/totaldrop-app/totaldrop/main/docs/assets/lockup-light.svg" alt="TotalDrop" width="220">
</picture>

# TotalDrop for Apple watchOS

**Native Swift 6 and SwiftUI Apple watchOS companion and quick-transfer client over Rust totaldrop-core.**

[![CI](https://img.shields.io/github/actions/workflow/status/totaldrop-app/totaldrop-watchos/ci.yml?branch=main&style=flat-square&label=CI&labelColor=09090B&color=27272E)](https://github.com/totaldrop-app/totaldrop-watchos/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/license-GPL--3.0--or--later-27272E?style=flat-square&labelColor=09090B)](REUSE.toml)
[![Kanban](https://img.shields.io/badge/Kanban-Project%20%231-27272E?style=flat-square&labelColor=09090B)](https://github.com/orgs/totaldrop-app/projects/1)

[totaldrop.app](https://totaldrop.app) · [Organization Profile](https://github.com/totaldrop-app) · [Core Protocol & ADRs](https://github.com/totaldrop-app/totaldrop-core) · [Governance](https://github.com/totaldrop-app/.github/blob/main/GOVERNANCE.md)

</div>

---

> **Status: New Platform Bootstrap (Recruiting Contributors)** — Dedicated repository for **TotalDrop for Apple watchOS**. All roadmap issues and contributor onboarding are tracked publicly on the [TotalDrop Organization Kanban Board](https://github.com/orgs/totaldrop-app/projects/1).

## Scope & Architecture

- **Category:** Apple Wearable
- **Technology Stack:** Swift 6, SwiftUI for watchOS, WatchConnectivity / Ghost Ring quick handoff, Rust C ABI bridge (`totaldrop-core`)
- **Cryptographic Boundary:** All cryptography (`CPace`, `Noise XXpsk3` + `ML-KEM-768`, `ChaCha20-Poly1305 STREAM`, `BLAKE3`, Ghost Ring `Ed25519 + ML-DSA-65`) and wire parsing reside strictly in [`totaldrop-core`](https://github.com/totaldrop-app/totaldrop-core) with `unsafe_code = "forbid"`.
- **35-Language Parity:** User-facing text derives from [`totaldrop-core/l10n/`](https://github.com/totaldrop-app/totaldrop-core/tree/main/l10n) (including 4 RTL languages: `ar`, `fa`, `he`, `ur`).
- **License:** `GPL-3.0-or-later` (verified automatically via REUSE 3.3 and `./tools/check-spdx.sh`).

## Isolated Targets & Sub-Platforms

- `subplatforms/watchos-app/arm64`
- `subplatforms/watchos-app/arm64_32`
- `subplatforms/watchos-app/sim-arm64`
- `subplatforms/watchos-app/sim-x86_64`

See [`subplatforms/README.md`](subplatforms/README.md) for isolation rules (`SOURCE_DATE_EPOCH`, `SHA256SUMS`, and Sigstore provenance).

## Roadmap & Active Milestones

1. M0: Architecture & UX specification (code display, 4-word SAS confirmation on wrist, Ghost Ring tap-to-approve, and WatchConnectivity constraints).
2. M1: Rust `totaldrop-core` static library / XCFramework build for watchOS ARM64 & Simulator targets.
3. M2: Native SwiftUI watchOS views, Digital Crown scrolling, haptic verification cues, and 35-language `Localizable.xcstrings`.
4. M3: watchOS Simulator CI, power/background lifecycle testing, and companion bundle verification.

## Contributing & Governance

- All issues, pull requests, commit messages, and reviews run **100% in English** ([ADR 0019](https://github.com/totaldrop-app/totaldrop-core/blob/main/docs/decisions/0019-english-by-default.md)).
- Direct pushes to `main` are forbidden; every change starts from an English Issue and merges via a rebase Pull Request with green `CI` and Co-Maintainer approval (`@ozdil` / `@sadikkuzu`).
- Read [`AGENTS.md`](AGENTS.md), [CONTRIBUTING.md](https://github.com/totaldrop-app/.github/blob/main/CONTRIBUTING.md), [GOVERNANCE.md](https://github.com/totaldrop-app/.github/blob/main/GOVERNANCE.md), and [SECURITY.md](https://github.com/totaldrop-app/.github/blob/main/SECURITY.md).
