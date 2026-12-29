# Mobile capture trial

This page is for developers testing Marrow, a local scratchpad, in an
isolated iPhone simulator or a dedicated development app container.
**There is no public app to install.** To try Marrow itself, use the
[command line program](../README.md#try-a-disposable-profile).

The [Blood surface](../mobile/lib.blood) implements Quick Capture with
Relay, Sonar and Press, 48-point layout controls, Keep for later, Send
to Inbox and a separate retry after an unresolved save. A presentation
retains one Marrow session. In the iPhone line editor with at least 340
points of height, tabs switch between Capture, Scratchpad and Inbox.
Capture and Scratchpad keep separate text. Open a saved Inbox item to
edit it under its original ID. Finish composing text before switching.
See the [navigation test](../mobile/navigation_tests.blood).
The [host interface](../mobile/host.blood)
exports a library. The [simulator entry](../platform/iosapp/app.blood)
creates one window and loads the controller supplied by Blood. A separate
[workspace](../platform/workspace.blood) keeps UIKit out of desktop builds.

Build in a disposable checkout with the newest official Blood release,
including prereleases, as the installed default. On Linux use a shared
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

On a Mac with Xcode, run `blood run workflow.main -- device "$out"`
with a private absolute output parent. It builds for iPhoneOS arm64,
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

After Keep or Send, **Open Quick Capture** reloads the current stash
from the same account. If the original profile is unavailable or another
profile has replaced it, the completed text stays visible. Restore access
to the original profile and tap again. This check applies within a running
session. A new launch opens the profile in the app container.

UIKit mirrors a single-line field. Blood shows the document above it,
replaces only the current line on commit and inserts a line after it on
Return. With at least 340 points of height, use Previous line or Next line
to revise completed rows. Finish composing first. The stock controller rejects
multiline paste. A host with a multiline editor can use the full
`marrow_input` interface above. The [touch and host tests](../mobile/surface_tests.blood)
run headlessly. Below 270 points of available height the header collapses.
On wide screens the layout switch moves beside Keep and Send. Below 170
points the earlier lines are hidden until more room becomes available.

## Simulator app

Use an Apple Silicon Mac with Xcode and an existing private output directory.
Fetch the locked dependencies first. From the workspace root run

```sh
blood run workflow.main -- simulator "$out"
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
