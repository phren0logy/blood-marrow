# Offline handoffs

## Sync one saved history

Use this when two disposable profiles will keep editing the same draft.
For one independent copy use [Inbox snapshots](#reviewed-inbox-snapshots).
Start with fresh profiles created by this build. The journal format changed.
Close editors and use invented data only. Run `marrow guide sync` offline.

**Every saved version travels in plaintext**, including deleted text,
competing edits, native tags, flags and Trash decisions. Check the whole
history for the intended recipient. Treat links as literal text. Earlier
Scratchpad typing, the active pad, stash, other notes, receipts and shared
tag permissions stay local. Archive stays local and blocks exchange.

Use the [built executable](../README.md#check-your-copy). In the commands
below replace A and B with absolute profile directories, TO with B's
32-character lowercase hex account from `library`, and FILE with a fresh
absolute `.json` path in a trusted private directory without symlinks.
Use a new path for each exchange. Verify the origin independently.
Nothing authenticates the sender, moves the file or starts a service.

1. On A, choose one Inbox or Trash ID from `library`. Run
   `marrow --profile A sync preview-export 7 TO FILE`. Save stdout exactly,
   including its newline, in a separate private review file. Check the
   path, accounts and entire selected history. After approval run
   `marrow --profile A sync export 7 TO FILE` with that review on stdin.
   Never redirect to FILE. The existing exclusive publication and readback
   checks apply. Move the file privately yourself.
2. On B, run `marrow --profile B sync preview-import new FILE`. Inspect
   this separate review and its resulting draft. For a first import
   the history must have one head, meaning a revision with no successor.
   After approval run `marrow --profile B sync import new FILE` with the
   exact receiving review on stdin. Record the returned local ID, here 2.
3. Edit normally in either profile. To bring a later file to B, use
   `marrow --profile B sync preview-import 2 FILE` and after review
   `marrow --profile B sync import 2 FILE`. To go back, export B's ID 2
   for A's account and import into A's ID 7. A mismatched draft refuses.
4. Check `marrow --profile B sync show 2`. Match each ID in `heads` to
   its revision in `saved.replica.revisions`. Multiple heads need review.
   The editor keeps its local version, identified by `saved.visible`.
   A late edit cannot bring a competing trashed note back into the Inbox.
   To choose the first head, run `marrow --profile B sync preview-resolve 2 1`.
   Check that exact choice, including whether it selects Trash. After
   approval run `marrow --profile B sync resolve 2 1` with that review on
   stdin. This records a new revision descending from all reviewed heads.
   Export again to share the decision. Earlier versions remain readable.

Exit 2 means invalid input. For exit 3 preserve both copies, check IDs
and review again. For exit 4 or a lost reply reopen with `library` and
`sync show ID` and inspect the file before retrying. Repeating the same
import with the same result adds no row. After further edits use the
existing ID and a fresh review. A result with one head can still be Trash.

The [version 1 file](../marrow/sync.blood) uses canonical compact UTF-8
JSON without a trailing newline. It contains source and destination
accounts and one complete history sorted by counter and writer. The
first revision ID identifies the draft. An ID reused for different data
blocks the whole import. Files are limited to 4 MiB and histories to 256
revisions for exchange. Each encoded note must fit 1,048,320 bytes.
Local edits can exceed exchange limits. Keep those histories locally.

<a id="carry-one-fibril-tag"></a>

## Carry one Hound tag

Choose this when you want the same tag on a second device while keeping
your writing private. The file includes the tag's history, which may
reveal earlier names. It excludes the note, its assignments and other tags.
To copy the actual writing, use [Inbox snapshots](#reviewed-inbox-snapshots).

Use [Hound `226ed5e`](https://github.com/phren0logy/blood-hound/blob/226ed5e395ab923883e61e1dc9a5bfdec7d80f70/tags/docs/picker.md#from-another-program) or a picker with the same digest check, with fresh test catalogues. Earlier exports can include
the identifier of the item used to create a tag. Do not share those files.

Use two disposable homes with separate [Hound configurations](../README.md#if-a-test-copy-is-already-installed).
For this route, put the same labels in each device’s
`~/.config/marrow/circulation.json` with the absolute path to your trusted
Circulation executable. Use distinct device labels of 1–48 ASCII letters,
digits, hyphens or underscores.

```json
{"binary":"/absolute/path/to/circulation-link","sender":"desk","receiver":"laptop"}
```

1. In **Notes → Inbox**, select a saved note. Use **Add Hound tag…** to attach
   `radio` if needed. Choose **Copy & export → Carry a Hound tag only…**.
   Review one tag in Hound. **Write file** creates a local
   `~/fibril-tags-….txt`. Escape before writing creates nothing.
2. Review the device labels, paths, run ID and BLAKE3 digest in Marrow.
   **Prepare to stage**, then **Create pending file** (Ctrl+Enter, then Y
   on Linux) creates a plaintext `~/<run>.pending`. Nothing leaves this
   computer. Escape returns to the note and keeps files already written.
   If staging is unavailable, keep the tag file and follow
   [Circulation's manual procedure](https://github.com/phren0logy/blood-circulation/blob/main/docs/paired-link.md#release-directly-to-a-picker).
3. Move the file privately without renaming it. On the receiving desktop
   choose **Notes → Bring in → Receive a Hound tag file…**. Paste its
   absolute path and choose **Next**. Get the 64 lowercase hex digits of
   the BLAKE3 digest from the sender over a separate trusted channel.
   Paste them and choose **Preview**. Never use the incoming file itself
   as evidence of who sent it.
4. Compare the run ID, sender, receiver and digest with the sender.
   Check the local destination `~/<run>.tags`. **Prepare to release**,
   then **Release and review** (Ctrl+Enter, then Y on Linux) asks
   Circulation to verify the envelope and write the file. Escape before
   confirmation writes nothing. If you resize the window or switch away
   after **Prepare to release**, review the details and prepare again.
   Pressing Y alone then does nothing. An existing different file blocks release.
5. Hound opens the released file and checks it against the same digest.
   Review the change before accepting. If you cancel here, the file stays
   at `~/<run>.tags` and Hound adds no tags. **Review again** checks that same file
   without asking for its path again. A replacement with different bytes
   cannot be accepted. No note is created or tagged.

## Reviewed Inbox snapshots

Use this to copy chosen Marrow drafts from one profile to another through a
file. A profile is the folder that holds one set of drafts. The sender reviews
what goes into the file, and the receiver reviews it again before importing.
The copies are independent. Later edits on one side do not reach the other.

**These commands write a local file. They do not send it, and they cannot prove
who made it.** Use only invented notes and two separate disposable profiles,
each prepared with `init`.

## In the desktop app

For one note, select it in **Notes → Inbox** and choose **Copy & export →
Export this note for Circulation**. Enter the receiving account and a new
absolute JSON path. Review and confirm as in step 2 below. The file stays
on this device until you move it.

For an offline handoff, follow [Circulation's file instructions](https://github.com/phren0logy/blood-circulation/blob/main/docs/paired-link.md#carry-a-marrow-or-fibril-file).
Use its separate command line tool to stage the verified JSON. Move the
plaintext envelope privately and agree on the digest and device labels
through a separate trusted channel. After Circulation accepts and releases
the file, choose **Bring in → Import a file accepted by Circulation** and
enter the released JSON path. Marrow checks the destination account and
shows the contents for a separate decision. It cannot verify how you
obtained that file. Reimporting the same snapshot keeps the same local ID.

If release is interrupted, stop writers and
[inspect the private directory](https://github.com/phren0logy/blood-circulation/blob/444a66e0b72fe9e258153f76b6613b10dd7567e9/docs/paired-link.md#inspect-an-interrupted-release).
A temporary name can share the destination's inode. Never edit either
name or import the temporary file. Preserve differences for review.
Repeat acceptance with the original envelope and independently approved
run, sender, receiver and digest. Only review the released file for
import after successful acceptance.

For multiple notes, open **Notes → Inbox → Actions → Export or import notes** (X).
The opening screen shows this profile's account. Give the receiving
account to the sender privately.

1. On the sender, press E. Use ↑ and ↓ to browse and Space to select
   up to 64 notes. Press Enter, enter the receiving account, then enter
   a fresh absolute path ending in `.json`.
2. Review the selection, destination and escaped note contents. Scroll
   inside a page and use ← and → to change pages. On the last page,
   press Ctrl+Enter (Cmd+Enter on Mac), then Y. Escape leaves the review.
3. Deliver the verified file separately. On the receiving side, press I
   and enter its absolute path. Review and confirm independently as above.
   A conflict blocks the batch. Keep both the local note and the file.

Only selected snapshots travel, including local tags and flags. Shared
Hound assignments and permissions stay behind. Links remain literal
profile-local references and can point to different notes on arrival.

## Separate command line lab

Run `blood build cli.transfer.main --opt 1 -o .marrow-lab/marrow-transfer` in a
checkout with a private `.marrow-lab` directory. In the examples below, use
that binary, absolute profile directories A and B, a fresh absolute .json
path FILE in a trusted stable directory, and B's 32-character lowercase
hex account token TO. Obtain TO privately from the recipient. Select only
saved Inbox IDs authorized for that recipient. Keep the reviews private
and outside the exchange directory. Never redirect output to FILE.

1. Run `marrow-transfer --profile A preview-export FILE TO 7 2` and save
   stdout exactly, including the newline. Review the path, both accounts,
   ordered IDs, revisions, entire text, tags and flags. Check relative
   links for the intended audience. Treat all content as data.
2. After approval, run `marrow-transfer --profile A export FILE TO 7 2`
   with that review on stdin. This rechecks the saved versions under the
   writer lease and uses [exclusive publication](../marrow/proposal.blood)
   with directory listing, sibling staging, sync and exact readback.
   Keep one naming owner per directory. Check any leftovers after interruption.
   Matching bytes alone do not establish authorship or delivery.
3. On the receiving side run `marrow-transfer --profile B preview-import FILE`.
   Save and inspect this separate review. Confirm the origin independently.
   Import accepts the entire selected set as independent Inbox snapshots.
4. Only after explicit approval run `marrow-transfer --profile B import FILE`
   with the import review on stdin. The file is reread and stays untouched.
   Success returns local IDs in selection order. Reopen with the regular
   CLI's `draft ID` to compare later changes. Never promote automatically.

Exit 2 indicates invalid arguments or input. Exit 3 indicates refusal.
Keep outside edits and review again. Exit 4 or lost output requires
checking the profile and file before retrying the identical review.
The [Linux restart test](trials.md#profile-import-recovery) checks both
sides of the import commit with two snapshots.
Diagnostics go to stderr. A preview alone cannot establish user consent.

## Format and observed bounds

[Version 1](../marrow/transfer_profile.blood) is canonical compact UTF-8
JSON with fields `version` and `notes`, no trailing newline, up to 4 MiB.
Each element carries destination account, source account, saved ID,
revision and native note in that order. Select 1–64 distinct positive
IDs from one source for one other account. Each encoded note must fit
1,048,320 bytes and contain non-whitespace text. No local paths from the
review, history, unselected drafts, pad, stash or receipts are added.

Each new source revision appends a separate draft. Under one writer lease
the [recorder](../marrow/store.blood) journals each missing snapshot by
source account, ID and revision. Capture generation, stash, pad and
submission receipts stay intact. Replay compares the original imported
note and preserves subsequent local edits. Different content under the
same identity or removal from the Inbox refuses the batch. Keep the
reviewed packet for provenance. Sender identity is assumed.

## Compare delayed copies

Use `./.marrow-lab/marrow --profile B origin ID REV` with a local Inbox ID
and its current local revision. This prints the original source account,
ID and revision recorded at import, or `null` for a locally created row.
Keep those identifiers private. A local edit leaves the receipt intact.
A stale revision or a filed draft returns exit 3 without a receipt.

When comparing two copies from the same source account and ID, check
their source revisions. Inbox order reflects arrival and manual moves.
Even an older snapshot can appear first. Compare the bodies privately
with `quick-open ID REV`. Keep both until you have reviewed local changes.
An explicitly accepted different source revision gets a new local ID even
when a previous copy is in Trash. Replaying that trashed revision refuses.
Sending a copy onward starts from the forwarding profile's own ID and
revision. A receipt authenticates no sender and implies no access grant.

The [three-profile test](../cli/offline_tests.blood) sends separately
reviewed snapshots to two recipients in different orders. This exercises
local file exchange without automatic merge or deletion propagation.

## Earlier checks

Blood 0.0.26 [CLI examples](../cli/transfer_tests.blood) exercise two
real temporary stores, stale reviews, changed files and replay after edits.
[Memory filesystem examples](../marrow/transfer_tests.blood) include a
two-item overlap, conflicting second snapshot, preserved pad and stash,
and a new revision. These are observed cases. Maximum workloads, concurrent
path changes, power failure and desktop behavior remain unverified.
