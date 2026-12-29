# Mobile capture trial

This page is for developers building a phone app around Marrow, a local
scratchpad. **There is no app to install.** To try Marrow itself, use the
[command line program](../README.md#try-a-disposable-profile).

The [Blood surface](../mobile/lib.blood) implements Quick Capture with
Relay, Sonar and Press, 48-point layout controls, Keep for later, Send
to Inbox and a separate retry after an unresolved save. A presentation
retains one Marrow session. The [host interface](../mobile/host.blood)
exports a library. There is no installable phone app in this checkpoint.

Build in a disposable checkout with Blood 0.0.26. On Linux use a shared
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

## Stock UIKit controller

The [Blood controller adapter](../mobile/ios.blood) exports the four
`blood_ios_*` functions used by Blood 0.0.26's BloodViewController.
Generate its header as `BloodApp.h`. The pinned controller provides
`blood_ui_measure_text`, `blood_ui_font_metrics`, `blood_ui_present_frame`
and `blood_ui_a11y_update`. It also requires the package's Metal renderer.
Use a disposable app container with `MARROW_ISOLATED=1`. The adapter
keeps its journal under `Library/Application Support/MarrowLab` and
stores only a layout byte in the controller snapshot.

UIKit mirrors a single-line field. Blood keeps previous lines above it,
replaces only the current line on commit and appends a newline on Return.
Completed lines are read-only in this view. The stock controller rejects
multiline paste. A host with a multiline editor can use the full
`marrow_input` interface above. The [touch and host tests](../mobile/surface_tests.blood)
run headlessly. App startup, signing, device input and filesystem
behavior still need platform verification.
