# Edit an existing draft proposal

Replace one selected passage in an existing local Markdown proposal with
the text of a saved Inbox draft. The [Weftbook boundaries](weftbook.md)
still apply, including one owner per folder and approval of the exact
change. Use disposable data. The [publisher](../marrow/proposal.blood) for
new files is unchanged.

## Preview and publish

Save the replacement in Marrow first. Send the exact passage on stdin.
Every byte counts, so use `printf %s` to avoid an extra newline. Continue
in the [disposable profile](../README.md#try-a-disposable-profile), where
draft 1 reads `Swifts`.

```sh
mkdir -p "${lab:?}/Proposals"
dest="$lab/Proposals/Roof.md"
(set -C && printf '%s\n' '---' 'status: draft' 'x-roof: slate' '---' 'Bats nest here.' 'See [source](../Decision.md).' > "$dest")
(set -C && printf %s 'Bats' | ./blood-marrow --profile "$profile" preview-edit 1 "$dest" > "$lab/edit.json") &&
cat "$lab/edit.json"
```

The review contains the account, draft ID and revision, destination,
complete `source`, `before`, `after` and complete `markdown` result. Keep
it private. Check the passage, the result and every relative link. After
explicit approval, send the unchanged review.

```sh
./blood-marrow --profile "$profile" publish-edit 1 "$dest" < "$lab/edit.json"
```

| Exit | Result | Action |
| --- | --- | --- |
| 0 | `updated` | Exact bytes were synced and read back. |
| 0 | `matching_bytes` | The file already holds the approved result. This does not show who wrote it. |
| 2 | `no_selection`, `invalid_review`, `invalid_destination`, `invalid_utf8` | Correct the input. |
| 3 | `not_draft` | Use the source editor. Marrow edits only one plain top-level `status: draft`. |
| 3 | `missing_passage`, `ambiguous_passage`, `unchanged` | Select exact, unique body text that differs from the draft. |
| 3 | `stale` | The draft or file changed. Compare and review again. |
| 3 | `unavailable`, `linked`, `permissions`, `staging_failed`, `exchange_failed`, `occupied`, `too_large` | Marrow could not edit safely and left the proposal alone. |
| 4 | `conflict` | Both versions remain. Compare the proposal with the hidden sibling named in the message. |
| 4 | `updated`, `unknown` or a lost reply | Inspect the file and folder, then retry only the identical review. |

Metadata is never editable here, so an edit cannot promote a proposal.
Text resembling frontmatter stays inert in the body. An empty draft is
refused, so this command cannot delete a passage.

## How the write stays safe

1. Read the review, take the writer lease and regenerate the whole review
   from its source and the current draft. Any different byte refuses it.
2. Check that the file still equals the approved source, is a regular file
   and has a single name. Copy it to a hidden sibling to retain permission
   bits, write the result there and flush it.
3. Recheck the file's bytes, inode and times. Then exchange the two names
   in one step. No fallback exists when the filesystem lacks exchange.
4. Inspect the displaced file. If it is not the approved source, exchange
   again to restore the outside edit. If anything else changed, keep both.
5. Sync the folder, read the result back and check the displaced file once
   more before removing it.

The metadata check recognizes a deliberately small form and is not a YAML
parser. It refuses quoted or commented status values, duplicate or unusual
keys, continued status values, a byte order mark and unbalanced quotes or
brackets before the status line. An apostrophe in a title above the status
line is therefore refused. Move the status line up in the source editor.

## Evidence and bounds · observed and sampled

Linux x86-64, Blood 0.0.26, invented data. The tests ran on MemFs and tmpfs.
The example above ran once on btrfs, including retry, refusal after an
outside promotion and refusal to edit the promoted file. Assume a trusted folder
without hostile parent replacement and a single naming owner.

* [Races](../marrow/proposal_edit_tests.blood) run the real replacement
  code on MemFs. One outside save, replacement or deletion lands before
  each filesystem call. Pairs cover a replacement followed by a later save
  or replacement. The latest outside bytes always survive. Stopping before
  each call leaves one complete version, and the same request recovers.
  These are exhaustive for those schedules, not a proof for others.
* The [built CLI](../marrow/proposal_edit_cli_tests.blood) edits a 0640
  file, retries it and refuses symlinks and hard links. Twenty two-profile
  races and 40 kills at sampled delays leave a complete version. Kill
  timing varies by machine and may miss some steps. One run stopped 34 of
  40 processes. The new text was in place in 12 rounds before the retry.
* Three disposable mutants fail the intended assertions. They used rename
  in place of exchange, skipped the displaced-file check and followed
  symlinks.

Open gaps:

* An editor that opened the old file before the exchange can still write
  to it after the final check. Those bytes are lost when Marrow removes
  the displaced file. Close the proposal in other editors first.
* A reader can briefly see Marrow's text before a late outside edit is
  restored. A sync service could copy that moment.
* Permission bits are retained. Owner, ACLs, extended attributes and
  creation time are not checked. The inode and modification time change.
* A stopped process can leave hidden staging siblings holding complete or
  partial text. Marrow does not clean them up. Review them before sharing.
* No power-loss, macOS, network filesystem, Obsidian or Fibril check
  ran for edits. There is no `verify` model of the exchange protocol.
* Reviews are limited to 1 MiB of JSON, which includes both full texts.
