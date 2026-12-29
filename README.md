# Marrow

Marrow is an experimental keyboard-first scratchpad and draft editor for
Linux, written in [Blood](https://github.com/anomalyco/blood). It explores
the capture workflows of [Dashtext](https://github.com/joshuadavidthomas/dashtext)
and [our fork](https://github.com/phren0logy/dashtext).

**Current scope** · A local CLI journals Quick Capture and Scratchpad edits,
promotes drafts to Inbox and resolves repeated submissions after restart.
An isolated Wayland editor supports multiline capture and reopening saved
drafts from a keyboard-driven Inbox.
Use invented notes only. See the [evidence and limits](CLAIMS.md).
Follow the [Weftbook rules](docs/weftbook.md) before choosing a profile,
sharing command output or handing off a proposal.

See [How the phren0logy Blood projects fit together](docs/blood-ecosystem.md)
for independent uses and planned integrations.

## Try a disposable profile

Use Blood 0.0.26 and a compatible Clang 16+ driver. Blood warns about a
loop-vectorization bug in Clang 23.1.5. Use 23.1.8 or newer on that release
line, or select another compatible driver with `BLOOD_CC`.

On a cold Blood cache, fetch once to populate package provenance receipts.
Verify the tracked lock remains unchanged before frozen verification.

```sh
blood pkg fetch
git diff --exit-code HEAD -- package.lock
blood pkg fetch --frozen
```

Use a fresh profile in a trusted directory. Set a private creation mask
before creating the store or redirecting previews. This affects new files
and directories in this shell. It leaves existing permissions unchanged.

```sh
umask 077
profile="$PWD/.marrow-lab/swifts"
blood run cli.main -- --profile "$profile" init
blood run cli.main -- --profile "$profile" apply <<'EOF'
{"Edit":{"base":{"Capture":{"generation":0}},"note":{"text":"Swifts","tags":["roof"],"flagged":true}}}
EOF
blood run cli.main -- --profile "$profile" apply <<'EOF'
{"Submit":{"request":9,"displayed":{"version":{"Capture":{"generation":1}},"note":{"text":"Swifts","tags":["roof"],"flagged":true}}}}
EOF
blood run cli.main -- --profile "$profile" draft 1
```

Choose a new disposable directory. Reuse its absolute path even when
launching elsewhere. Initialization generates a random account token.
`status` returns the same token on reopen along with unfinished text.
`draft` includes history. Keep both outputs private. Each apply reads
one JSON command up to 1 MiB. Include text, tags and flagged in every
note. Omitting any field rejects the whole command. Send
`"OpenPad"` to get the active pad or create one. Read `status` for its
ID, revision and contents. Edit against the version displayed. Submit the
exact acknowledged buffer with a fresh numeric request ID. After a lost
reply, resend the identical submission. A storage error leaves the outcome
unknown. Reopen before deciding what to retry.

Pads start empty. Use a fresh profile for this revision. A saved pad
keeps its ID. To edit it again, use the `Inbox` version from `draft ID`
as the base of an Edit. This updates the saved draft in place and leaves
any active pad alone. Do not submit an Inbox draft again.

For an independent writable copy, use a new destination. A fork copies
the journal including unfinished text, history and receipts. It gets a
new account and inherits no shared tag bindings. Never reuse a raw
database copy as a second writable profile.

```sh
umask 077
blood run cli.main -- --profile "$PWD/.marrow-lab/branch" fork "$profile"
```

Errors on stderr carry JSON `code` and `message`. Exit 2 indicates invalid
input, 3 a rejected operation and 4 a storage or delivery problem. On
an unknown outcome read back the profile before retrying.

## Verify

The Blood workflow checks the workspace, runs uncached headless tests,
lints and builds the executable with `blood build cli.main -o blood-marrow`.
The CLI and desktop entry points call the same Marrow package.

```sh
blood run workflow.main -- verify
./blood-marrow --profile "$profile" status
```

See the [design and implementation handoff](DESIGN.md) for the first
desktop experiment, recovery tests and integration boundaries. The
[project instructions](AGENTS.md) include the pinned Blood skill.

## Optional editor integration trial

Build both CLIs first. The [Fibril contract](https://github.com/phren0logy/blood-fibril/blob/b6873cf5b4dbdc74e0ab3828f0a7ed88f38e13da/docs/editor-api.md)
is exercised separately from normal capture. With sibling checkouts, run

```sh
blood run workflow.main -- editor "$PWD/blood-marrow" "$PWD/../blood-fibril/blood-fibril"
```

The trial creates two temporary directories, saves each draft once, discards
registration and tag replies and verifies both stores after switching drafts.
With a catalogue session open, it removes the last assignment and resolves
the unused tag by name before reattaching it. A fork registers the same
local ID with its own account and starts without shared tags.

## Review a Markdown proposal

With the disposable profile above, choose an existing trusted directory
and a fresh Markdown filename. Use a new private preview file.
Read it before running the separate publish command. If you want a
source link, include it in the saved text and check that the relative
path resolves from the proposed destination. Marrow adds no source link.

```sh
umask 077
mkdir -p .marrow-lab/Proposals
dest="$PWD/.marrow-lab/Proposals/Swifts.md"
blood run cli.main -- --profile "$profile" preview 1 "$dest" > "$profile/review.json"
cat "$profile/review.json"
```

After reviewing the destination and full Markdown, approve those bytes.
Publishing compares the supplied preview with a fresh one. A match
establishes freshness but cannot establish that a person reviewed it.

```sh
blood run cli.main -- --profile "$profile" publish 1 "$dest" < "$profile/review.json"
```

The local review contains the profile token, saved ID, revision, absolute
destination and full Markdown. Store it outside shared directories.
Only the draft marker and exact saved text go into the new file. Native
tags, flag, account, IDs, history and private paths stay out of generated
metadata. Check any links and sensitive content in the text yourself.
Any change to the preview, profile identity, draft revision or target
requires fresh review. Use a stable directory on a filesystem supporting
hard links. Allow listing that directory to check sibling names. A name
that differs only in ASCII case blocks publication. One naming owner
must serialize all publications in the destination folder across profiles
and devices, from directory scan through readback. Concurrent writers can
both create case variants. Existing files are never replaced. After a
lost reply, check the destination before retrying the same reviewed
command. `created` requires directory sync and exact local readback.
Exit 4 with `published` means the link succeeded but staging cleanup or
directory sync failed. With `unverified`, readback failed after linking.
Inspect the directory before retrying. See [CLI outcomes](docs/weftbook.md#cli-outcomes).
`matching_bytes` reports identical content without asserting authorship
or durability. A differing, partial or unverifiable file returns
`occupied`. An interrupted command can leave a private staging file
containing part or all of the draft. It may be a second name for the published
file, so editing it can change the proposal too. Inspect the directory
before sharing it. Marrow leaves earlier staging files untouched.
This grants no search access.

## Selected-note transfer lab

This optional fixture selects invented Inbox IDs 1 and 3 for Circulation.
It emits one ordered JSON array without a trailing newline. Draft 2,
the active pad and capture stash stay private.
Each command discards its temporary store before reporting success.
Receiving leaves no saved drafts in an app profile. The file path is
the payload only. Use a new file in a disposable directory.

```sh
umask 077
mkdir -p .marrow-lab
blood build cli.transfer.main -o .marrow-lab/marrow-transfer
.marrow-lab/marrow-transfer export "$PWD/.marrow-lab/selected.json"
.marrow-lab/marrow-transfer receive "$PWD/.marrow-lab/selected.json"
```

Export refuses an existing file. After closing the export, the trial edits
source draft 1 and checks that the old review cannot export the new revision.
For an offline handoff, pass Circulation’s explicitly accepted output file
to `receive`. Circulation checks sender, receiver, run and digest. The local
command above checks only the fixed fixture and cannot verify acceptance.

Receive reconstructs the invented source in a separate temporary journal
and maps the pair to receiver IDs 1 and 2. It edits both copies of draft 1,
reopens the journals and replays the file. Both divergent revisions must
survive. The command reports that review is required and discards both
stores. Neither later edit travels in the pair. No app profiles, network
connections or grants are involved.

## Virtual power cuts

On x86-64 Linux with KVM, QEMU, mkfs.ext4 and glibc under `/usr/lib`,
use a trusted kernel with built-in virtio PCI, virtio block, ext4, devtmpfs
and serial console support. The [drill](workflow/power.blood) creates eight
temporary disk images and boots each twice with networking disabled.

```sh
blood run workflow.main -- power /absolute/path/to/vmlinuz
```

It terminates QEMU before and after pad and paired import commits.
Four more cuts cover an open Markdown prefix, a flushed staging file,
an unsynced link and a completed directory sync. Each reboot checks
the recovered state before retry. The host stays powered.

## Isolated Linux input trials

The optional desktop test needs Sway, swaymsg, Foot, wtype, the Blood UI
development libraries, wgpu-native v29 and a Vulkan driver compatible with
headless Wayland. The [fixture](desktop/seat_tests.blood) starts its own
private compositor and fresh CLI profiles.
Run separately after the headless workflow.

```sh
BLOOD_NO_VERDICT_CACHE=1 blood test --tag desktop -k "100 private" --show-output
BLOOD_NO_VERDICT_CACHE=1 blood test --tag desktop -k "keyboard attached" --show-output
BLOOD_NO_VERDICT_CACHE=1 blood test --tag desktop -k "private Inbox" --show-output
```

The keyboard-only trial checks multiline recovery after Escape, undo,
Ctrl+Enter and Inbox readback. See [claims](CLAIMS.md) for the lost first
character on initial keyboard attachment and the tested bounds.

In the private compositor, the desktop entry accepts
`--profile /absolute/disposable/profile --inbox`. The list shows six
rows per page, newest submission first. Use ↑ and ↓ to move one row
at a time. Enter opens the
highlighted draft in the same window. Escape closes the list. In the
editor, Escape and Ctrl+Enter both finish editing that draft and close
the window. Edits autosave. Reopen the Inbox to refresh a stale list.
This mode needs no Fibril binaries.

To include the [picker trial](desktop/tagging_tests.blood), build
`cli.main` as `blood-fibril` and `desktop.main` as `fibril-picker` in
the sibling Fibril checkout at `b6873cf5b4dbdc74e0ab3828f0a7ed88f38e13da`.
For the full suite, build the picker and run Marrow's tests with the
optional Wayland text-input-v3 SDK described below.

```sh
MARROW_FIBRIL="$PWD/../blood-fibril/blood-fibril" \
MARROW_PICKER="$PWD/../blood-fibril/fibril-picker" \
BLOOD_NO_VERDICT_CACHE=1 blood test --tag desktop --show-output
```

The picker trial saves locally, cancels tagging, rejects a stale selection
and attaches a tag after fresh review. Press Ctrl+K in the chooser, wait
for the search field, type and select with Down. Wait for the selection
to update and check the canonical name beside **Ctrl+Enter** before
pressing that chord. Queued keys can confirm before repaint. Plain Return
cannot attach a tag. After cancelling or committing an IME composition,
check the name and select it again. R reopens tagging and Escape closes the saved
view. Normal capture works without either Fibril binary.

After a successful attachment the local saved view reads current tags
by the saved reference. This optional lookup has a 500 ms timeout.
This is a snapshot. Other writers can change it.
Long lists and names with unsafe formatting show a count instead of
names. This includes zero-width spaces and narrow no-break spaces.
Marrow allows joiners between non-ASCII characters for scripts and
emoji. Some script marks and variation selectors trigger the count
only at the start or after an ASCII letter. Similar labels can still
look alike, and subdivision flag emoji trigger the count. The full
names and IDs remain unchanged in Fibril. See [display limits](CLAIMS.md).
An empty list shows **No shared tags**. A failed lookup shows **Current
tags unavailable** and leaves the acknowledged attachment successful.
Names stay out of the command reply. Close with Escape.

After window or query field focus loss, resume with Ctrl+K and select again.
For the idle keyboard recovery control and eight focused replacement cases use
`-k "private replacement loss"`. Set `MARROW_REQUIRE_TRACE=1` with the
[diagnostic build](https://github.com/phren0logy/blood-fibril/blob/b6873cf5b4dbdc74e0ab3828f0a7ed88f38e13da/lab/README.md#picker-confirmation-probe)
to require one matching confirmation per profile. Use invented data only.
Each focused case restores the seat with an idle keyboard and waits for
Sway to send a fresh keyboard enter with no held keys before injecting
the burst. Each runs once. Intact focused confirmation must attach
immediately. Negative cases require forwarding through Escape.
The separate 100-case test sends keys immediately on replacement. A first
press before focus requires cancellation, unchanged membership and a
successful tagging retry. It remains inconclusive for focused delivery.
If every key edge including Escape preceded keyboard focus and Sway
forwarded none, the test checks the original draft and empty membership
before sending a fresh Escape. This recovery cannot count as focused
delivery. Partial delivery never authorizes an extra Escape.
Use `-k "private editor launches"` for the stale cases alone and
`-k "private editor checks"` for the 100 unpaced replacements.
Use `-k "active picker keyboard removal"` for the already active query
without a prior window switch. This requires the text-input SDK below.
By default the harness builds disposable development binaries. To check
existing optimized builds, set `MARROW_RELEASE_DIR` to a trusted absolute
directory containing `desktop.main` built as `probe` and `cli.main` built
as `blood-marrow`. Record the revisions and hashes of all four programs.
Use `-k "resuming a picker"` for the cafe versus cafeteria selection.
Use `-k "delayed membership readback"` to stall only the optional
lookup after a real attachment. The test builds a disposable Blood
fixture and checks the saved ID through the original Fibril API.
Use `BLOOD_JOBS=1` on a busy host. Replacement, resume, delayed and picker IME
trials print the private Sway trace path and retain traces on failure.
Keep logs private. On a watchdog kill inspect the printed path.
The unpaced test reports elapsed time after each complete readback and
focus return. Its 420-second outer limit covers setup and all 100 cases.
The same shortened query can mean a dropped letter or an intentional
choice. Check the displayed target before applying it. Live desktop
rollout remains on hold.

### Optional input method SDK

The pinned UI backend detects the system protocol files at compile time.
The [composition test](desktop/ime_tests.blood) needs the standard
`wayland-scanner` client header and private protocol metadata for the
installed `text-input-unstable-v3.xml`. In a private build environment
expose them on the include path as
`third_party/text-input-unstable-v3-client-protocol.h` and
`third_party/text-input-unstable-v3-protocol.c`. Keep these SDK files
outside the checkout. Without them the composition trial reports an
inactive input method. Dead keys and the headless tests work independently.

The picker tests run both a single typing burst and a paced query.
After testing a disarmed confirmation, they append x and select a
different target so a delayed write of the earlier choice fails readback.
Separate cancellation cases press Down immediately, then Ctrl+Enter,
and require the original suggested tag on the one saved draft.
They check the private Sway server trace for delivery of marked text
before testing Ctrl+Enter. This requires Wayland server debug logging in
the standard text format. Successful runs delete the temporary trace.
For serial verification set `BLOOD_JOBS=1` and add
`-k "picker burst" -k "picker composition"` to the full desktop command.
Repeat the full command with `BLOOD_JOBS=8` for concurrent coverage.

## License

[MIT](LICENSE) © 2026 Andrew Nanton. The bundled Blood skill carries its
[own MIT notice](.agents/skills/blood/LICENSE).
