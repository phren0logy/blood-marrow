# Marrow handoff · 2026-12-30 UTC

Published and tested on main at `07c612d` with official Blood 0.0.27.
The [receiver guide](docs/transfer.md) covers local release, separate
Fibril approval and cancellation. The README tour still matches the steps.
See [evidence](CLAIMS.md) for the resize failure and fix. All 201 uncached
headless tests, both lints, optimized build and five selected Linux desktop
checks passed. The prior CLI receipt regression is in `2ccb28e`.

Private desktop test copies only. General release remains on hold.

- beefmarchy and Strix have backed-up installs updated to `07c612d`.
  The installed beefmarchy binary passed the isolated Sway tag handoff
  including resize, focus loss, cancellation and file replacement.
  Strix checked receive, retry and exact readback only.
- Mac build 14 installed from `07c612d`. Signed bundle and build 13 rollback
  verified. 195 tests passed with six Linux skips. Disposable CLI replay,
  conflict and exact UTF-8 checks passed. No GUI or simulator trial.
- Keep the physical iPhone on hold. Build 4 was last confirmed and build 5
  staged. Do not interrupt a running app or touch live profiles.

## Restart

1. Check git status and origin/main, then read AGENTS.md and the Blood
   skill. Check official releases including prereleases and blood update
   --check before building. No uncommitted code or pending branch at handoff.
2. All three desktop installers finished. No linked checkout needs
   to push. Preserve private evidence, settings and rollback copies.
3. For new changes use the root verification workflow and the isolated
   [desktop trials](docs/trials.md). Use disposable homes and a digest-aware
   Fibril picker. Keep release and tag import approvals separate.
