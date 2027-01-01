# Local backup and restore

A backup copies one whole Marrow profile, the folder that holds your drafts,
into a single file. Use it to recover on the same or another computer. **To
share a few notes, use a [reviewed transfer](transfer.md) instead.**

Use only a disposable profile you have permission to copy in full. The file is
not encrypted. It includes the account token, every saved command, old text,
removed drafts, Marrow's own tags, flags, unfinished text, the active Scratchpad
and submission records. Keep it private. It leaves out external files, tags kept
in Fibril (a separate tag catalogue) and edits not yet saved from an open window.

Run `marrow guide backup` for the [offline steps](../marrow/guide.blood).
Continue with the [disposable lab](../README.md#try-a-disposable-profile).
Finish saving and stop writers. Choose a trusted private folder with a
stable absolute path, no symlinks and hard link support. Allow Marrow to
list the folder to check for conflicting names. Choose a new visible
`.json` filename and an unused restore directory under an existing parent.

```sh
./.marrow-lab/marrow --profile "$profile" backup "$lab/local.json"
./.marrow-lab/marrow check-backup "$lab/local.json"
./.marrow-lab/marrow --profile "$lab/recovered" restore "$lab/local.json"
./.marrow-lab/marrow --profile "$lab/recovered" status
./.marrow-lab/marrow --profile "$lab/recovered" draft 1
```

Check each exit code before proceeding. Inspect a known Inbox ID and
its history privately. The backup replays the ordered journal and uses
the same exclusive file creation and readback as publication. A result
of `created` confirms the new bytes. A retry returning `matching_bytes`
only confirms the bytes currently present. A different file stays intact.

**Check before restoring.** `check-backup` needs only the selected file.
It checks the encoding and checksum, then replays the journal in memory.
Exit 0 prints `{"result":"replayed"}` without creating a profile.
Exit 2 leaves stdout empty. Check the path, size and diagnostic on stderr.
Keep the original file if validation fails. A successful check only covers
the bytes just read. Restore reads and checks the file again.

Both commands accept at most 64 MiB of canonical JSON from the same journal
format. Its BLAKE3 checksum detects accidental changes. Anyone able to
edit the file can recompute it, so use only trusted local backups.
Restore replays every command before creating a private directory, writes
the rows under a fresh random account and compares the reopened state
against the replay. Success returns that account. Never copy a database
back over a working profile or reuse the old account for new references.

Exit 2 indicates invalid input. Exit 3 indicates a refusal such as an
occupied directory. On exit 4 or interruption, preserve the backup, any
staging file and the new directory. Check the destination before retrying.
An interrupted restore may leave a partial directory. Use another fresh
directory for a new attempt. The [tests](../marrow/backup_tests.blood)
exercise real local files and simulated refusals. A [full disk test](../marrow/backup_fault_tests.blood)
leaves a zero-byte database and checks recovery into another directory.
Power loss, concurrent directory replacement and restoration across
releases remain untested.
