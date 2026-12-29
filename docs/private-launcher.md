# Quick Capture on a disposable Sway seat

Quick Capture is Marrow's small window for writing a new note. This trial opens
it with a keyboard shortcut inside a throwaway Linux desktop session. It is for
developers testing the window. It is not an installation guide.

Use only a private session of the Sway window manager, with a profile holding
invented notes, prepared with `init`. Keep the whole lab under a trusted
mode 0700 directory. The session must already have its own HOME,
XDG_RUNTIME_DIR and Wayland display and inherit MARROW_ISOLATED=1. That setting
only confirms your intent. It does not isolate anything.

Build `desktop.launcher.main` and `desktop.main` with `blood build` and
use `-o` to put the two executables inside the lab. For example, in the
temporary Sway config only, with fixed trusted paths and no shell variables
or user content in the binding, use

```sway
bindsym --no-repeat Mod4+Shift+F12 exec /tmp/example-private-seat/launch --profile /tmp/example-private-seat/profile --editor /tmp/example-private-seat/editor
```

Replace the example directory with the actual private directory. Use
canonical absolute paths without spaces or shell metacharacters in this
config. Never install this binding. Use the same profile and binary on
each invocation. Wait for keyboard focus before typing.

The first invocation holds the owner lock and runs the editor with
`--resident` until it exits. Escape hides it. A later invocation asks
the owner to reveal it. The owner sends one `s` only after a complete
`hidden` line. A request while visible coalesces without queuing a future
reveal or forcing focus. Normal submission can exit the editor. The next
invocation starts a fresh owner. The controller discards editor output,
including submission receipts. Use the existing private CLI to check state.

* Exit 0 from a later caller means the controller acknowledged the batch.
  It does not confirm focus, successful reload or persistence. The first
  invocation returns 0 on clean editor exit.
* Exit 2 indicates a guard, usage or path refusal. Exit 4 means failure
  or uncertainty. Inspect the private seat before invoking again.
* Reserve `.resident.lock`, `.reveal.lock` and `.accepted.lock` in this
  profile. Keep them in place. The owner checks for shared request locks
  after 10 ms of pipe silence. Callers wait up to 500 ms to join a batch,
  then probe for acknowledgement up to 500 times with 2 ms sleeps.
  Scheduling and filesystem operations can extend these intervals.

## Evidence and limits

The intended invariant is one controller per stable profile among
cooperating launchers on local Linux filesystems with advisory locks.
Only that controller writes the resident pipe. A direct editor invocation
bypasses the lock. Do not replace the profile or its lock files, share it
across seats or terminate a controller while editing. A visible child may
outlive an abruptly killed controller. Tear down the whole disposable seat
after an interrupted trial.

[Observed process test](../desktop/launcher_tests.blood) on Blood 0.0.26
uses two overlapping cold invocations, one additional visible request,
two fragmented hide reports and two reveals of one [fake resident](../desktop/launcher_fixture.blood).
It checks the event log, unchanged invented database bytes, guard and
relative editor refusal, and ownership release after failed spawn.
This sample does not prove scheduling, liveness, crash recovery, focus,
desktop-wide shortcut safety or power-loss behavior. See the
[Weftbook rules](weftbook.md) for handling any selected notes.
