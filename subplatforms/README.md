<!-- SPDX-FileCopyrightText: 2026 The TotalDrop Contributors -->
<!-- SPDX-License-Identifier: GPL-3.0-or-later -->

# `totaldrop-watchos` — Isolated Targets & Sub-Platform Units

Every packaging or verification target in **`totaldrop-app/totaldrop-watchos`** follows
[ADR 0020](https://github.com/totaldrop-app/totaldrop-core/blob/main/docs/decisions/0020-modular-subplatform-matrix.md):

- Deterministic builds pinned with `SOURCE_DATE_EPOCH`.
- Isolated per-format × per-CPU/ABI recipe directories so failures or dependencies never bleed across sibling architectures.
- Verified checksums (`SHA256SUMS`) and keyless Sigstore build provenance (`*.sigstore.json`) generated strictly in GitHub Actions.

| Target / Unit | Status | Verification Contract |
| :--- | :--- | :--- |
| `subplatforms/watchos-app/arm64` | Planned / Bootstrap | Isolated build, `SHA256SUMS`, Sigstore provenance |
| `subplatforms/watchos-app/arm64_32` | Planned / Bootstrap | Isolated build, `SHA256SUMS`, Sigstore provenance |
| `subplatforms/watchos-app/sim-arm64` | Planned / Bootstrap | Isolated build, `SHA256SUMS`, Sigstore provenance |
| `subplatforms/watchos-app/sim-x86_64` | Planned / Bootstrap | Isolated build, `SHA256SUMS`, Sigstore provenance |
