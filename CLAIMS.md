# Capture evidence

Linux x86-64, Blood 0.0.26 (#9278c48e), marrow source tree
`7d0d8f71379dd4a4ae0320179dcaee3ca1deb5c2` (Git subtree, including tests).
The uncached workflow passed 15 headless tests, lint and CLI build.
Clang 23.1.5 warned about optimized loop vectorization.

## Proved within the model

One displayed generation can produce at most one Inbox entry. The original
request returns its ID without another journal write. A second request cannot
consume that generation or clear newer text. Assume serialized commands,
immutable saved content and complete accepted journal rows.

[Protocol conformance](marrow/protocol_tests.blood) exhausted six states
and 36 edges. The alphabet is first edit, hide, submit 11 or 12, later edit
and replay from an empty owner. It checks the implementation's state, reply,
stale refusal and append decision. This is one generation eligible for
submission and one later edit. Replay uses memory. Hidden histories outside
the explored representatives, scheduling, liveness and disk are open.

## Observed

- [Owner examples](marrow/owner_tests.blood) check untouched templates,
  Unicode whitespace, stale edits, conflicting requests, metadata and history.
- [CLI](marrow/main_tests.blood) checks one JSON command at a time, including
  a 1,048,320-byte encoded note, one byte over, and a maximum u64 request.
- [Store](marrow/store_tests.blood) reopens a capture after later typing
  and retries the original receipt. A malformed row in MemFs blocks writes.
  On Linux the [child](marrow/drill.blood) was killed once while staged
  and once after commit before replying. A competing read and write saw
  Busy while staged. Reopen found the original pad or the promoted pad,
  respectively. One identical retry in each case left one Inbox ID.

## Open

No power-loss claim, kill during commit, full disk, concurrent cold-start
trial, persistent owner process, Oath certificate, shared tagging or desktop
claim. No timings or reference application runs. See the [handoff](DESIGN.md).

## Editor checkpoint · observed

Blood 0.0.26, Linux, marrow tree `0bd4eee66ae3289c158ba13c15d075d612169156`,
workflow tree `7b667d2cb7ac4501e3675574700a4d8f9b8be4a9`. All 16 tests passed
uncached. [Forked owners](marrow/owner_tests.blood) replay one inherited
receipt and then save distinct notes under the same local numbers.
No restore or token allocator exists.

The [two-CLI trial](workflow/editor.blood) passed with Fibril f70b19894ff81487330ba62812e1a0c715033497.
One local submission preceded registration. Ignoring successful write
responses, repeating registration and reading back the tag yielded revisions
1 and 2, one tagged reference and one unchanged local draft. This covers
one fresh pair of stores and a fixed fixture account. It does not simulate
a transport cut, exercise an interactive picker or provide a tagging client.
