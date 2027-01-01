# Optional Marrow trials

These trials cover Marrow's desktop window and its connections to other
programs. Marrow is a local scratchpad, and you do not need any of this to use
its command line. Start with the [first example](../README.md#try-a-disposable-profile).

Use only invented data in private disposable directories. Each trial is
independent. Keep command output, profiles and traces private.

The shared tag trials use [Hound's tag tools](https://github.com/phren0logy/blood-hound/tree/226ed5e395ab923883e61e1dc9a5bfdec7d80f70/tags).
The *picker* is the small window for choosing a tag. **Circulation** is a library
for exchanging selected records between devices. See
[how they fit together](blood-ecosystem.md).

## Start a desktop trial

You need a graphical session you can throw away, separate from your everyday
desktop. Marrow does not create one for you. The [Linux tests](#isolated-linux-input-trials)
start their own private session and close it afterwards. If you only want to
see how Marrow keeps notes, stay with the
[command line example](../README.md#try-a-disposable-profile).

To open a window on Linux, install these before building.

- wgpu-native v29 and a Vulkan driver
- the development packages for Wayland, XCB, xkbcommon, FreeType, HarfBuzz
  and Fontconfig

Follow the [README build steps](../README.md#build-marrow). On Linux, run
`ldd .marrow-lab/marrow` from the checkout to check the executable you built.

- If `libwgpu_native.so` is absent from the list, the standard build omitted
  window support. You can still use the command line. To enable the window,
  check the [Blood UI requirements](https://github.com/anomalyco/blood/blob/v0.0.30/pkg/ui/README.md)
  and rebuild with the headers and libraries installed.
- If a library is listed as `not found`, the executable needs that library
  to start. For a private Linux build with a bundled renderer, follow
  [the staging steps](#stage-a-linux-build-with-its-renderer).

In your private session, [create a disposable profile](../README.md#save-a-note).
Use the same shell for the window command so that `$profile` is still set.

```sh
MARROW_ISOLATED=1 ./.marrow-lab/marrow --profile "$profile" capture
```

Choose a view with the buttons or keyboard. Use Command on macOS in
place of Ctrl. Finish text composition, resolve any save failure and
complete or cancel a filing confirmation before switching.

| Starting argument | View | Shortcut |
| --- | --- | --- |
| `capture` or omitted | Quick Capture | Ctrl+1 |
| `pad` | Scratchpad | Ctrl+2 |
| `inbox` | Notes, starting in Inbox | Ctrl+3 |

For the [tray](tray.md) use `badge` to print one JSON line. For a
[proposal](#browse-linked-drafts-and-review-a-proposal) use `review ID DEST`.
For [optional tagging](#confirm-a-shared-tag) use `tag API PICKER STORE`
with absolute trusted paths to Hound's `tags` command, `tags-picker` and
disposable catalogue. Each replaces `capture` in the command above.

## Hound editor recovery

Use a sibling `blood-hound` checkout at `226ed5e395ab923883e61e1dc9a5bfdec7d80f70`.
From Marrow, build the command and run the [recovery trial](../workflow/editor.blood).
It creates its own catalogue and needs no window.

```sh
(cd ../blood-hound/tags && blood build cli.main --opt 1 -o build/tags) &&
PATH="$HOME/.blood/toolchains/v0.0.30:$PATH" blood run workflow.main -- editor "$PWD/.marrow-lab/marrow" "$PWD/../blood-hound/tags/build/tags"
```

The trial discards registration and tag replies, switches drafts and checks
both stores. Each draft is saved once. A fork registers the same local ID
under a new account with no inherited shared tags. An idle catalogue
session stays open during removal, lookup and reassignment of an unused tag.
See the [version 1 editor contract](https://github.com/phren0logy/blood-hound/blob/226ed5e395ab923883e61e1dc9a5bfdec7d80f70/tags/docs/editor-api.md).

## Recover unsaved text

If Marrow shows **Save unresolved**, keep the editor open. Use Ctrl+R
on Linux or Command+R on macOS to retry the local save. To preserve the
visible text separately, select all and copy with Ctrl+A then Ctrl+C
or Command+A then Command+C. Only do this if the clipboard is private.
If the Inbox save succeeded but later text could not be saved, copy
that text before closing. Check the Inbox before submitting anything again.

## Confirm a shared tag

For the [configured picker](../desktop/tagging.blood), use a disposable home.
Put the absolute test profile path in `~/.config/marrow/profile`. In
`~/.config/marrow/hound.json`, supply three trusted absolute paths like these.
Use a fresh private directory initialized with `tags --init DIR` for the store.
Seed it with an invented tag using [Hound's command line](https://github.com/phren0logy/blood-hound/blob/226ed5e395ab923883e61e1dc9a5bfdec7d80f70/tags/docs/cli.md#reopen-a-local-catalogue).

```json
{"api":"/lab/blood-hound/tags/build/tags","binary":"/lab/blood-hound/tags/build/tags-picker","store":"/lab/catalogue"}
```

Only the matching profile uses this file. In Quick Capture, Ctrl+Enter
saves locally. Ctrl+Shift+Enter saves and opens the configured picker.
With the explicit `tag API PICKER STORE` command, Ctrl+Enter does both.
On macOS use Command and Return. After saving, Marrow registers only
the app name, profile token and saved draft number with Hound. The picker
gets the catalogue path and registered ID. The draft body, native tags
and search permissions stay private.

| Hound attachment picker | Linux | macOS |
| --- | --- | --- |
| Start or resume the query | Ctrl+K | Command+K |
| Select a suggestion | Down | Down |
| Attach the selected tag | Ctrl+Enter | Command+Return |

Wait for the search field before typing. Select again after a query edit,
focus change or IME commit or cancellation. Wait for the displayed
canonical name and verify it before confirming. Queued keys can confirm
before repaint. Plain Return never attaches a tag. Escape cancels.
These are [picker bindings](https://github.com/phren0logy/blood-hound/blob/226ed5e395ab923883e61e1dc9a5bfdec7d80f70/tags/docs/picker.md#attach-a-tag-to-a-saved-draft),
separate from submitting a Marrow capture.

The [picker reply](../desktop/tagging.blood) pairs stdout with the process
exit code. Marrow recognizes `ok` with 0, `stale` with 1 and `cancelled`
with 2. Exit 3 with empty stdout means the picker was unavailable.
Other combinations leave the outcome uncertain. The
[Mac trial](../CLAIMS.md#mac-offscreen-capture-and-tagging--observed-once)
used injected events and offscreen test builds. It did not test AppKit focus.

In the Inbox confirmation, **Open note** (Ctrl+O or Command+O) opens the
saved ID even if a newer note arrived. If the note is no longer in Inbox,
Marrow leaves the confirmation open. Escape closes the window.
After cancellation or failure, **Review tags** (R) retries
tagging on the original draft. After a missing reply, Marrow checks
membership first. If the outcome stays unknown, R retries that check.
Review current tags before launching the picker again. A stale choice
needs fresh review. Before launching the picker, Marrow checks the
original submission against the current Inbox revision. If the note
changed or left Inbox, review it in Notes. **Open note** reads the
latest version if it is still in Inbox. Marrow does not lock the note
while the picker is open. Hound attaches to the saved ID and checks its
own catalogue revision. An intervening edit or archive can therefore
leave the shared tag attached without changing any local note bytes.
Marrow checks the submission again on return. If it cannot confirm the
same Inbox revision, it reports the outcome and hides retry and membership
details. Check Notes before acting again. Never resubmit to repair a tag.

The **Saved locally** screen shows the note title first, then any known
shared tags and the Inbox result. Retrying tags keeps the same saved note.

After a confirmed attachment the [optional lookup](../desktop/tagging.blood)
has 500 ms. **Current tags unavailable** leaves the attachment confirmed.
**No shared tags** means the snapshot was empty. Long lists or names with
ambiguous formatting can show only a count. Similar names can still look
alike. See [display limits](../CLAIMS.md#hidden-controls-in-membership-names--observed-desktop-hold).

## Selected-note transfer lab

This [fixed fixture](../marrow/transfer.blood) exports invented Inbox IDs
1 and 3 as one ordered JSON array with no trailing newline. Draft 2, the
active pad and capture stash stay private. The [consumer](../cli/transfer.blood)
takes a payload path only and discards its temporary stores. To check
the fixture locally without sending anything, use a fresh directory.

```sh
umask 077
mkdir -p .marrow-lab
pair=$(mktemp -d "$PWD/.marrow-lab/pair.XXXXXXXX")
blood build cli.transfer.main --opt 1 -o "${pair:?}/marrow-transfer"
"$pair/marrow-transfer" export "$pair/selected.json"
"$pair/marrow-transfer" receive "$pair/selected.json"
```

Stop on failure. Export refuses an existing file. Receive maps the pair
to IDs 1 and 2, edits both copies of draft 1 independently, reopens the
journals and replays the pair. Expect **Draft 1 needs review**. Both edits
survive replay until disposal. Neither later edit travels with the pair.
This local check cannot establish delivery or acceptance.

For an authorized [offline handoff](https://github.com/phren0logy/blood-circulation/blob/444a66e0b72fe9e258153f76b6613b10dd7567e9/docs/paired-link.md#offline-handoff),
Circulation owns release. After interruption, stop writers and
[inspect the private directory](https://github.com/phren0logy/blood-circulation/blob/444a66e0b72fe9e258153f76b6613b10dd7567e9/docs/paired-link.md#inspect-an-interrupted-release).
A temporary name may share the destination's inode. Never edit either
name or import the temporary file. Preserve differences for review.
Even if the bytes match, the receiver must explicitly repeat `accept`
with the original staged envelope and independently approved run, sender,
receiver and digest. Only after exit 0 pass the released output to
`receive`. See [observed recovery and limits](../CLAIMS.md#interrupted-delivery--observed-once).

## Virtual power cuts

On x86-64 Linux with KVM, QEMU, mkfs.ext4 and glibc under `/usr/lib`,
use a trusted kernel with built-in virtio PCI, virtio block, ext4, devtmpfs
and serial console support.

```sh
PATH="$HOME/.blood/toolchains/v0.0.30:$PATH" blood run workflow.main -- power /absolute/path/to/vmlinuz
```

The [drill](../workflow/power.blood) boots eight temporary disk images
twice each without networking. It cuts QEMU around pad and paired import
commits and at four proposal write stages. Each reboot checks recovery
before retry. The [guest results](../CLAIMS.md#paired-import-and-proposal-cut-points--observed)
leave physical power loss untested.

## Choose a desktop layout

In a disposable profile, press **Ctrl+L** to cycle Relay, Sonar and
Press for the current task. Press **Ctrl+Shift+L** to apply the displayed
layout to all five tasks. Use Command in place of Ctrl on macOS.
Leave text composition or a filing confirmation before switching.

| Task | Initial layout |
| --- | --- |
| Quick Capture | Relay |
| Scratchpad | Press |
| Browsing Notes | Relay |
| Editing a saved draft | Press |
| Reviewing a new proposal | Press |

Relay puts first lines and excerpts beside the selected note. Sonar shows
row distances from the selected draft and marks the caret or selection
along a strip using relative UTF-8 byte offsets. Press highlights the
selected headline and compares the opening and current byte counts.
All three use the same save, recovery and filing commands.

Marrow keeps choices in `layouts.json` beside the profile database.
They stay out of draft exports and backups. If you see **Layout not saved**,
the preference write failed. Check the separate draft save status.

On Linux, the open editor and browser check Omarchy’s active
`current/theme/colors.toml` every half second.
Marrow follows the Omarchy shell under `$HOME/.local/state/omarchy`,
including when the first theme appears after the window opens.
The four required keys are `background`, `foreground`, `accent` and
`selection`, each a double-quoted `#RRGGBB` value on its own line.
Missing or incomplete palettes leave the previous colors in place.

## Browse linked drafts and review a proposal

In the isolated session below, open `--profile DIR inbox`. At 800 × 480
or larger, choose **Inbox**, **Archive** or **Trash** in Notes. A nonempty
Scratchpad has a **Resume** shortcut with its title. Click a row in Relay
or move with the arrows. The preview shows up to 420 graphemes.
Enter edits an Inbox note. **Done** returns to that note with the same
filters. If the edit no longer matches, Marrow shows the note in the
full Inbox and explains why.
To edit an archived or trashed note, restore it to Inbox first.

**Search Inbox** (Ctrl+F) matches exact, case-sensitive text. **Tag**
matches one local tag name. Combine either with **Flagged**. Click
**Clear filters** to see the full Inbox. To reorder, clear filters first and use
Shift+Up or Shift+Down. A changed selection requires a refresh with **R**.
Choose **Actions** and search for **Move to Archive** or **Move to Trash**,
then confirm the destination. The top folder buttons only change views.

Relay keeps a snapshot of the six-row index beside the editor.
Use Ctrl+J to hide the index and focus on writing.

Type `[[` and part of a title. Use ↑ or ↓ to pick a match and Tab to
insert a local reference such as `[[draft:42]]`. Escape keeps the literal
text. Two identical titles can point to different IDs. A saved note uses
the Inbox filters you opened it with. Reopen the editor for a fresh list
if the destination changes.

Open **Links** (L) in any full layout. **Links to** shows distinct
destinations in order of appearance. Sonar draws them on its map.
Use **[** and **]** to page through six connections at a time.

In the full Inbox, choose **Actions** (Ctrl+K, Cmd+K on Mac, or K).
Type an action, layout, note ID such as `#7`, or words from a note.
Matching ignores case and includes only notes in the current view.
Use ↑ and ↓ to select a result, Enter to run it or Esc to go back.
**Open** rows edit the indicated note, even if the title names an action.
Layout choices affect Notes alone. Use the shortcuts below directly
from the list, outside the search field.

* **Q** opens **Related**. Results prioritize backlinks, outgoing links,
  shared Hound tag IDs and local words, with Inbox order breaking ties.
  Word matching ignores case, including Greek final sigma in `ΟΔΟΣ` and
  `οδος`. It counts each shared word once, skips common words such as
  `the`, and ignores digits and words shorter than three UTF-8 bytes.
  Type to filter the results by note text. Enter selects the result and Left returns.
  If Hound is unavailable, links and words still work locally.
* **N** opens the interactive Sonar map. Click a neighbor or its next
  connection to recenter. Drag to pan, scroll to zoom, press 0 to reset
  or Backspace to retrace a hop. B switches direction. Use [ and ] for
  more branches. L lets you choose a target in this view. Review the
  link before pressing Y to append it to the source. Esc backs out.

* **T** selects today's note by local date, creating it once. Restore
  a filed day from Archive or Trash to use it again. **J** selects the
  previous available day. **G** previews appending Capture to an existing
  daily note. Y confirms and keeps Capture. These actions clear filters
  when they find the day.
* **H** compares the selected note with an earlier version. Use ← and →
  to choose a version, Tab to inspect escaped text and Enter then Y to
  restore the earlier text, local tags and flag. This adds a revision
  to the same note. Escape cancels confirmation.
* **S** searches shared Hound tags and titles in the filtered Inbox.
  Select a row and press Tab to see notes with that exact tag. Enter
  selects the note in Notes. Browsing sends profile and note IDs to
  the configured local Hound command, without note text or new registrations.
  The CLI must advertise `lookup`. If a tag changes while **Same tag**
  is open, Enter closes the stale results and leaves your selection in
  place. Press **R** to refresh, then **S** to browse the current tags.
  Select the new name and press **Tab** to narrow the list again.
* **X** opens [reviewed export and import](transfer.md). Export creates a
  local file. Import can create independent notes.

Choose **Linked from** or press B to find the notes in Inbox
order that mention this note. Press B again to switch direction. For
example, if Route mentions Pier twice, Pier lists Route once. Both
directions respect your current filters. Clear them to search the whole
Inbox. Neither view includes the note itself. Numbers 1–6
follow displayed connections. Left returns by stable ID, even after
reordering. Switching folders clears the route. The scanner treats
examples and code as plain text too. References are profile-local and
can point to different notes when text is copied between profiles.
No link opens an external document or grants access.

In any wide layout, select an Inbox note and choose **Actions → Append Capture**
(P). Read the proposed text and two leading line breaks in the right
column. **Esc** keeps the
original. **Y** appends to the selected draft and leaves Quick Capture
intact. Review again if either has changed. If the result is uncertain,
refresh with **R** and check the draft before proposing another append.

To keep a checklist in Obsidian, select it in the desktop Inbox and choose
**Actions → Review proposal…** (M). For this trial use a disposable vault
with an existing `Proposals/` directory. Enter an absolute path to a new
file such as `/mnt/Vault/Proposals/Antenna.md` and choose **Preview**.
Opening the preview writes nothing. You can also start Marrow with
`--profile DIR review 42 /absolute/disposable/Proposals/Pond.md`.
Inspect the destination, draft ID, revision and Markdown. Tab toggles
escaped text so trailing whitespace and line endings can be checked.
Ctrl+Enter (Cmd+Enter on Mac) asks for confirmation. Press Y to write the
draft or Escape to close. Look for **Draft bytes verified at destination**.
Reopen the checklist in Notes. The original stays there, and changes to
the vault file do not sync back.
If another program creates a different file there after Preview, Marrow
keeps that file and your Inbox note. Press Escape, open **Review proposal…**
again and enter a fresh filename. Check the new preview before confirming.
An uncertain result requires checking the destination before retry.
The new file has `status: draft`. Only the user promotes it in the source
editor. This view cannot replace an existing passage.

## Stage a Linux build with its renderer

Use a private output parent and a trusted, unpacked Linux SDK. This option
needs `/usr/bin/clang`, procfs and the usual desktop development libraries.
The SDK must contain these regular files.

- `include/webgpu/webgpu.h` and `include/webgpu/wgpu.h` from wgpu-native v29
- `lib/libwgpu_native.so` for the host architecture
- `include/third_party/text-input-unstable-v3-client-protocol.h` and
  `include/third_party/text-input-unstable-v3-protocol.c` for Wayland text input

From the workspace root, substitute absolute paths for both directories.

```sh
PATH="$HOME/.blood/toolchains/v0.0.30:$PATH" blood run workflow.main -- desktop /private/output /private/sdk
```

The last line names a new directory. Keep `marrow` and its sibling
`lib/` together in a trusted private location. The [build driver](../workflow/wgpu.blood)
sets the executable's search path to look in `$ORIGIN/lib` first.
The [workflow](../workflow/linux.blood) removes its temporary compiler driver
and headers and checks `--help` with an empty environment before returning
the directory. No installation or loader configuration change is required.

After moving the directory, check `ldd /absolute/path/marrow` for the
bundled library and run `/absolute/path/marrow guide list`. A symlink to
the executable also works. Opening a window still requires a suitable
graphics driver and an isolated display.

## Isolated Linux input trials

General rollout remains on hold. [Blood #11641](https://github.com/anomalyco/blood/issues/11641)
describes a Wayland keyboard removal without leave that suppresses blur
and subsequent focus. A shortened query can select another valid tag.
The [private Sway observation](../CLAIMS.md#active-query-during-last-keyboard-removal--observed-once)
received leave. Isolated installs and headless checks cannot settle this case.
After a keyboard disconnect, cancel and check the saved note and its
shared tags in Notes. If R does not reopen the picker, keep the original
draft and review it before trying **Add Hound tag…**. Never repeat the save.

The [fixture](../desktop/seat_tests.blood) sets `MARROW_ISOLATED=1`, starts
a private compositor and creates fresh profiles. The flag alone provides
no isolation. Use Sway, swaymsg, Foot, wtype, Blood UI development
libraries, wgpu-native v29 and a Vulkan driver for headless Wayland.

```sh
PATH="$HOME/.blood/toolchains/v0.0.30:$PATH" BLOOD_NO_VERDICT_CACHE=1 blood test --tag desktop -k "100 private" --show-output
PATH="$HOME/.blood/toolchains/v0.0.30:$PATH" BLOOD_NO_VERDICT_CACHE=1 blood test --tag desktop -k "keyboard attached" --show-output
PATH="$HOME/.blood/toolchains/v0.0.30:$PATH" BLOOD_NO_VERDICT_CACHE=1 blood test --tag desktop -k "private Inbox" --show-output
```

In the isolated session `--profile /absolute/disposable/profile inbox`
shows six rows per page. New submissions appear at the top. Use Up and
Down to select, Page Up and Page Down to skip six rows, and Home and End
to jump to either end. Tab cycles through Inbox, Archive and Trash, even
when a folder is empty. In Relay the highlight marks the selected note.
Use the footer arrows to move between notes in any full layout.

In Inbox, Enter opens the draft and Shift+Up or Shift+Down moves it.
A proposes Archive and D proposes Trash. In Archive or Trash, U proposes
returning the draft to the top of Inbox. Check the title and destination,
then press Y. Escape cancels a pending move. A focus loss reported to
Marrow also cancels it. If the list changes unexpectedly, press R to
refresh and check the selected note before continuing.

Edits autosave. Ctrl+J toggles writing focus. The larger text area keeps
the draft identity and save status visible. Recovery prompts and tagging
automatically restore the full controls. On macOS use Cmd in place of Ctrl.
Escape or Ctrl+Enter closes a saved editor after a
successful save. Shorten an oversized note before leaving. If saving
fails, keep the window open. Ctrl+R retries. Ctrl+A then Ctrl+C copies
the text. For a conflicting Inbox edit, Ctrl+Shift+S can save the visible
version to an empty Scratchpad. Check both versions before proceeding.

For the full suite, [build Hound's command](#hound-editor-recovery).
Use the [input method SDK](#optional-input-method-sdk) for both desktop builds.
In `../blood-hound/tags` run `blood build desktop.main --opt 1 -o build/tags-picker`.
The private compositor looks for `tagspicker`. Hound keeps the catalogue
name `catalogue.fibril` and writes `fibril-tags-<12 hex digits>.txt` for
[tag-only handoffs](https://github.com/phren0logy/blood-hound/blob/226ed5e395ab923883e61e1dc9a5bfdec7d80f70/tags/docs/picker.md#from-another-program).

In `../blood-circulation` run `blood build link_lab.main --opt 1 -o build/circulation-link`.
Record the revisions and hashes of all four programs. Back in Marrow, replace
`/private/marrow-lab` with the absolute directory printed by the
[desktop build](tray.md). The Waybar trial uses `MARROW_BUNDLE`. The other
window trials build a disposable executable if you omit `MARROW_RELEASE_DIR`.

```sh
PATH="$HOME/.blood/toolchains/v0.0.30:$PATH" \
MARROW_BUNDLE=/private/marrow-lab MARROW_RELEASE_DIR=/private/marrow-lab \
MARROW_LINK="$PWD/../blood-circulation/build/circulation-link" \
MARROW_HOUND="$PWD/../blood-hound/tags/build/tags" \
MARROW_PICKER="$PWD/../blood-hound/tags/build/tags-picker" \
BLOOD_NO_VERDICT_CACHE=1 blood test --tag desktop --show-output
```

Use `-k "Bring in and Send out"` to run only the
[offline handoff](../desktop/flow_tests.blood).
The wrong recipient should print `offline handoff refused`.
The private Inbox test also exercises clipboard copy and paste under Sway.

Append a filter to isolate a [picker trial](../desktop/tagging_tests.blood).

| Filter | What to check |
| --- | --- |
| `-k "private editor launches"` | Cancel, reject a stale choice and retry tagging alone. After a newer arrival, open and edit only the tagged note. Separately edit or archive during selection and compare full backups across confirmation. |
| `-k "private Notes carries"` | Carry a single tag, cancel import and refuse a swapped file before accepting the original. |
| `-k "resuming a picker"` | Confirm the exact cafe ID after navigating to cafeteria. |
| `-k "delayed membership readback"` | Stall the optional lookup and verify the attachment through Hound. |
| `-k "active picker keyboard removal"` | Remove the keyboard during an active query without switching windows. |
| `-k "private replacement loss"` | One idle recovery and eight focused cases wait for keyboard enter with no held keys. |
| `-k "private editor checks"` | Send 100 unpaced replacement sequences within the 420-second limit. |

Set `MARROW_REQUIRE_TRACE=1` with the [diagnostic picker](https://github.com/phren0logy/blood-hound/blob/226ed5e395ab923883e61e1dc9a5bfdec7d80f70/tags/lab/README.md#picker-confirmation-probe)
to require matching confirmation traces. Keep traces private. On timeout
inspect the printed path. Use `BLOOD_JOBS=1` on a busy host.

Intact focused input must attach immediately. Negative focused cases
require forwarding through Escape. Count pre-focus cancellation and
successful retry separately from focused delivery. Only if **every**
edge including Escape preceded focus and Sway forwarded none may the
test send a fresh Escape after checking the original draft and empty
membership. Partial delivery never authorizes an extra Escape.

### Optional input method SDK

The pinned UI backend detects the system protocol files at compile time.
The [composition test](../desktop/ime_tests.blood) needs the standard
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
