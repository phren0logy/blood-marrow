# Marrow handoff · 2027-01-01 UTC

The [app exchange checks](CLAIMS.md#app-text-exchange--observed-on-linux)
now cover 202 headless tests. Use the current build's `marrow guide list`
for offline help. The installed test copies predate this command.

Both workspaces pin Blood 0.0.29 (`60aab0c7`) at `9671476`.
The [Linux verification](CLAIMS.md#blood-0029--observed-headlessly)
passed 201 uncached headless tests in the root workspace. Both workspaces
passed check and lint. The desktop and transfer binaries built.
A disposable 0.0.29 build also passed the [receiver and picker trial](CLAIMS.md#blood-0029-receiver--observed-on-linux)
on beefmarchy with the earlier helpers. Installed desktop test copies
still use Blood 0.0.27.

The [shared overview](docs/blood-ecosystem.md) published at `1e3c988`
matches Hound and Circulation. New tagging work lives in Hound’s Tags
module. Marrow desktop still calls the [configured Fibril CLI and picker](README.md#if-a-test-copy-is-already-installed).
The [mobile package](mobile/package.blood) pins `blood-fibril` at
`eb8a709`, path `fibril`. It runs [inside the app](mobile/phone.blood)
with a separate phone catalogue.

At `1583599`, Oath 0.7.5 proved and replayed the [Inbox page cap](CLAIMS.md#inbox-page-length--proved)
with embedded Blood 0.0.27. The seven-row control failed as intended.
There is no existing Oath contract for draft revisions. Use the
[documented PATH](README.md#check-your-copy) for nested builds.

## Installed test builds · Blood 0.0.27

General release remains on hold. The [receiver guide](docs/transfer.md)
and README tour distinguish local release from Fibril approval.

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

1. Check git status and origin/main. Follow AGENTS.md to verify the root
   and platform workspace pins and read the matching release skill.
2. All three desktop installers finished. No linked checkout needs
   to push. Preserve private evidence, settings and rollback copies.
3. For new changes use the root verification workflow and the isolated
   [desktop trials](docs/trials.md). Use disposable homes and a digest-aware
   Fibril picker. Keep release and tag import approvals separate.
