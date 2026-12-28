This is a Blood workspace (`workspace.blood` lists member packages).
Run `blood guide` for syntax/laws, `blood guide std` for typed stdlib signatures, and `blood guide list` for all topics.
Run `blood check` and `blood test` after edits (both auto-sync disk).

## Blood workflow

Read the [pinned Blood skill](.agents/skills/blood/SKILL.md) before editing
Blood code. Follow the pinned compiler's guide when upstream guidance differs.
Use only Blood for implementation, dependencies, fixtures, tests, benchmarks,
process drills and automation. Check the standard library and first-party
packages first. Keep effects explicit and capability grants minimal.

Start projects and packages with `blood new`. Pin the workspace toolchain.
Include its complete `share/skill` under `.agents/skills/blood/` with the
upstream license and extend the generated AGENTS.md with these conventions.
For upgrades follow `blood guide upgrading`, use Blood's update, toolchain,
package and rewrite commands as indicated, refresh the skill and license,
review the diff and verify again. Track dependency locks when generated.

## Safety and verification

Read [DESIGN.md](DESIGN.md) before changing capture semantics. Use invented
data and disposable profiles. Keep the app ID, IPC endpoint, shortcuts and
storage isolated from installed apps. Start fresh after data model changes.
Do not add migrations, compatibility code or access to live draft libraries.

Use named Blood tests and independent expected outcomes. Run `blood check`
and `blood test --skip-tag desktop` after edits. Tag real Wayland tests
`desktop` and run them separately in an isolated session for UI changes.
Run `blood run workflow.main -- verify` from the workspace root before
finishing. It checks, runs uncached headless tests, lints and builds the demo.

Use verify for bounded state exploration, Blood Oath for supported contracts
with proof replay and negative controls, and Coag for reproducible extended
campaigns when compatible with the pin. Preserve failures as named regressions.
Record actual test bounds and any untested desktop or recovery claims.
