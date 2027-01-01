# Marrow design and implementation handoff

Can a floating editor catch the first keystroke, recover unfinished work
after restart and save exactly one draft when asked? Prove those three
behaviors on Linux under Wayland before expanding the editor.

The first target is Omarchy. Use the existing [Dashtext fork](https://github.com/phren0logy/dashtext)
as a behavioral reference in a separate disposable profile. Keep Marrow's
executable `marrow`, application ID `io.github.phren0logy.MarrowLab`,
IPC endpoint and data directory distinct. Use invented notes exclusively.
Leave installed libraries, desktop bindings and existing profiles untouched.

## Capture in Marrow, keep in Obsidian

Marrow is the workspace for quick thoughts and work in progress. For now,
anything worth keeping indefinitely goes to Obsidian. Design the Inbox
around deciding what to do next. Make the Obsidian handoff easy to find
and show which Markdown file will be written and what stays in Marrow.
Archive only sets a note aside locally. It never sends it to Obsidian.

Bring in and Send out are actions on the Inbox. Pasting is an explicit
new note. Automated deliveries can supply a stable numeric request so a
retry finds the same note even after an edit. Neither path takes over
unfinished Capture or Scratchpad text. Tagging follows the save and
refers to the same ID. Fibril owns shared context. Copy and plain text
output contain only the selected body. A reviewed snapshot can also
include local metadata. Circulation handles the separate file handoff.
Only the receiver decides whether to import it.

The three navigation choices answer “Where will I find this again?”
Capture and Scratchpad each resume their own text. Notes opens Inbox,
Archive and Trash. Filing changes a note's location. Search, flags and
tags narrow the Inbox without changing membership or creating copies.
Use the first nonblank line as the title and keep the full text editable.
Never match a note by its title. Two notes can have the same first line.

Follow [Drafts](https://docs.getdrafts.com/gettingstarted/) in letting
people type before deciding what to do with the text. Take the contextual
shortcuts from [Dashtext](https://github.com/phren0logy/dashtext).
Keep the same names and save outcomes across layouts. Show the destination
where the user writes. Keep folder navigation separate from commands that
move a note. Return to the edited note by ID and preserve matching filters.
These are design choices to test with users, not usability findings.

Relay, Sonar and Press change presentation. At full desktop size every
layout offers the same filing, linking, append and proposal actions.
An append keeps Capture intact. A proposal is an explicitly reviewed
draft file. Neither action moves the source note or approves its content.

| Event | Quick Capture | Scratchpad |
| --- | --- | --- |
| Open | Restore the local stash, including tags and flag | Reopen the active draft by stable ID or start a fresh pad on demand |
| Edit | Persist unfinished work locally, outside Inbox | Autosave to the same library draft |
| Escape | Hide and retain the stash | Hide and retain the active pointer |
| Ctrl+Enter | Create one Inbox draft and clear the submitted stash atomically | Promote the same draft to Inbox and clear the active pointer atomically |
| Reopen after success | Empty capture | Fresh pad on demand |

A Scratchpad already has an identity. Preserve its links, history, tags and
flag through promotion. Renaming the draft cannot break the active pointer.
Use the [reference behavior](https://github.com/phren0logy/dashtext/blob/032a362ab8c44fcd1c9ed3185945ba9612f884f9/crates/dashtext-core/src/store/scratchpad.rs)
to settle ambiguities. Keep the stash and active pointer device-local.

**Checkpoint** · The [CLI](README.md) runs the owner and recovery paths.
See [claims](CLAIMS.md) for the proof, Linux process and guest termination
drills, isolated editor, resident timing and picker trials. Desktop-wide
launcher IPC remains open.

## Reference review and ownership

[Upstream capture](https://github.com/joshuadavidthomas/dashtext/blob/e2c383a03d42fd0c7965f6da5410eaacfd97a1cf/crates/dashtext/src/capture.rs)
rejects blank text, removes trailing whitespace on save and stashes text
separately after creation. [The fork](https://github.com/phren0logy/dashtext/blob/032a362ab8c44fcd1c9ed3185945ba9612f884f9/crates/dashtext/src/capture.rs)
commits tags and flag with capture, then opens optional system tagging.
Keep the fork's pad identity. Start empty so a typed heading is real content.
Reject Unicode whitespace alone on either surface. Preserve exact text
including Markdown line breaks. Keep shared tagging optional after save.
This comparison is source-only.

One transition function handles live writes and replay. One accepted command
row reconstructs both the receipt and the changed surface. After an uncertain
commit, discard the connection, reacquire ownership and replay before checking
the original request. This avoids a separate stash-clear write. It costs a full
log replay per command and retains prior text. Profile-local draft numbers
identify saved rows. Receipts retain the immutable original buffer even
after Inbox edits. Compaction would have to preserve that evidence.
After local success, retry only the separate tag operation.

## First implementation sequence

1. **Measure focus early.** Use Blood's `ui` and `ui.app` packages to open one
   floating multiline editor. Verify the Linux renderer and linker. In an
   isolated Wayland session, type immediately on launch, hide and reopen,
   return focus to the previous app and check selection, undo, accessibility
   labels and clipboard ownership. Include composed Unicode, long Markdown
   pastes and CPU load. Record failures even when the window eventually opens.
2. **Model the owner.** Extend the pure action planner with a stash generation,
   draft IDs and revisions, active pad, Inbox and submission receipts. Use a
   deterministic in-memory implementation first. Route window events, stdin
   capture and launcher requests through the same commands. Define how empty
   submissions behave against the reference before adding a rule.
3. **Persist the transitions.** Evaluate Blood's `bsqlite` with one owner
   process per profile. Store an edit and its associated state changes in
   one transaction. Distinguish text displayed in the editor from text
   acknowledged as durable. Expose pending or failed saves and keep the
   buffer visible and copyable when persistence fails.
4. **Join the paths.** Add a minimal Inbox that can reopen saved drafts.
   Race two launchers against an empty profile. Confirm one owner, one active
   pad and recovery of both acknowledged requests after restart.

### Submission and recovery

Bind each submission to the displayed stash generation or pad ID and revision.
Reuse its request ID on retry. Resolve a matching receipt before checking for a
stale revision. Reject reuse with different input. Commit the receipt, resulting
draft ID and surface transition together. A second keypress with a different
request ID still cannot consume an already submitted generation. Never clear
newer typing when a delayed acknowledgement arrives.

| Drill | Required observation |
| --- | --- |
| Type, tag, flag, Escape, restart | All three fields return together. Quick Capture leaves Inbox unchanged. |
| Double submit or replay after a lost reply | Exactly one Inbox entry. A matching retry returns the original ID. |
| Kill before commit | Recover the last acknowledged state with no partial promotion. |
| Kill after commit and before acknowledgement | Recover the saved draft and receipt. Retry produces no duplicate. |
| Locked, full or unwritable store | Surface the failure, preserve the live buffer and allow copying and retry. |
| Rename a pad, hide, reopen and promote | Retain the same ID and history. Create the next pad only on demand. |
| Edit during submission | Preserve later text. Reject stale destructive actions and offer recovery. |

Use real process termination and restart for crash claims. A simulated error
only tests the handling of that error. Keep each run in a fresh temporary
profile. Reserve the ignored `.marrow-lab/` directory for disposable local
artifacts. Recreate test stores after model changes.

## Decision gate

Measure the reference and Marrow on the same machine with the same fixtures.
Define a cold launch as starting without an owner and a warm launch as
revealing a hidden window in a running owner. Record invocation, editable
focus, received text and durable acknowledgement separately. Check the actual
recovered content after restart. Keep trial counts and failures alongside
median and p95 timings.

- Require zero lost first characters in 100 cold and 100 warm Marrow launches.
- Require zero lost acknowledged edits and zero duplicate promotions in the
  recovery drills. Report the tested interleavings and storage conditions.
- Investigate failures before broadening scope. Decide whether the floating
  pad earns daily use independently of a larger library.

## Blood-only verification

Keep application code, fixtures, launchers, timing harnesses, tests and
automation in Blood. Use compiler commands and first-party packages. The
existing editor is a comparison target only. No separate scripting runtime
is needed for verification.

Run the [headless verification workflow](README.md#check-your-copy). Run the
[isolated Wayland trials](docs/trials.md#isolated-linux-input-trials)
separately under the `desktop` tag. Headless success leaves
focus, clipboard and compositor behavior unverified.

Use named examples with independent expected states. Explore short sequences
of edit, hide, submit, replay and restart with the Blood verify package.
Record bounds and whether exploration completed. Use Blood Oath for supported
pure invariants with proof replay and a broken control. Use Coag for longer
reproducible campaigns and reduce failures to ordinary Blood tests. Record
compiler compatibility before claiming coverage.

## After the capture trial

- **Local library** · The CLI scans current Inbox text, tags and flags.
  Quick Open reads a specific revision. Archive and Trash preserve history
  and receipts. A private backup restores the whole journal under a new
  account. Evaluate workspaces, pins, Process Inbox, batch undo, merge
  and Today's Note against real use before adding more persistent state.
- **Writing and review** · The CLI previews headings, lists and tables
  and supports reviewed append and prepend. The editor's writing focus
  enlarges text and keeps recovery controls available. Keep proposed
  changes separate until accepted.
  Test long comparisons with reachable decision controls.
- **Fibril and Avidity** · Save locally first. Offer a stable draft reference
  to [Fibril](https://github.com/phren0logy/blood-fibril) for shared tags.
  A failed request retries only tagging. Native tags remain local to Marrow's
  model. Fibril handles separately authorized passage search through
  [Avidity](https://github.com/phren0logy/blood-avidity). A reference alone
  grants no access to the draft body.
- **Weftbook and Obsidian** · Keep drafts autosaved and external Markdown
  writes explicit. Preview exports with relative provenance and mark proposals
  `status: draft`. Hold ambiguous proposals for review. Detect outside edits,
  protect existing destinations and test offline retries. Importing a proposal
  into Inbox leaves the source files untouched. Obsidian remains the durable
  note editor.
- **Optional exchange** · The [three-profile exercise](cli/offline_tests.blood)
  preserves distinct snapshots even on reordered delivery. Use the source
  receipt to distinguish arrival from revision order. This local exercise
  leaves multi-peer Circulation delivery open. For continuing edits use
  [one reviewed history](docs/transfer.md#sync-one-saved-history) between
  two fresh disposable profiles. The [journal](marrow/store.blood) records
  a saved revision's writer, counter and parent alongside its command.
  The first saved revision identifies the draft across profiles. Promotion
  starts at the submitted Scratchpad text. Earlier typing, the stash, active
  pointer, grants and external files stay local. Archive and ordering are
  local. Trash and restoring from Trash create revisions.

  The [branch rules](marrow/replica.blood) wait for ancestors. The
  [file caller](marrow/sync.blood) requires the entire history. A reviewed
  import joins it in one journal row under the profile writer lease.
  Replay of a known revision adds nothing. A single tip updates the local
  draft. With competing tips the local view stays in place, even in Trash.
  Ordinary edits follow only the displayed branch. Explicit resolution
  records a new revision with all reviewed tips as parents. An unseen
  branch arriving later still needs review. See [bounds](CLAIMS.md#offline-draft-branches).

  For future sign-in sync, the open editor owns profile writes. Route
  incoming revisions through that owner or defer them while it is busy.
  Never let a background process replace an open buffer. Recheck its
  displayed revision before applying changes and keep unfinished edits
  for review. Without an editor, acquire the same exclusive ownership
  before writing. Editor coordination and automatic transport remain open.

Evaluate other platforms separately. Existing-data transition, global
shortcuts and production cutover are outside this experiment.

## Optional tag picker agreement

Marrow commits the local save and freezes the opaque profile token and
decimal saved ID before opening Fibril. A recovery
attempt must never take its target from the currently focused draft. A
writable clone or rollback can reuse numeric IDs for different notes. Give it
a fresh profile token before registering new references. Replication writer
identity is a separate concern.

Fibril owns [selection and confirmation](docs/trials.md#confirm-a-shared-tag).
Marrow reports the local save separately from the
[tagging result](desktop/tagging.blood). Retry tagging alone. Resolve
uncertain registration by replaying the same tuple and revision. Read
back uncertain membership before any new edit.
The private seat exercises cancellation, stale selection and successful
attachment. Switching to an unrelated application mid-picker remains open.

## Editor acknowledgement boundary

Every note command targets one absolute disposable profile. Only
`receive` and `text` can use the desktop's configured profile when
`--profile` is absent. Explicit initialization separates an intentional
blank profile from a missing store.
The full replacement command requires text, tags and flag. Text edits in
the editor change only the visible text.

The [editor controller](marrow/keys.blood) serializes one outstanding write.
Ctrl+Enter freezes the current note until its exact edit is acknowledged.
Later typing is handed back separately on success. Escape goes to the
input method or popup first, then waits for the visible edit. Failed writes
retain text and intent for copying and retry. Reload before retrying. An
uncertain edit can advance only from the same base or an exact successor.
Keep conflicts open for review. The desktop adapter still has to present
these states and retain the returned later buffer. The CLI remains a
low-level command interface and rejects unacknowledged submissions.

## Local text exchange

An app sends one selected body on stdin. A successful save returns one
reference containing the profile token, Inbox ID and initial revision.
The caller keeps the reference separate from the document. Retrying a
delivery returns the original receipt even if the note has since changed.
For output, resolve that reference against one snapshot and refuse missing,
filed or revised notes. Never guess which note was most recently added.
Select ranges from that same revision in source order. Preserve original
line numbers for review. Reject the entire request if any selected line
is missing, repeated or out of order.
This assumes a distinct profile token per independent store. A reference
does not authenticate a caller or distinguish divergent database clones.

The [formatter](marrow/text_exchange.blood) changes only an outgoing copy.
The desktop previews transformations and reopens the selected revision
before copying. The phone trial reviews local files. Neither path infers
a recipient from text or tags. Cross-device review remains a separate
[Circulation operation](docs/transfer.md).

## Private Wayland input probe

The [Marrow executable](desktop/main.blood) handles desktop views and
command line operations against the same profile. The Blood UI
backend derives a lowercase app ID from the opening title, so the private
Sway rule targets `io.github.phren0logy.marrowlab`. Never install the rule.

The [seat fixture](desktop/seat_tests.blood) launches Sway with headless
outputs, Pixman and Xwayland disabled. It creates a fresh HOME and runtime
directory. Each child gets an explicit environment and every compositor
request names the private socket. Attach a keyboard before opening a
window. On a seat initially lacking a keyboard the first character can
arrive before the client subscribes to keyboard events. Do not send a
dummy key or delay typing after map to conceal this failure.

Open Foot as the previous application. Launch the probe, type “buy pears”
once the compositor reports its app ID, move the window to Sway's
scratchpad, reveal it and append “café Δ” on a new line. Escape flushes
the note and closes the window.
Typing “back” and Return must reach the waiting Blood reader inside Foot.
Reopen in a new process, append a third line, undo its trailing typo and
send it to Inbox. The CLI checks the exact saved note and empty capture.
This tests a compositor reveal and a process restart. A resident owner
with a launcher and a true application hide/reopen remains a separate gate.

The [session adapter](marrow/session.blood) binds the profile token to
each write under the transaction lock. The UI owns selection and undo via
Blood's document package. One poll batch is flushed synchronously, so a
large journal can block input. Command line operations do not need a window.

## Profile and retry ownership

A new store commits one 128-bit random account token alongside the empty
journal schema. Reopening reads that token. A fork validates a single
ordered command snapshot and recreates it under a fresh token in a new
store. The history writer uses the first 128 bits of a domain-separated
BLAKE3 hash of that token. Forks and restores keep the original journal
IDs and use their new writer for later saves. The counter advances past
every accepted revision in the profile. It is independent of local draft
numbers and submission receipts. No live registry detects copied files or
restored old profiles. Use a fresh fork before authoring independently.
Reject a missing or malformed identity. Never synthesize one on read.

After an uncertain registration, repeat the exact binding. For a tag
edit, use the frozen reference and read current membership. Observing
the intended state does not establish who changed it. Require review if
the outcome differs or the tag ID is unknown. Do not infer that a failed
read means a tag is absent. The process drill discards replies at the pipe
and interrupts an incomplete edit before EOF. The caller never retries a
local submission to repair shared tags.

## Store-backed window review

The CLI remains the JSON boundary. Both
surfaces share profile validation, command transitions, receipt comparison
and the transaction writer. The UI session adds only keyboard intent,
the visible snapshot and acknowledgement ordering. It freezes text at the
first submit chord in a batch. A subsequent edit in that batch can use
only the expected blank capture generation. On conflict leave the text
available for copying. A stale session cannot write to a replacement
profile even if its numeric generation matches.

Keep the keyboard trial isolated. The window needs a disposable profile,
a private compositor and the lab environment guard. The default is Quick
Capture. Use `pad` or `inbox` after the profile path to start in another view.
Ctrl+1, Ctrl+2 and Ctrl+3 select Quick Capture, Scratchpad and Notes
respectively. Use Command on macOS.
The renderer, multiline document, keyboard commands and selection belong
to desktop. The CLI exposes no renderer or clipboard operations.

Quick Capture, Scratchpad and Notes share one app. On a disposable
seat, later invocations request a view through [profile locks](desktop/launcher.blood).
Acknowledgement confirms receipt only. Verify the active view and
keyboard focus before typing. Preserve a visible unresolved edit for
copying or retry. Keep the [binding](docs/private-launcher.md) private.

Keyboard enter marks readiness. A key sent before enter may never reach
the client. Composition stays separate from the draft and blocks editor
shortcuts until cancellation or commit. [Caret layout](desktop/caret.blood)
tracks wrapped text and composition. Actual candidate placement remains
unverified.

## Selected-note exercise

The [transfer fixture](marrow/transfer.blood) owns approval of a single
ordered pair of invented notes for one destination. Approval covers exact canonical bytes,
including the source account, saved ID, revision and current native note.
On reopen a different revision invalidates approval even if the text was
restored. Private drafts, unsaved capture, the active pad, history,
receipts and external references stay local.

Circulation owns transport of the approved example. Marrow owns local
conflicts. A fresh receiver uses the existing submission receipt for
two reserved fixture requests. One writer lease covers fresh-state checks,
both edits and both receipts. Reuse the same command recorder as capture
so replay never needs a second journal format. Replay after a local edit leaves that edit
in place. The disposable consumer reconstructs the invented sender
locally to compare the two revision-one heads with their common base.
Each side refuses the other edit against revision zero. The conflict
remains for review. Only Circulation binds acceptance to the endpoints,
run and digest before releasing bytes. Follow the
[interrupted handoff procedure](docs/trials.md#selected-note-transfer-lab)
before consuming the released file. The requests
only work for this approved pair in disposable stores. This exercise
provides no general peer identity or automatic conflict resolution.

## Review and remaining acceptance work

* **Saved selection.** Use the same Inbox lookup as reopening. Preview
  binds the exact Markdown, profile, saved ID, revision and absolute
  destination. Publishing rereads the owner under the writer lease after
  stdin closes. Comparing the regenerated JSON avoids a second approval
  parser or persisted grant. Flush a private sibling and link it exclusively
  because atomic replacement could erase an outside edit. Check sibling
  names for ASCII case collisions before staging. Verify a fresh link
  and a lost-reply retry through the same bounded, no-follow readback.
  Only the draft marker and exact body leave
  Marrow. Fibril owns Review exclusion. Check the exported file there.
* **Capture and editing.** Keep one Inbox row per submit across restart.
  Existing private-seat tests cover focus, retry, IME and multiline cuts.
  Arrow keys follow logical lines by grapheme column across short lines.
  A rejected blank submission still persists the visible deletion.
  The isolated recovery trial copies a losing buffer into a fresh pad
  after a competing edit. Real desktop clipboard managers remain untested.
  Failed saves must leave copyable text and the prior saved revision.
* **Recovery.** Keep local receipts distinct from delivery acknowledgements.
  Interruption drills cover pad promotion and both selected notes across
  commit. Killing a proposal writer can leave a partial or complete
  private sibling. A reboot before directory sync may lose the link.
  Any visible proposal must be complete. After linking, the sibling and destination share
  an inode. Review leftovers before sharing the folder. Retry the original
  approval without deleting files or overwriting an occupied destination.
* **Tagging.** Keep live deployment on hold. Require a candidate-specific
  check of immediate input after keyboard replacement, cancellation and
  retry. Compare selected and stored IDs and path results, one draft and
  restored focus. Resolve the earlier mismatch or demonstrate a safeguard
  against truncated input before proposing release.

## Reopening saved drafts

The isolated `inbox` view opens the saved order with new entries first.
Rows carry the original ID, displayed revision and a short preview.
Moving between rows never writes to the store. Enter rereads the account,
membership and revision before opening an editor. New arrivals cannot
shift the selected ID. A stale selection stays in the list with a message.

The list polls one event at a time so keys after Enter stay queued for
the editor. Both surfaces use one window. The editor reuses the same
revision checks, history and failure handling as capture. Reading a saved
buffer has one implementation shared by CLI readback, retry and reopening.
Closing a saved draft never submits it again or opens a tag picker.
The list refreshes on focus and once per second while focused. Pending
filing and stale state suspend polling. R reloads. Shift+Up or Shift+Down
moves a row. Tab changes folders. The [folder controls](docs/trials.md)
show the draft ID and destination before filing. Escape or a reported blur
cancels the prompt. After a confirmed move the list selects the next row
or clamps to the last one. An unexpected disappearance still blocks edits.
Filed drafts stay read-only until restored and keep their original history,
receipts and ID. Ctrl+Shift+S can
rescue a conflicting saved edit into an unused Scratchpad. The winning
draft stays intact. [Imports](docs/transfer.md) preserve capture state.
An [existing proposal edit](docs/proposal-edits.md) retains the old file.
Use fresh disposable profiles for the changed journal.

## Saved view and picker

The optional Quick Capture invocation adds `tag API PICKER STORE` after
the profile argument. All three paths must be absolute and trusted. Keep
the picker opt-in. A normal submission only requires Marrow. After local
commit, freeze the account and saved numeric ID and present a read-only
saved view. The binding goes to the API over stdin. Only the catalogue
directory and resolved object ID go to the picker. No body, title, native
tags, path to the draft or access grant is part of registration.

A single saved view owns the reference across retries. While that view
is active, keyboard actions can close it or retry tagging. They cannot
issue another local command. A missing picker reply triggers a get on
the original reference. Only Review and Attached can display names.
Show observed tag names for review and require
a new action to launch again. Explicit stale registration discards only
the rejected revision. Unknown registration retains the original revision.
After the picker confirms a write, preserve that outcome. Give the
optional membership query 500 ms before emitting the existing status.
This keeps the catalogue lock clear for immediate callers and reserves
most of their five-second reply budget. Recovery of an unknown outcome
still uses the full lookup budget. An unavailable snapshot cannot undo
success or supply old names. Membership cannot identify the last change.

Quote each complete name in the local view. If the quoted list exceeds
48 UTF-8 bytes or contains unsafe separators or directional controls,
show the count with an omission notice. Never shorten stored names.
The picker process currently runs synchronously. Focus restoration relies
on the compositor and the picker must close before Marrow can process input.

Fibril owns IME composition and tag selection. Starting composition
disarms the previously selected row. After cancellation or commit the
user must select the intended canonical tag again before confirming it.
Marrow tests that behavior through the chooser and catalogue, without
adding picker state to the local save path or changing the reply protocol.
