# AIR VPN for Windows — Pre-release downloads

AIR VPN is a Windows desktop VPN client. This repository is the **public distribution page** for binary pre-release packages. It is not the source-code repository.

## Current release status

**AIR VPN 0.1.3 — Pre-release (not a Stable Release).**

The 0.1.3 package is undergoing final publication preparation. Download assets will appear on the [Releases page](https://github.com/ivorvl/airvpn-windows-release/releases) after the release draft has been checked and explicitly published.

## Package verification

Expected public asset:

`AIR_VPN_0.1.3_PRE_RELEASE_PACKAGE.zip`

SHA-256 of the Setup executable expected inside the package:

`02ba234b4c1b090a368aa8f49a71d3177928afd1085f69b1f3ef4159203404b0`

Setup size: **88,621,779 bytes**.

Always verify the downloaded ZIP and the Setup checksum listed in `SHA256SUMS.txt` before use. The final corrected public ZIP has size **88,131,693 bytes** and SHA-256 `15c34ab9b21eb2f583ca58523eb438fa213c43221dfe1608853ea415727eb4f2`. This is the corrected candidate checksum; verify the uploaded GitHub asset independently after upload.

## Important limitations

- The Setup executable is **not signed with Authenticode**. Windows may display an unknown-publisher or SmartScreen warning.
- An independent, reproducible build of the EXE from source has **not** been completed. The `SOURCE → EXE` provenance assessment remains **PARTIALLY VERIFIED**.
- Internal version-display labels differ: `vpn_core.py` reports `0.1.2`, while `vpn_app_win.py` reports `0.1.3`. The static audit did not establish a functional impact; these labels were not changed for this package.
- The package is a pre-release for testing. It is not represented as a Stable Release, and no claim is made that it is free of defects or suitable for every environment.

## Source code

This repository distributes release information and binary packages only. Source code is not included here. The corresponding source repository is maintained separately and is private.

## Release notes

See [RELEASE_NOTES_RU.md](RELEASE_NOTES_RU.md) for the Russian release notes, or visit the [Releases page](https://github.com/ivorvl/airvpn-windows-release/releases).

---
AIR VPN for Windows · public binary distribution repository
