# Marrow

Marrow is an experimental keyboard-first scratchpad and draft editor for
Linux, written in [Blood](https://github.com/anomalyco/blood). It explores
the capture workflows of [Dashtext](https://github.com/joshuadavidthomas/dashtext)
and [our fork](https://github.com/phren0logy/dashtext).

**Current scope** · A command-line demo shows how Quick Capture and Scratchpad
handle Ctrl+Enter. The tests also cover Escape. The demo uses invented IDs,
opens no windows and saves no data.

See [How the phren0logy Blood projects fit together](docs/blood-ecosystem.md)
for independent uses and planned integrations.

## Run the demo

Use Blood 0.0.26 and a compatible Clang 16+ driver. Blood warns about a
loop-vectorization bug in Clang 23.1.5. Use 23.1.8 or newer on that release
line, or select another compatible driver with `BLOOD_CC`.

```sh
blood run marrow.main
```

## Verify

The Blood workflow checks the workspace, runs uncached headless tests,
lints and builds the executable.

```sh
blood run workflow.main -- verify
./blood-marrow
```

See the [design and implementation handoff](DESIGN.md) for the first
desktop experiment, recovery tests and integration boundaries. The
[project instructions](AGENTS.md) include the pinned Blood skill.

## License

[MIT](LICENSE) © 2026 Andrew Nanton. The bundled Blood skill carries its
[own MIT notice](.agents/skills/blood/LICENSE).
