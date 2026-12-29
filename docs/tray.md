# Marrow tray in an isolated session

Marrow is a local scratchpad. This trial shows its draft count in the tray of
Omarchy, a Linux desktop. It never shows note text. Use it only in a throwaway
session with invented notes.

The [Blood tray command](../desktop/tray.blood) emits one line of JSON
per invocation. Omarchy's built-in command widget can put it in the tray
drawer. The bar supplies its own font, colors and refresh timer. Left click
reveals Quick Capture through the [resident launcher](../desktop/launcher.blood).
Right click opens the Inbox.

`M 3 ▪` means three Inbox drafts and unfinished Quick Capture text. The
square disappears after submission. The count excludes the Scratchpad,
Archive and Trash. `M ?` means the profile could not be read. The
[profile query](../marrow/tray.blood) obtains both indicators in one replay.
The [privacy test](../desktop/tray_tests.blood) compares the entire output
before and after editing, submitting and archiving an invented note.

## Private fixture

Use a disposable Linux compositor, separate session bus, private home
and private runtime directory as in the [Linux trials](trials.md#isolated-linux-input-trials).
Keep the installed bar and live profiles untouched. The fixture assumes
the parent directory `/private/marrow-lab` exists only in that session,
is owned by the test user and has mode 0700. Use the same absolute
directory throughout. The isolation flag alone cannot isolate a desktop.

From the workspace root, build with the renderer available for the editor.

```sh
blood build desktop.tray.main -o /private/marrow-lab/badge
blood build desktop.launcher.main -o /private/marrow-lab/launch
blood build desktop.main -o /private/marrow-lab/editor
blood run cli.main -- --profile /private/marrow-lab/profile init
MARROW_ISOLATED=1 /private/marrow-lab/badge --profile /private/marrow-lab/profile
```

In the disposable Omarchy shell's `shell.json`, include `omarchy.tray`
on the bar and append this object to `bar.layout.tray`. Use only trusted,
literal paths in command entries. The bar executes them through a shell.

```json
{
  "id": "marrow-lab",
  "type": "command",
  "interval": 5,
  "exec": "MARROW_ISOLATED=1 /private/marrow-lab/badge --profile /private/marrow-lab/profile",
  "onClick": "MARROW_ISOLATED=1 /private/marrow-lab/launch --profile /private/marrow-lab/profile --editor /private/marrow-lab/editor",
  "onRightClick": "MARROW_ISOLATED=1 /private/marrow-lab/editor --profile /private/marrow-lab/profile --inbox"
}
```

For a disposable Waybar session, use the same command strings under
`custom/marrow-lab`, set `return-type` to `json`, keep `interval` and
`exec`, and name the two click fields `on-click` and `on-click-right`.
Place `custom/marrow-lab` in `modules-right`. The command provides a bar
widget. It does not register a D-Bus StatusNotifierItem.

Each refresh reads the local journal. The five-second interval is an
example. No live bar, visual refresh latency or large-profile cost has
been verified.
