# Marrow

Marrow is an experimental [Blood](https://github.com/anomalyco/blood)
scratchpad. It saves unfinished text locally, sends a draft to the Inbox
on request and keeps its edit history. You can reopen a draft without a
tag service or network connection. Saving to the Inbox never publishes
Markdown, grants search access or delivers a copy.

**Use invented notes and disposable profiles only.** Isolated Linux and
macOS test installs are for evaluation. General desktop rollout is on hold.
On Wayland, losing the keyboard without a leave event can suppress blur
and the next focus event ([Blood #11641](https://github.com/anomalyco/blood/issues/11641)).
See the [Linux trials](CLAIMS.md#linux-release-review--desktop-hold) and
[Mac offscreen test](CLAIMS.md#mac-offscreen-capture-and-tagging--observed-once).

## Where other projects fit

Marrow searches its own Inbox. For [shared tags](docs/trials.md#confirm-a-shared-tag),
the desktop can pass a saved draft reference to Fibril in a separate
process. The body and native tags stay in Marrow. If the reply is lost,
check membership before retrying the tag edit. Never resubmit the draft.

[Reviewed profile transfers](docs/transfer.md) also work locally. The
separate [two-note trial](docs/trials.md#selected-note-transfer-lab) can use
Circulation for delivery. Neither Fibril nor Circulation is a Marrow package
dependency. See [how the Blood projects fit together](docs/blood-ecosystem.md).

## Try a disposable profile

Marrow is written in Blood. Blood 0.0.26 uses Clang 16+ to build the
native CLI and tests. Running the built CLI does not require Clang.
The [desktop package](desktop/package.blood) also uses Blood's `ui`
package, whose native C sources require Clang 19+ on Linux.
On the Clang 23 line use 23.1.8 or newer, or select another compatible
driver with `BLOOD_CC`. Blood warns that 23.1.5 can miscompile vectorized
loops at `-O2` and `-O3`.

For a quick check without Clang, run `blood check` and
`blood test --engine vm marrow/owner_tests.blood` with the locked
dependencies available. This runs eight owner tests. The larger Inbox
proof exceeded the VM step budget here. Use native verification below
for the complete headless suite and executable.

On a cold cache, run `blood pkg fetch` first and stop if
`git diff --exit-code HEAD -- package.lock` shows a change. Then verify the
locked packages and build the CLI. The [workflow](workflow/main.blood)
also checks the workspace, runs uncached headless tests and lints.

```sh
blood pkg fetch --frozen
blood run workflow.main -- verify
```

Use the same shell for the examples. Stop on any error. The private
creation mask applies to new files in this shell. Keep the account token,
unfinished text and history private.

```sh
umask 077
mkdir -p .marrow-lab
lab=$(mktemp -d "$PWD/.marrow-lab/run.XXXXXXXX")
profile="${lab:?}/swifts"
./blood-marrow --profile "$profile" init
./blood-marrow --profile "$profile" apply <<'EOF'
{"Edit":{"base":{"Capture":{"generation":0}},"note":{"text":"Swifts","tags":["roof"],"flagged":true}}}
EOF
./blood-marrow --profile "$profile" status
```

Check that `capture` shows generation 1 and the exact note above, and that
`inbox` is empty. Submit that acknowledged buffer with a fresh numeric
request ID.

```sh
./blood-marrow --profile "$profile" apply <<'EOF'
{"Submit":{"request":9,"displayed":{"version":{"Capture":{"generation":1}},"note":{"text":"Swifts","tags":["roof"],"flagged":true}}}}
EOF
./blood-marrow --profile "$profile" draft 1
```

Expect `{"Saved":{"id":1}}` and an Inbox draft at revision 0 with the same
text, tags and flag. Repeating the identical submission returns ID 1 again.
See the [CLI tests](marrow/main_tests.blood) and
[bounded replay proof](CLAIMS.md#proved-within-the-model).

## Work with the local library

Use the CLI built above and a fresh profile. The installed test builds
predate these commands. Do not point them at a new journal.

```sh
./blood-marrow --profile "$profile" library
./blood-marrow --profile "$profile" search 'Swifts' roof flagged
./blood-marrow --profile "$profile" quick-open 1 0
```

The [search](docs/search.md) should return `[{"id":1,"revision":0}]`.
Quick Open returns the selected current body as a JSON string, here
`"Swifts"`. It excludes tags, flags and history. Use the same ID and
revision for [Markdown preview](docs/markdown.md) or to
[review an append or prepend](docs/passage.md).

To file a draft, read the account and order from `library`, then choose
an Inbox ID and revision from that response. Supply those four arguments
in order to `archive` or `trash`. Both hide the draft from search and
retain its history. Desktop removal also moves a row to Trash. Neither
operation erases data. To bring a row back, read `library` again and use
`return-to-inbox ACCOUNT ORDER ID REV` with the Archive or Trash entry.
It returns to the top. A stale request exits 3. Recheck the library before
retrying, including after lost output.

The [isolated desktop trial](docs/trials.md) also supports filing.
[Choose Relay, Sonar or Press](docs/trials.md#choose-a-desktop-layout)
for each task with Ctrl+L, or use Ctrl+Shift+L to match all tasks.
The [wide workspace and proposal review](docs/trials.md#browse-linked-drafts-and-review-a-proposal)
use the same local journal. [Omarchy tray setup](docs/tray.md) and the
[mobile capture library](docs/mobile.md) are isolated trials.
In `--inbox`, Tab switches folders. A archives, D moves to Trash and U
restores a filed draft. Check the ID and press Y to confirm or Esc to cancel.

[Back up and restore](docs/backup.md) only when the entire private
journal may be copied, including hidden drafts and unfinished text.

## Recover a local save

* After exit 4 or a lost reply, reopen the same absolute profile with
  `status`. Check `draft ID` if saved. Retry an uncertain submission with
  the **same request ID and displayed buffer**. Preserve a corrupt profile.
* On `stale`, keep your pending text and compare versions. To edit a saved
  draft, use its current `Inbox` version as the `Edit` base. Never submit
  that Inbox draft again.
* For a Scratchpad, send `"OpenPad"` to `apply`. Read the active pad from
  `status`. Submitting a pad keeps its ID. Each `apply` reads one JSON
  command up to 1 MiB. Every note needs `text`, `tags` and `flagged`.

## Optional workflows

* [Edit one passage in a draft proposal](docs/proposal-edits.md). Keep
  the previous file private for recovery.
* [Preview selected Inbox snapshots](docs/transfer.md) between disposable profiles.
* [Try the private launcher](docs/private-launcher.md) on an isolated seat.

* [Review a Markdown proposal](docs/weftbook.md#review-and-publish-a-new-file)
  before any publication. Use one naming owner per destination folder.
  [Exit 4](docs/weftbook.md#cli-outcomes) can mean the file is already visible.
* [Test recovery after a lost tag reply](docs/trials.md#fibril-editor-recovery)
  with both CLIs and disposable stores.
* [Design and ownership](DESIGN.md), [verification evidence and gaps](CLAIMS.md)
  and [contributor instructions](AGENTS.md) cover the experiment and its limits.

## License

[MIT](LICENSE) © 2026 Andrew Nanton. The bundled Blood skill carries its
[own MIT notice](.agents/skills/blood/LICENSE).
