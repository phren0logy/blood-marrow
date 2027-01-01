# Marrow tray in an isolated session

Marrow is a local scratchpad. This trial shows its draft count in the tray of
Omarchy, a Linux desktop. It never shows note text. Use it only in a throwaway
session with invented notes.

The [Blood tray command](../desktop/tray.blood) emits one line of JSON
per invocation. Omarchy's built-in command widget can put it in the tray
drawer. The bar supplies its own font, colors and refresh timer. Left click
requests Quick Capture through [Marrow's profile locks](../desktop/launcher.blood).
Right click opens **Notes** in the Inbox. From Capture, choose **Notes**
to browse without submitting your unfinished text.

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

From the workspace root in the lab, run

```sh
PATH="$HOME/.blood/toolchains/v0.0.29:$PATH" blood run workflow.main -- desktop /private
```

The final line gives the fresh directory containing `marrow`.
Use that directory in place of `/private/marrow-lab` below. The workflow
uses optimization level 1 and leaves shared libraries on the host.
If the Linux renderer is outside the loader's search path, use the
[private SDK option](trials.md#stage-a-linux-build-with-its-renderer)
and keep the resulting `lib/` beside `marrow`.

```sh
/private/marrow-lab/marrow --profile /private/marrow-lab/profile init
MARROW_ISOLATED=1 /private/marrow-lab/marrow --profile /private/marrow-lab/profile badge
```

In the disposable Omarchy shell's `shell.json`, include `omarchy.tray`
on the bar and append this object to `bar.layout.tray`. Use only trusted,
literal paths in command entries. The bar executes them through a shell.

```json
{
  "id": "marrow-lab",
  "type": "command",
  "interval": 5,
  "exec": "MARROW_ISOLATED=1 /private/marrow-lab/marrow --profile /private/marrow-lab/profile badge",
  "onClick": "MARROW_ISOLATED=1 /private/marrow-lab/marrow --profile /private/marrow-lab/profile capture >/dev/null 2>&1 &",
  "onRightClick": "MARROW_ISOLATED=1 /private/marrow-lab/marrow --profile /private/marrow-lab/profile inbox >/dev/null 2>&1 &"
}
```

For a disposable Waybar session, use the same command strings under
`custom/marrow-lab`, set `return-type` to `json`, keep `interval` and
`exec`, and name the two click fields `on-click` and `on-click-right`.
Place `custom/marrow-lab` in `modules-right`. The command provides a bar
widget. It does not register a D-Bus StatusNotifierItem.

Keep the background operator and output redirection on both clicks.
In a private Waybar 0.15.0 session the foreground launcher left the badge
showing idle even after the journal contained unfinished text. Running
the launcher in the background let the widget refresh while the editor
stayed open. Keep `badge` in the foreground so the bar can read its output.

The [Waybar test](../desktop/bar_tests.blood) uses Sway, a private D-Bus
session, wtype, grim and one-second polling. Set `MARROW_BUNDLE` to
the directory printed by the desktop build. Use absolute paths without
spaces or shell metacharacters. If needed, set `MARROW_WAYBAR` to the
private Waybar executable. Run `blood test desktop/bar_tests.blood --tag desktop`
in the isolated Linux test environment. The five-second interval above
is an example. The Omarchy shell itself and refresh latency on a large
on-disk profile remain unverified.
