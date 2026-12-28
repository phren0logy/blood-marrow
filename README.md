# Marrow

Marrow is an experimental keyboard-first scratchpad and draft editor for
Linux, written in [Blood](https://github.com/anomalyco/blood). It explores
the capture workflows of [Dashtext](https://github.com/joshuadavidthomas/dashtext)
and [our fork](https://github.com/phren0logy/dashtext).

**Current scope** · A local CLI journals Quick Capture and Scratchpad edits,
promotes drafts to Inbox and resolves repeated submissions after restart.
An isolated Wayland editor exercises the same store with multiline input.
Use invented notes only. See the [evidence and limits](CLAIMS.md).

See [How the phren0logy Blood projects fit together](docs/blood-ecosystem.md)
for independent uses and planned integrations.

## Try a disposable profile

Use Blood 0.0.26 and a compatible Clang 16+ driver. Blood warns about a
loop-vectorization bug in Clang 23.1.5. Use 23.1.8 or newer on that release
line, or select another compatible driver with `BLOOD_CC`.

On a cold Blood cache, fetch once to populate package provenance receipts.
Verify the tracked lock remains unchanged before frozen verification.

```sh
blood pkg fetch
git diff --exit-code HEAD -- package.lock
blood pkg fetch --frozen
```

```sh
profile="$PWD/.marrow-lab/swifts"
blood run cli.main -- --profile "$profile" init
blood run cli.main -- --profile "$profile" apply <<'EOF'
{"Edit":{"base":{"Capture":{"generation":0}},"note":{"text":"Swifts","tags":["roof"],"flagged":true}}}
EOF
blood run cli.main -- --profile "$profile" apply <<'EOF'
{"Submit":{"request":9,"displayed":{"version":{"Capture":{"generation":1}},"note":{"text":"Swifts","tags":["roof"],"flagged":true}}}}
EOF
blood run cli.main -- --profile "$profile" draft 1
```

Choose a new disposable directory. Reuse its absolute path even when
launching elsewhere. Initialization generates a random account token.
`status` returns the same token on reopen. Each apply reads
one JSON command up to 1 MiB. Include text, tags and flagged in every
note. Omitting any field rejects the whole command. Send
`"OpenPad"` to get the active pad or create one. Read `status` for its
ID, revision and contents. Edit against the version displayed. Submit the
exact acknowledged buffer with a fresh numeric request ID. After a lost
reply, resend the identical submission. A storage error leaves the outcome
unknown. Reopen before deciding what to retry.

Pads start empty. Use a fresh profile for this revision. A saved pad
keeps its ID. To edit it again, use the `Inbox` version from `draft ID`
as the base of an Edit. This updates the saved draft in place and leaves
any active pad alone. Do not submit an Inbox draft again.

For an independent writable copy, use a new destination. A fork copies
the journal including unfinished text, history and receipts. It gets a
new account and inherits no shared tag bindings. Never reuse a raw
database copy as a second writable profile.

```sh
blood run cli.main -- --profile "$PWD/.marrow-lab/branch" fork "$profile"
```

Errors on stderr carry JSON `code` and `message`. Exit 2 indicates invalid
input, 3 a rejected operation and 4 a storage or delivery problem. On
an unknown outcome read back the profile before retrying.

## Verify

The Blood workflow checks the workspace, runs uncached headless tests,
lints and builds the executable with `blood build cli.main -o blood-marrow`.
The CLI and desktop entry points call the same Marrow package.

```sh
blood run workflow.main -- verify
./blood-marrow --profile "$profile" status
```

See the [design and implementation handoff](DESIGN.md) for the first
desktop experiment, recovery tests and integration boundaries. The
[project instructions](AGENTS.md) include the pinned Blood skill.

## Optional editor integration trial

Build both CLIs first. The [Fibril contract](https://github.com/phren0logy/blood-fibril/blob/48442b706c69d29bb505a9796f42b8cd542cf092/docs/editor-api.md)
is exercised separately from normal capture. With sibling checkouts, run

```sh
blood run workflow.main -- editor "$PWD/blood-marrow" "$PWD/../blood-fibril/blood-fibril"
```

The trial creates two temporary directories, saves each draft once, discards
registration and tag replies and verifies both stores after switching drafts.
With a catalogue session open, it removes the last assignment and resolves
the unused tag by name before reattaching it. A fork registers the same
local ID with its own account and starts without shared tags.

## Isolated Linux input trial

The optional desktop test needs Sway, swaymsg, Foot, wtype, the Blood UI
development libraries, wgpu-native v29 and a Vulkan driver compatible with
headless Wayland. The [fixture](desktop/seat_tests.blood) starts its own
private compositor and fresh CLI profiles.
Run separately after the headless workflow.

```sh
BLOOD_NO_VERDICT_CACHE=1 blood test --tag desktop -k "100 private" --show-output
```

The keyboard-only trial checks multiline recovery after Escape, undo,
Ctrl+Enter and Inbox readback. See [claims](CLAIMS.md) for the lost first
character on initial keyboard attachment and the tested bounds.

To include the [picker trial](desktop/tagging_tests.blood), build
`cli.main` as `blood-fibril` and `desktop.main` as `fibril-picker` in
the sibling Fibril checkout. Run both private desktop tests from Marrow.

```sh
MARROW_FIBRIL="$PWD/../blood-fibril/blood-fibril" \
MARROW_PICKER="$PWD/../blood-fibril/fibril-picker" \
BLOOD_NO_VERDICT_CACHE=1 blood test --tag desktop --show-output
```

The picker trial saves locally, cancels tagging, rejects a stale selection
and attaches a tag after fresh review. R reopens tagging and Escape closes
the saved view. Normal capture works without either Fibril binary.

## License

[MIT](LICENSE) © 2026 Andrew Nanton. The bundled Blood skill carries its
[own MIT notice](.agents/skills/blood/LICENSE).
