# Quick Capture on a disposable Sway seat

Quick Capture is Marrow's view for writing a new note. This trial opens
it with a keyboard shortcut inside a throwaway Linux desktop session. It is for
developers testing the window. It is not an installation guide.

Use only a private session of the Sway window manager, with a profile holding
invented notes, prepared with `init`. Keep the whole lab under a trusted
mode 0700 directory. The session must already have its own HOME,
XDG_RUNTIME_DIR and Wayland display and inherit MARROW_ISOLATED=1. That setting
only confirms your intent. It does not isolate anything.

Build Marrow with `blood build desktop.main --opt 1 -o /absolute/path/marrow`,
using a fresh path inside the lab. For example, in the
temporary Sway config only, with fixed trusted paths and no shell variables
or user content in the binding, use

```sway
bindsym --no-repeat Mod4+Shift+F12 exec /tmp/example-private-seat/marrow --profile /tmp/example-private-seat/profile capture
```

Replace the example directory with the actual private directory. Use
canonical absolute paths without spaces or shell metacharacters in this
config. Never install this binding. Use the same profile and binary on
each invocation. Wait for keyboard focus before typing.

Use `pad` or `inbox` in place of `capture` to request another view.
In the window use Ctrl+1, Ctrl+2 and Ctrl+3 for Quick Capture,
Scratchpad and Notes respectively. Notes starts in Inbox.

The first invocation owns the window. Later invocations use
[profile locks](../desktop/launcher.blood) to request a view. Keep
these locks in place. A caller waits for its turn, checks that the
previous acknowledgement has cleared and signals the desired view.
Each lock wait allows 500 ms. The caller checks for acknowledgement
up to 500 times with 2 ms sleeps. Scheduling and filesystem operations
can extend these intervals.

Exit 0 from a later caller confirms receipt of the request. Check the
visible view, keyboard focus and save status separately. On failure or
a lost reply, inspect the private seat and check
`marrow --profile PATH status` before retrying.

## Evidence and limits

The intended invariant is one window owner per stable profile among
cooperating launchers on local Linux filesystems with advisory locks.
This covers Quick Capture, Scratchpad and Inbox requests. Do not replace
the profile or its lock files, share it across seats or terminate the
owner while editing. Tear down the disposable seat after an interrupted trial.

Earlier trials with a separate launcher do not establish scheduling,
liveness, crash recovery, focus, desktop-wide shortcut safety or power-loss
behavior for this build. See the [tested bounds](../CLAIMS.md) and
[Weftbook rules](weftbook.md) for handling any selected notes.
