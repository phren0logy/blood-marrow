# Reviewed Inbox snapshots

Use only invented notes and two distinct, initialized disposable profiles.
The existing two-argument [Circulation trial](trials.md#selected-note-transfer-lab)
still uses its exact fixed pair. These profile commands are a separate local
exercise. They do not release files to a peer or authenticate a sender.

Build `blood build cli.transfer.main -o .marrow-lab/marrow-transfer` in a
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
the [recorder](../marrow/store.blood) submits each missing snapshot and
restores any existing stash before commit. Capture generation advances
twice per new note and once more when restoring a nondefault stash.
Reopen a stale capture editor before continuing. Replays compare the
original receipt and preserve subsequent edits. The local request is
the first eight BLAKE3 bytes, little endian, of
`marrow-transfer-v1/ACCOUNT/ID/REVISION` with decimal numbers.
This assumes unique source identities and no request collisions. Different
content under a used request refuses the batch. An identical capture with
a colliding request is indistinguishable from replay. Keep the reviewed
packet for provenance. The journal has no separate origin map.

Blood 0.0.26 [CLI examples](../cli/transfer_tests.blood) exercise two
real temporary stores, stale reviews, changed files and replay after edits.
[Memory filesystem examples](../marrow/transfer_tests.blood) include a
two-item overlap, conflicting second receipt, preserved pad and stash,
and a new revision. These are observed cases. Maximum workloads, concurrent
path changes, collision resistance, power failure and desktop behavior
remain unverified. The upstream Weftbook comparison was unavailable offline.
