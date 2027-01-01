# Marrow handoff · 2027-01-01 UTC

Both workspaces now pin Blood 0.0.30. Use fresh disposable profiles for
the [new journal](docs/transfer.md#sync-one-saved-history). Keep installed
builds unchanged. See the [desktop results](CLAIMS.md#hound-desktop--sampled).

The [phone import checks](CLAIMS.md#app-text-exchange--observed-on-linux)
passed 210 uncached Linux headless tests. The checkout checks encoded
note size before mobile review. Signed candidate build 6 includes this
change. The busy delivery checks passed 209 tests. The configured app checks at
`d23474f` passed 208. Both retained the optimized CLI from the multiple
range workflow, which
passed 207 uncached Linux headless tests at `dafaa37`. The previous
build `73c9b92` supports one range and passed 206 Linux
headless tests. The line export run at `59f9436`
passed 205. The earlier offline guide run passed
202. The [Linux packaging run](CLAIMS.md#relocated-linux-renderer--observed)
at `e43948b` passed 204, including linker and SDK cleanup checks.
Use the current build's `marrow guide list` for offline help. From the checkout,
use `./.marrow-lab/marrow guide list` after the verification workflow.

Both workspaces pinned Blood 0.0.29 (`60aab0c7`) at `9671476`.
The [Linux verification](CLAIMS.md#blood-0029--observed-headlessly)
passed 201 uncached headless tests in the root workspace. Both workspaces
passed check and lint. The desktop and transfer binaries built.
A disposable 0.0.29 build also passed the [receiver and picker trial](CLAIMS.md#blood-0029-receiver--observed-on-linux)
on beefmarchy with the earlier helpers.

The [shared overview](docs/blood-ecosystem.md) published at `1e3c988`
matches Hound and Circulation. New tagging work lives in Hound’s Tags
module. Desktop uses the [Hound command and picker](docs/trials.md#confirm-a-shared-tag).
The [mobile package](mobile/package.blood) pins `blood-hound` at
`226ed5e`, path `tags/tags`. It runs [inside the app](mobile/phone.blood)
with a separate phone catalogue.

At `1583599`, Oath 0.7.5 proved and replayed the [Inbox page cap](CLAIMS.md#inbox-page-length--proved)
with embedded Blood 0.0.27. The seven-row control failed as intended.
There is no existing Oath contract for draft revisions. Use the
[documented PATH](README.md#check-your-copy) for nested builds.

## Installed test builds

The [keyboard issue](CLAIMS.md#linux-release-review--desktop-hold)
still blocks general desktop release. The [receiver guide](docs/transfer.md)
and README tour distinguish local release from Hound approval.

- beefmarchy and Strix run identical `dafaa37` binaries (`199d91a1bee9`,
  Blood 0.0.29). Both retained `73c9b92` for rollback and verified
  [multiple ranges and private renderer loading](CLAIMS.md#relocated-linux-renderer--observed)
  through the installed symlinks. Both disposable profiles were removed.
  Verify the paired GUI separately before rollout.
- Mac build 16 at `dafaa37` (`c4a7c80ed459`) passed signature verification
  and all 23 installation checksums. Signed build 15 is available for
  rollback. Blood 0.0.29 passed 201 tests with six Linux skips. Numbered
  and quoted exports omitted line 2 from four lines. A missing final line
  gave exit 2 and empty stdout. Full readback was unchanged. The installer
  removed its temporary checkout, build and disposable profiles.
- The [iOS 27.3 simulator harness](CLAIMS.md#private-iphone-simulator--observed)
  at `874f59c` verified oversized import refusal and retry. Stock app
  startup passed separately. UIKit interaction remains untested.
- The physical iPhone remained unavailable at the 10:57 UTC retry. Build 4 remains
  the last confirmed install. The Mac installer verified the signed build 4
  rollback and staged signed build 6 offline. Recheck
  reachability and idle state before updating. Preserve active sessions.

## Restart

1. Check git status and origin/main. Follow AGENTS.md to verify the root
   and platform workspace pins and read the matching release skill.
2. All three desktop installers finished. No linked checkout needs
   to push. Preserve private evidence, settings and rollback copies.
3. For new changes use the root verification workflow and the isolated
   [desktop trials](docs/trials.md). Use disposable homes and a digest-aware
   Hound picker. Keep release and tag import approvals separate.
