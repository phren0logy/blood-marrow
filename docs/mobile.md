# Mobile capture trial

This page is for developers testing Marrow, a local scratchpad, in an
isolated iPhone simulator or a dedicated development app container.
**There is no public app to install.** To try Marrow itself, use the
[command line program](../README.md#try-a-disposable-profile).

## Writing and finding notes

The iPhone trial opens in **Capture**. With at least 340 points of available
height, the editor shows three tabs. Finish composing before switching.
Relay, Sonar and Press change the appearance while keeping your place.

* **Capture** holds one quick thought. **Keep for later** leaves it here.
  **Add to Inbox** creates a note and clears Capture.
* **Scratchpad** holds a separate work in progress. **Move to Inbox** moves
  that same note out of the pad. Its history stays with it.
* **Notes** opens the Inbox. If Capture has unfinished text, its tab reads
  **Resume**. A nonblank Scratchpad appears above the first
  page so you can resume it. Tap a title or excerpt to edit an Inbox note.
  Edits save in place. **Done** returns to its page. Use **Previous** and
  **Next** for lists longer than 12 notes. **Archive** and **Trash** show
  read-only previews. Tap a folder again to refresh it.

After adding or moving a note, **Open note** goes directly to that note
even if a newer one arrives. If the note leaves the Inbox, the completed
text stays on screen. An unresolved save offers **Retry save** and blocks
navigation. These flows have [headless touch tests](../mobile/navigation_tests.blood).
Device layout and keyboard behavior need separate verification.

### Exchange text with another app

In the development container, place a nonblank UTF-8 file named
`Marrow-in.txt` in Documents. In **Notes → More**, choose **Bring in
Marrow-in.txt…**. Review the text and confirm **Add one Inbox note**.
The file stays in place. Confirming a second import creates another note.

If Marrow asks for a shorter passage, keep the original and put only
the selected passage in `Marrow-in.txt`. Choose **Bring in** again.
Marrow reads up to 1 MiB and checks the size of the saved note before
showing the preview. The encoded note must fit in 1,048,320 bytes,
including its fields and escapes for characters such as quotes and
line breaks. A smaller file can therefore still exceed the note limit.

For the other direction, open a saved Inbox note and use **More** to
choose plain text, quote, checklist, clean transcript or coding brief.
Review and confirm **Write Marrow-out.txt**. Move the file out of
Documents before exporting again. Marrow refuses to overwrite it.
Tags and history stay in Marrow. [Headless checks](../mobile/review_tests.blood)
cover file handling. Access through Files and the system share sheet
has not been verified on a device.

### Search, tags and links

In **Notes → Inbox**, combine **Search** (literal, case-sensitive body
text), **Tag filter** (one exact local tag) and **Flagged**. Tap **Apply filter**
or press Return. A blank field clears that filter. **Back** cancels.
**Done** keeps the filters when you return from a note. Tap **Inbox** to
reset them and show the Scratchpad again.

* Open an Inbox note and tap **Tags**. **Add tag**, **Remove** and
  **Flag** or **Unflag** save in place. These labels belong to the note,
  appear in history and travel with an exported snapshot.
* Tap **Links** to see **Links to** and **Backlinks**. Tap a result to
  open that note. The lists respect the active Inbox filters. If an edit
  removes the current note from those results, reset filters and reopen it.
* **Add link** searches titles without regard to case. Check the number
  beside a repeated title. Tapping a result appends its `[[draft:ID]]`
  reference to the end of the current line and saves the same note.
  Marrow skips duplicate links. A changed or filed target requires reopening
  Links. A link grants no access and sends nothing.

The [touch tests](../mobile/tools_tests.blood) use an in-memory profile.
Target validation happens before saving the source. A later change can
leave an unresolved reference. The two notes are never locked together.

### Hound on this phone

**Tags → Hound · On this phone** opens a separate catalogue in this app
container. Marrow calls [Hound’s typed editor](https://github.com/phren0logy/blood-hound/blob/053a662680eb18139202b9357408e07ba563bf33/tags/docs/editor-api.md)
directly, without a command or JSON exchange. Opening the picker
registers the saved note using the app name (`marrow`), profile token and
note number. The request contains no note text, title, file path or local
labels. Another profile's note with the same number has its own reference.

Hound uses the same `PhoneTags/catalogue.fibril` file as the earlier
Fibril build. Leave the file in place. If the picker reports **Tags
unavailable**, preserve the catalogue for inspection. The note and its
local labels remain in Marrow.

Choose an available tag, check the displayed note number and name, then
tap **Attach**. For a new name, type a tag such as `sky/air`, tap **Review
new tag**, then **Create and attach**. **Back** leaves the selection
unattached. Reopen the picker to check membership after an uncertain
outcome. If the note or catalogue changed, reopen and choose again.
Never resubmit the note to retry tagging.

These assignments stay on this phone. They do not change Marrow's local
tag filter, travel in snapshots or connect to a computer's catalogue.
The [phone tests](../mobile/phone_tests.blood) exercise the pinned
[Hound tags package](../mobile/package.blood) in memory and reopen a
disposable catalogue on disk.

### Daily notes and history

In **Notes** or an open Inbox note, tap **More**.

* **Open Today** opens the same daily note for the local calendar day,
  creating it once if needed. **Earlier day** looks back from the open
  daily note or from today, skipping missing and filed days. Opening a
  day clears the Inbox filters. A filed daily note needs restoring first.
* **Append Capture to Today** requires an existing daily note and a
  nonblank Capture. Review the date, target and exact insertion before
  confirming. The original stays in Capture. Confirming another append
  later will add that text again.
* In an open note, **First line** and **Last line** jump across multiline
  text. **Version history** compares earlier text, local tags and flag
  with the current version. Use **Older** or **Newer**, then **Restore**
  and **Confirm**. Restoring saves a new version under the same note
  number and keeps the displaced version.

### Review a local transfer

This trial uses one fixed file, `Documents/Marrow.json`, inside each
isolated app container. There is no device transfer service or Files
picker. Use a disposable development container and invented notes only.

1. On the receiving side, **Notes → More** shows the recipient profile
   token. Verify the recipient independently.
2. In one saved source note choose **More → Export this note** and enter
   the other profile's 32 lowercase hexadecimal digits. Review the
   snapshot and choose **Write local export → Confirm**. A different
   existing file is never overwritten. Move it aside before a new export.
3. Deliver those bytes separately to the recipient's container at the
   same relative path. **Notes → More → Review Documents/Marrow.json**
   shows the proposed Inbox copies, existing receipts and conflicts.
   Check the sender independently. **Import reviewed notes → Confirm**
   rechecks the file and local decisions. A conflict blocks the batch.

Review pages escape control characters and non-ASCII text. Scroll each
page and use **Next** to reach the final action. **Cancel** exits before
writing. If the result is uncertain, inspect the Inbox and file before
retrying. The [headless review tests](../mobile/review_tests.blood) cover
these flows with invented dates, profiles and files. They do not establish
physical-device keyboard, clock, file delivery or layout behavior.

## Host interface

The [Blood surface](../mobile/lib.blood) retains one session at a time.
The [host interface](../mobile/host.blood)
exports a library. The [simulator entry](../platform/iosapp/app.blood)
creates one window and loads the controller supplied by Blood. A separate
[workspace](../platform/workspace.blood) keeps UIKit out of desktop builds.

Build in a disposable checkout with the Blood release pinned in both
workspace manifests. On Linux use a shared
library because the UI package supplies desktop linker flags.

```sh
blood build mobile --dev --emit cdylib --emit-header /tmp/Marrow.h -o /tmp/libMarrow.so
```

On a Mac with the simulator SDK selected for the build, the archive
command is

```sh
blood build mobile --target ios-sim-arm64 --emit staticlib --emit-header ../BloodApp.h -o ../libMarrow.a
```

Use private output paths. The host must keep calls on one thread and
check Blood's trap indicator after each call.

* Pass an absolute disposable directory to `marrow_open`. Set create
  only for a new profile. Zero indicates failure. The host supplies the
  remembered layout, 0 Relay, 1 Sonar or 2 Press.
* Send resize, touch and frame events through `marrow_event` with the
  Blood UI host's event fields. Bind the renderer to the same handle.
* Read `marrow_read` for the current revision, selection, layout and
  required byte count. A short buffer receives no text. States are 0
  invalid handle, 1 current, 2 kept, 3 submitted, 4 unresolved, 5 too
  large and 6 blank refusal. Persist the selected layout in host settings.
* Pass marked input to `marrow_input` with marked set. Finish composition
  with the complete committed UTF-8 text, its original revision and
  selection in UTF-8 byte offsets. On cancellation send the unchanged
  snapshot. An accepted input still requires checking the save state.
  Preserve local text on refusal and never turn a failed save into a
  second submission.
* Close with `marrow_close` only after resolving any unsaved text.
  Do not reuse the handle.

## Physical iPhone development build

On a Mac with Xcode, set `out` to a private absolute output parent and run

```sh
PATH="$HOME/.blood/toolchains/v0.0.30:$PATH" blood run workflow.main -- device "$out"
```

This builds for iPhoneOS arm64,
minimum 17.4, and leaves the app unsigned. Provision and sign the fresh
`io.github.phren0logy.MarrowLab.isolated` bundle with an authorized
development identity before installing it. Preserve existing containers.
The device entry checks the app container path before enabling the
adapter for an icon launch. The simulator entry still requires the
launcher flag. Use invented text only.

## Stock UIKit controller

The [Blood controller adapter](../mobile/ios.blood) exports the four
`blood_ios_*` functions used by Blood's BloodViewController.
Generate its header as `BloodApp.h`. The dependency-locked controller provides
`blood_ui_measure_text`, `blood_ui_font_metrics`, `blood_ui_present_frame`
and `blood_ui_a11y_update`. It also requires the package's Metal renderer.
Use a disposable app container with `MARROW_ISOLATED=1`. The adapter
keeps its journal under `Library/Application Support/MarrowLab` and
stores only a layout byte in the controller snapshot.

After **Keep for later**, resume the original Capture or Scratchpad.
After submitting, **New capture** or **New Scratchpad** reopens that
workspace from the same account, including any intervening edits.
If the original profile is unavailable or another
profile has replaced it, the completed text stays visible. Restore access
to the original profile and tap again. This check applies within a running
session. A new launch opens the profile in the app container.

UIKit mirrors a single-line field. Blood shows the document above it,
replaces only the current line on commit and inserts a line after it on
Return. With at least 270 points of height, use Previous line or Next line
to revise completed rows. Finish composing first. The stock controller rejects
multiline paste. A host with a multiline editor can use the full
`marrow_input` interface above. The [touch and host tests](../mobile/surface_tests.blood)
run headlessly. Below 270 points of available height the header collapses.
At least 480 points wide, **Prev** and **Next** replace the layout switch
beside the writing actions when there are adjacent lines. Below 170
points the earlier lines are hidden until more room becomes available.

## Simulator app

Use an Apple Silicon Mac with Xcode and an existing private output directory.
Fetch the locked dependencies first. From the workspace root run

```sh
PATH="$HOME/.blood/toolchains/v0.0.30:$PATH" blood run workflow.main -- simulator "$out"
```

The [Blood workflow](../workflow/simulator.blood) stages two Blood archives
and the [scene manifest](../platform/iosapp/Info.plist) in a fresh directory.
It uses Xcode's Clang for the pinned UI package's UIKit and Metal host files
and for linking. It prints the bundle path after ad hoc signature verification.
The [Mac trial](../CLAIMS.md#private-iphone-simulator--observed) exercised
packaging on Apple Silicon. The nested platform workspace uses its own
default store even if you set `BLOOD_DB` for the root workspace.

Use a fresh private simulator set and an explicit disposable device ID.
After installation in that simulator, launch with
`SIMCTL_CHILD_MARROW_ISOLATED=1 xcrun simctl --set "$set" launch "$id" lab.marrow.capture`.
Opening the simulator icon without the flag exits before UIKit starts.
Keep all profiles disposable. The [physical iPhone trial](../CLAIMS.md#test-installations--observed)
verified signing and background launch only. Touch and keyboard input
remain untested on the device.
To see the refusal directly, run the installed executable with
`xcrun simctl --set "$set" spawn "$id" "$installed/marrow"` without
the isolation flag. Check for exit 78. The launch command alone may report
success before the app exits.
