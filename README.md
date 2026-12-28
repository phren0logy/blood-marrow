# Marrow

Marrow is an experimental keyboard-first scratchpad and draft editor for
Linux, written in [Blood](https://github.com/anomalyco/blood). It explores
the capture workflows of [Dashtext](https://github.com/joshuadavidthomas/dashtext)
and [our fork](https://github.com/phren0logy/dashtext).

**Current scope** · A local CLI journals Quick Capture and Scratchpad edits,
promotes drafts to Inbox and resolves repeated submissions after restart.
Use invented notes only. See the [evidence and limits](CLAIMS.md).

See [How the phren0logy Blood projects fit together](docs/blood-ecosystem.md)
for independent uses and planned integrations.

## Try a disposable profile

Use Blood 0.0.26 and a compatible Clang 16+ driver. Blood warns about a
loop-vectorization bug in Clang 23.1.5. Use 23.1.8 or newer on that release
line, or select another compatible driver with `BLOOD_CC`.

```sh
blood run marrow.main -- status
blood run marrow.main -- apply <<'EOF'
{"Edit":{"base":{"Capture":{"generation":0}},"note":{"text":"Swifts","tags":["roof"],"flagged":true}}}
EOF
blood run marrow.main -- apply <<'EOF'
{"Submit":{"request":9,"displayed":{"version":{"Capture":{"generation":1}},"note":{"text":"Swifts","tags":["roof"],"flagged":true}}}}
EOF
blood run marrow.main -- draft 1
```

Start in a fresh checkout. The profile lives under `.marrow-lab/` in the
working directory. Each apply reads one JSON command up to 1 MiB. Send
`"OpenPad"` to get the active pad or create one. Read `status` for its
ID, revision and contents. Edit against the version displayed. Submit the
exact acknowledged buffer with a fresh numeric request ID. After a lost
reply, resend the identical submission. A storage error leaves the outcome
unknown. Reopen before deciding what to retry.

## Verify

The Blood workflow checks the workspace, runs uncached headless tests,
lints and builds the executable.

```sh
blood run workflow.main -- verify
./blood-marrow status
```

See the [design and implementation handoff](DESIGN.md) for the first
desktop experiment, recovery tests and integration boundaries. The
[project instructions](AGENTS.md) include the pinned Blood skill.

## License

[MIT](LICENSE) © 2026 Andrew Nanton. The bundled Blood skill carries its
[own MIT notice](.agents/skills/blood/LICENSE).

## Optional editor integration trial

Build both CLIs first. The [Fibril contract](https://github.com/phren0logy/blood-fibril/blob/f70b19894ff81487330ba62812e1a0c715033497/docs/editor-api.md)
is exercised separately from normal capture. With sibling checkouts, run

```sh
blood run workflow.main -- editor "$PWD/blood-marrow" "$PWD/../blood-fibril/blood-fibril"
```

The trial creates two temporary directories, saves once, discards registration
and tag replies and verifies both stores. It uses an invented account valid
only in that temporary catalogue.
