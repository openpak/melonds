# Changelog — melonDS (OpenPak fork)

Only OpenPak's changes are listed; everything else is upstream melonDS. `git log` stays the
source of truth. Tags are `vX.Y.Z`; `v*.*.*` publishes a GitHub Release.

## v0.2.5 — 2026-11-29

- Upstream bug fixes cherry-picked from `melonDS-emu/melonDS`:
  - `DSi`: translate the DMA start mode in `StopDMAs` (fixes TWL hashed ROM card transfer hangs, #2807)
  - `NDS`: use 64-bit type in `SqrtDone()` to fix an overflow (#2795)
  - `GPU`: default-initialize all fields in the GL renderers and texture cache
  - `JIT`: unify macOS JIT behaviour so both x86_64 and arm64 use dynamic allocation (#2783)

## v0.2.4 — 2026-11-04

- openpak-client: `X-OpenPak-Client` names the OS; submodule moved to the rewritten client history
- CI: nightly builds that run only when the source changed, labelled as a label, not a version
- README rewritten for the fork; docs layout standardised

## v0.2.3 — 2026-09-26

- ci: pinned runner image, checkout@v5

## v0.2.1 to v0.2.2 — 2026-09-24

- OpenPak WFC redirect, DS family UX, save sync and account pages
