# LAUX-Releases

Private distribution repository for **LAUX Desktop** official releases.

## Policy

- This repository **MUST NOT** contain source code or ordinary development commits.
- Development happens exclusively in the private source repository **`Kxmlsck/Laux`**.
- Every release artifact here is built from a frozen 40-character source commit SHA in `Kxmlsck/Laux`, signed offline/protected with Ed25519, and accompanied by `SHA256SUMS` and `CHANGELOG-<version>.md`.

## Channels

| Channel | Allowed SemVer | Notes |
| --- | --- | --- |
| `alpha-private` | `X.Y.Z-alpha.N`, `X.Y.Z-beta.N`, `X.Y.Z` | Early private releases (first planned official release: `0.1.0-alpha.1`). |
| `beta-private` | `X.Y.Z-beta.N`, `X.Y.Z` | Private beta validation. |
| `stable-private` | `X.Y.Z` | Stable private releases. |
| `test-private` | `X.Y.Z-test.N` | Isolated `[TEST-ONLY]` distribution/updater validation candidates; never official releases. |

## Verification

Each GitHub Release contains:
1. `LAUX Desktop_<version>_x64-setup.exe`
2. `update-manifest.json` (`schema_version`, `version`, `channel`, `source_commit`, `source_repo`, `published_at`, `asset_name`, `sha256`, `release_notes`)
3. `update-manifest.json.sig` (Base64 raw Ed25519 signature over the exact bytes of `update-manifest.json`)
4. `SHA256SUMS`
5. `CHANGELOG-<version>.md`

Verify manually via `scripts/release/release_tool.py verify-manifest` in `Kxmlsck/Laux`.
