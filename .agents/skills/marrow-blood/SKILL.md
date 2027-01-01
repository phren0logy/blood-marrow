---
name: marrow-blood
description: Use when working on capture, drafts and offline history.
---

# Working on Marrow

Read the [capture design](../../../DESIGN.md) and [scope](../../../docs/weftbook.md).
Try an invented capture through close and reopen without a network.
Distinguish a saved local draft from delivery to another device. If the
backing record changed, preserve both versions for review. A successful
write alone cannot establish delivery.

Use the root or `platform` workspace pin and its matching installed release skill.
Follow [project instructions](../../../AGENTS.md) for setup and verification.
Upgrade only on explicit request. Leave overrides unset and the host default
unchanged. This guide grants no access.

Use `marrow guide list` for offline instructions from the built version.
Check the exchange, formats and retry topics against the
[guide source](../../../marrow/guide.blood) when changing app handoffs.

## Choose checks by risk

For prose or skill instructions alone, follow the documentation rule in
[AGENTS.md](../../../AGENTS.md). For code, name the failure first.

Use the VM for draft transitions and conflict decisions. Exercise reopen
and offline recovery against disposable storage. Keep desktop evidence
separate from headless checks.

Use the pinned release skill and `blood guide testing` for current syntax.
Inspect callers and preview selection with `blood test TARGET --list`
when scope is unclear. Widen to `--all-reaching` for indirect callers.
Check how many tests executed. Replay a failing seed or token before
expanding the run. Record proof bounds and whether the case was reached.
A sample or inconclusive result cannot establish a proof.

When a required run is slow, use `--slowest` or phase profiling on that
run. Reuse evidence only for matching inputs, compiler, dependencies and
assumptions. Give the required combined checks one owner.

## Choose a useful example

Follow the user's edit through save and reopen within the requested
scope. Reuse a disposable profile. Keep separate evidence for stale
edits, restart and delivery. A headless check cannot establish that a
person can reach the action with a keyboard on a particular device.
