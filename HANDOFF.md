# Marrow handoff · 2027-01-01 UTC

The [multiple range workflow](CLAIMS.md#app-text-exchange--observed-on-linux)
passed 207 uncached headless tests. Use the checkout build for comma-separated
ranges. The installed `73c9b92` supports one range and passed 206 Linux
headless tests. The line export run at `59f9436`
passed 205. The earlier offline guide run passed
202. The [Linux packaging run](CLAIMS.md#relocated-linux-renderer--observed)
at `e43948b` passed 204, including linker and SDK cleanup checks.
Use the current build's `marrow guide list` for offline help. From the checkout,
use `./.marrow-lab/marrow guide list` after the verification workflow.

Both workspaces pin Blood 0.0.29 (`60aab0c7`) at `9671476`.
The [Linux verification](CLAIMS.md#blood-0029--observed-headlessly)
passed 201 uncached headless tests in the root workspace. Both workspaces
passed check and lint. The desktop and transfer binaries built.
A disposable 0.0.29 build also passed the [receiver and picker trial](CLAIMS.md#blood-0029-receiver--observed-on-linux)
on beefmarchy with the earlier helpers.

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

## Installed test builds

The [keyboard issue](CLAIMS.md#linux-release-review--desktop-hold)
still blocks general desktop release. The [receiver guide](docs/transfer.md)
and README tour distinguish local release from Fibril approval.

- beefmarchy runs `73c9b92` (`83f295bc002d`, Blood 0.0.29).
  The [private renderer](CLAIMS.md#relocated-linux-renderer--observed)
  resolves through the installed symlink. The saved `07c612d` binary
  still needs the bundled library directory on its loader path if restored.
  Verify the paired GUI separately before rollout.
- Strix installed the identical Linux executable with a `07c612d` rollback.
  Both Linux installers verified the sibling renderer without overrides,
  the guide, retry and numbered output using disposable profiles.
- Mac build 15 at `73c9b92` passed all 23 installation checksums. Signed
  build 14 is available for rollback. Blood 0.0.29 (`c8e66b85`) passed
  200 tests with six Linux skips. Retry, conflict refusal, numbered
  output and exact readback passed. Bandage was unavailable on Mac.
- The disposable iPhone 17 simulator on iOS 27.3 refused an unflagged
  launch with exit 78. The isolated process stayed alive for 14 seconds
  before cleanup. This did not test input or the desktop CLI.
- The physical iPhone remained unavailable at the 07:57 UTC retry. Build 4 remains
  the last confirmed install. Its signed rollback verified. Recheck
  reachability and idle state before updating. Preserve active sessions.

## Restart

1. Check git status and origin/main. Follow AGENTS.md to verify the root
   and platform workspace pins and read the matching release skill.
2. All three desktop installers finished. No linked checkout needs
   to push. Preserve private evidence, settings and rollback copies.
3. For new changes use the root verification workflow and the isolated
   [desktop trials](docs/trials.md). Use disposable homes and a digest-aware
   Fibril picker. Keep release and tag import approvals separate.
