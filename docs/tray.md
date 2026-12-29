# Marrow tray in an isolated session

Marrow is a local scratchpad. This trial shows its draft count in the tray of
Omarchy, a Linux desktop. It never shows note text. Use it only in a throwaway
session with invented notes.

The [Blood tray command](../desktop/tray.blood) emits one line of JSON
per invocation. Omarchy's built-in command widget can put it in the tray
drawer. The bar supplies its own font, colors and refresh timer. Left click
reveals Quick Capture through the [resident launcher](../desktop/launcher.blood).
Right click opens the Inbox.

The text widget uses three slashes so it follows the bar font and color.
Hosts that accept SVG can use the [symbolic mark](../icons/marrow-symbolic.svg).
See [launcher icons](../icons/README.md) for Omarchy palette changes.

`/// 3 ▪` means three Inbox drafts and unfinished Quick Capture text. The
square disappears after submission. The count excludes the Scratchpad,
Archive and Trash. `/// ?` means the profile could not be read. The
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
For a single build of the command line program, editor, launcher and
badge, run `blood run workflow.main -- desktop /private` in the lab.
The final line gives the fresh directory containing all four binaries.
Use that directory in place of `/private/marrow-lab` below and start
with the profile initialization step. The command uses optimization
level 1 and leaves installed programs and settings alone. It does not
bundle shared libraries.

To build the components individually instead, use these commands.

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
  "onClick": "MARROW_ISOLATED=1 /private/marrow-lab/launch --profile /private/marrow-lab/profile --editor /private/marrow-lab/editor >/dev/null 2>&1 &",
  "onRightClick": "MARROW_ISOLATED=1 /private/marrow-lab/editor --profile /private/marrow-lab/profile --inbox >/dev/null 2>&1 &"
}
```

For a disposable Waybar session, use the same command strings under
`custom/marrow-lab`, set `return-type` to `json`, keep `interval` and
`exec`, and name the two click fields `on-click` and `on-click-right`.
Place `custom/marrow-lab` in `modules-right`. The command provides a bar
widget. It does not register a D-Bus StatusNotifierItem.

Keep the background operator and output redirection on both clicks.
In a private Waybar 0.15.0 session the foreground launcher left the badge
showing idle even after the journal contained unfinished text. With the
commands above the widget refreshed while the editor stayed open. The
badge command itself must run in the foreground so the bar can read it.

The [Waybar test](../desktop/bar_tests.blood) uses Sway, a private D-Bus
session, wtype, grim and one-second polling. Set `MARROW_BUNDLE` to
the directory printed by the desktop build. Use absolute paths without
spaces or shell metacharacters. If needed, set `MARROW_WAYBAR` to the
private Waybar executable. Run `blood test desktop/bar_tests.blood --tag desktop`
in the isolated Linux test environment. The five-second interval above
is an example. The Omarchy shell itself and refresh latency on a large
on-disk profile remain unverified.
