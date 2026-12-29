# Edit an existing draft proposal

This replaces one passage in a Markdown file with the text of a saved Marrow
draft. The file must already say `status: draft`. Marrow calls such a file a
**proposal**, because someone still has to approve it. Marrow shows the full
result first and changes the file only after you send that review back.

The [rules for shared notes](weftbook.md) still apply, including one owner per
folder and approval of the exact change. Use disposable data. Creating a new
file uses a [separate command](weftbook.md#review-and-publish-a-new-file) and
[separate code](../marrow/proposal.blood).

## Preview and publish

Save the replacement in Marrow first. Send the exact passage on stdin.
Every byte counts, so use `printf %s` to avoid an extra newline. Continue
in the [disposable profile](../README.md#try-a-disposable-profile), where
draft 1 reads `Swifts`.

```sh
mkdir -p "${lab:?}/Proposals"
dest="$lab/Proposals/Roof.md"
(set -C && printf '%s\n' '---' 'status: draft' 'x-roof: slate' '---' 'Bats nest here.' 'See [source](../Decision.md).' > "$dest")
(set -C && printf %s 'Bats' | ./.marrow-lab/marrow --profile "$profile" preview-edit 1 "$dest" > "$lab/edit.json") &&
cat "$lab/edit.json"
```

The review contains the account, draft ID and revision, destination,
complete `source`, `before`, `after` and complete `markdown` result. Keep
it private. Approve `retain_previous_in_folder: true` only if the previous
text may stay in this folder. Check the passage, result and every link. After
explicit approval, send the unchanged review.

```sh
./.marrow-lab/marrow --profile "$profile" publish-edit 1 "$dest" < "$lab/edit.json"
```

| Exit | Result | Action |
| --- | --- | --- |
| 0 | `updated` | Exact bytes were synced and read back. Keep the returned `previous` path private. |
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
5. Read back both files and sync the folder. Leave the displaced file
   under the hidden sibling name so late writes remain reachable.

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

The [exchange model](../marrow/exchange_protocol_tests.blood) starts
with one staged edit. It checks the real replacement code against 20
states and 45 transitions on an in-memory filesystem, including a stop
after rollback. It compares the destination, all retained file contents
and the result of retrying the same review.

Open gaps:

* Close other editors first. An open handle can still write to the retained
  file after success. The CLI test recovers one such append. Marrow never
  merges it. Each successful exchange costs another copy. Inspect these
  files before cleanup, sharing or sync. Hidden names provide no privacy.
* A reader can briefly see Marrow's text before a late outside edit is
  restored. A sync service could copy that moment.
* Permission bits are retained. Owner, ACLs, extended attributes and
  creation time are not checked. The inode and modification time change.
* A stopped process can leave hidden staging siblings holding complete or
  partial text. Marrow does not clean them up. Review them before sharing.
* No power-loss, macOS, network filesystem, Obsidian or Fibril check
  ran for edits. The model does not cover file identity or durability.
* Reviews are limited to 1 MiB of JSON, which includes both full texts.
