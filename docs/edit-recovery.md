# Review a conflicting local edit

When an edit loses a revision race, the desktop keeps the editor open.
A **Conflict copy** message shows the start of a recovery key. Keep the
window open if the save remains unresolved. Copy the text somewhere
private before closing an unverified window.

Use the same private profile after restarting. List candidate keys, match
the prefix, then review one full key. If several match, inspect each
candidate separately.

```sh
marrow --profile "$profile" review-edit
marrow --profile "$profile" review-edit "$key"
```

The first command lists matching filenames as keys without opening the
copies. The second verifies the selected file and profile and prints JSON
with the local account, original editor version and local note. Treat
the text as private data. Compare it with the current Capture or Scratchpad
in `status`, or the selected Inbox note in `draft ID`. Copy chosen text
into a fresh draft or reconcile it manually after checking the latest
version. Review never applies, submits, publishes or deletes anything.

## Storage and limits

Each copy is a separate `edit-KEY.json` beside the journal. The key is
the lowercase BLAKE3 digest of the exact JSON bytes. It detects accidental
changes. Anyone with write access could create a new key and file. Use a
trusted private directory with stable parents. Marrow refuses symlinked
parents, group or world writable profile directories, and recovery files
with group or world access on POSIX. New copies use mode 0600. A matching
retry reuses identical bytes. Other files stay untouched.

Keep these files private and retain them until review is complete. They
are outside journal backup, restore and fork. A new account cannot review
the old account's copies through this command.

Recovery requires a pending failed edit, a readable matching profile and
a changed base version. A matching immediate successor can be resolved by
retry. A failed submission alone, an oversized note, an unavailable disk
or an interruption before the copy is written can leave no recovery file.
The editor's save remains unresolved even when a copy succeeds.

See the [recovery tests](../marrow/recover_edit_tests.blood) for the
simulated interruption and refusal cases. These checks do not establish
power-loss safety or real compositor behavior.

## Observed bounds

On Blood 0.0.26 against dcdbfc1 with the recovery changes, four focused
tests passed. One SimFs crash at seed 19 followed publication and a
matching retry. The other cases covered a replaced account, damaged bytes,
Linux file mode and symlink refusal, plus the headless desktop status and
protocol streams. The isolated Wayland conflict trial could not open the
window because the build omitted the wgpu-native renderer. No process kill
or power cut was tested for recovery files.
