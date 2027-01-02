# Capture evidence

See the [local save and replay model](#proved-within-the-model),
[proposal readback](#local-proposal-readback-and-handoff--observed) and
[profile import recovery](#profile-import-recovery--observed)
for tested bounds. Desktop rollout remains on hold.

## Profile import recovery · observed

Linux x86-64, Blood 0.0.30 (`b47e811c`), Marrow base `8a796e3`,
marrow tree `7d18e9ee4f9c5f1821d4c917b2bd4802aae440c0`,
CLI tree `65c0d0240e7c3b6889492d41603b825cfa7c8970`.
Under one writer lease, a reviewed batch must recover as a whole.
Replaying the same review must keep the original copies and source
receipts without consuming the stash or submitting the active pad.

The [Linux test](marrow/store_tests.blood) killed one child after
[staging](marrow/transfer_profile.blood) two `Import` commands and
another after commit before reply. The [reader](marrow/drill.blood)
checked each disposable profile before retry. The first had no imports.
The second had both, mapping source 17 revision 4 and source 9 revision 1
to local IDs 2 and 3. Two identical command line retries per profile
returned those IDs in order. Both notes, tags, flags and origins matched.
Pad 1 remained active, capture stayed at generation 1 with its unfinished
text and no submission receipts appeared. Committing just the first row
early or skipping duplicate detection each made the restart assertion fail.

The [headless workflow](README.md#check-your-copy) passed 221 tests.
The optimized [transfer command](cli/transfer.blood) also imported IDs
2 and 1 from a separate disposable source in that order. Repeating the
review returned IDs 1 and 2 again. Reopening confirmed both origins.
These observations cover scheduled process kills and local files.
Guest reboot with this importer, physical power loss, interruption
inside a storage call and delivery remain open.

## Relocated Linux renderer · observed

The beefmarchy and Strix installers built `dafaa37` with Blood 0.0.29
(`60aab0c7`, optimization level 1). Both installed binaries matched
SHA-256 `199d91a1bee9b3459a733c3732846258f8af9eb3c411fe1f4aff3f1339539dcc`.
Both resolved the sibling renderer without loader overrides. In disposable
profiles, numbered and quoted output for `--lines 1:1,3:4` omitted the
second line and matched expected bytes. Quoting `1:1,3:5` from four
lines exited 2 with empty stdout. Both retained the verified `73c9b92`
binary and preserved launcher, settings and paired tools. No window or
live profile was used.

On beefmarchy, the installed test build at `73c9b92` (Blood 0.0.29
`60aab0c7`, optimization level 1, SHA-256 prefix `83f295bc002d`)
resolved the existing sibling renderer through the original CLI symlink
from `/` without loader overrides. The guide opened. Two identical
deliveries returned one reference in a fresh profile. Numbered and
quoted output matched lines 2–3 exactly, and requesting 3–5 of four lines
returned exit 2 with empty stdout. Launcher, settings, picker and library
hashes were unchanged. The old binary and manifest were backed up.
This check covered CLI startup and exchange only.

Following `a12aee5`, the installed beefmarchy executable (`50a367cb421b`)
failed at startup with exit 127. Its runpath was `/usr/local/lib`.
The [private staging workflow](workflow/linux.blood) used Blood 0.0.29
(`60aab0c7`), Clang 23.1.5 and optimization level 1. The [driver](workflow/wgpu.blood)
put `$ORIGIN/lib` first. After moving the bundle into a path with a space,
`ldd` resolved the sibling renderer (`be0d8270dd9d`). From `/`, a temporary
PATH symlink to Marrow (`305bebc9822a`) ran the guide and a disposable
UTF-8 receive and readback without loader overrides. Removing the sibling
library directory reproduced exit 127. Restoring it allowed startup again.

This assumes a trusted private bundle and matching SDK. The 204 headless
tests include linker argument checks and incomplete SDK cleanup. This
exercise did not open a window, replace the installation or verify GPU
or text input behavior. The installed executable retained its original hash.

## Backup check before restore · observed on Linux

Following `548bd05`, Blood 0.0.29 (`60aab0c7`) passed 202 uncached
headless tests. With a trusted stable directory, the [CLI check](marrow/receive_tests.blood)
replayed an invented backup without a configured profile and returned
only the result. [MemFs cases](marrow/backup_tests.blood) refused malformed,
altered and noncanonical bytes and a checksummed impossible transition.
The optimized executable (`13d60f111dcf`) followed the [offline guide](marrow/guide.blood)
with one UTF-8 note. The backup hash stayed unchanged, a missing file
gave exit 2 with empty stdout, and a separate restore reopened the note
with its CRLF intact under a fresh account. Replay does not establish
authenticity, future disk availability or compatibility across releases.

## Blood 0.0.29 · observed headlessly

On Linux at `eb2c835` with the updated workspace pins and lock, Blood
0.0.29 (`60aab0c7`) passed 201 uncached headless tests in the
[verification workflow](workflow/main.blood). Both workspaces passed
check and lint. The desktop and transfer binaries built. This run did
not exercise a live window or device. The installed Oath 0.7.4 embeds
Blood 0.0.26, so the earlier proof remains scoped to its original image.

## Blood 0.0.29 receiver · observed on Linux

At `1e3c988` on beefmarchy, the [tag handoff](desktop/carry_tests.blood)
passed once with Blood 0.0.29 (`60aab0c7`, `--opt 1`, Marrow SHA-256
prefix `1d6492ed397b`). The [earlier helpers](#desktop-tag-release--observed-on-linux)
were unchanged (Circulation `e950c90`, Fibril CLI and picker `c086200`).
Two setup attempts stopped before handoff. The default build lacked
WebGPU support, then the renderer found no compatible adapter. The
passing run used a private WebGPU SDK and exposed the software Vulkan
driver to the network-disabled headless Sway session.

Resize and hiding the window each invalidated a pending confirmation.
After fresh release, cancelling import left the catalogue unchanged.
The picker refused substituted bytes. Restoring and approving the
original added only the selected tag, with zero notes on the receiver.
This used invented data in two disposable homes on one host. It did
not test network delivery, installed apps or physical devices.

## Phone tag retry · observed headlessly

At `ef3deaf`, [the phone test](mobile/phone_tests.blood) used two notes
with the same title in MemFs. While note 2 reviewed `sky/air`, note 1
added `rain`, moving `sky/air` to the second row. The stale confirmation
left the catalogue byte-for-byte unchanged. Reopening showed no selection.
Only a fresh choice and confirmation attached `sky/air` to note 2.
Both note bodies and local labels stayed intact. This covers one ordering
with Fibril `eb8a709` and Blood 0.0.27 on Linux (201 uncached tests passed).
It does not exercise native iOS input or a process restart.

## Nested compiler selection · observed on Linux

At `1a907b2`, a disposable copy of [the workflow](workflow/main.blood)
kept `run` and `build_env` and called `blood --version --json` from
the root and platform directories. Direct commands selected the pinned
0.0.27 (`b574eb11`). With the ordinary launcher on PATH, both children
reported the host default 0.0.28 (`de7e0ab5`). With the
[documented PATH](README.md#check-your-copy), both reported 0.0.27.
The 201-test uncached verification at that revision used the latter
invocation. This check covers managed Linux toolchains only.

## Desktop tag release · observed on Linux

The receiver should only see the tag bytes approved for this run.
This assumes a trusted route configuration, private stable directories,
an independently checked digest and a picker that enforces it. The
[desktop trial](desktop/carry_tests.blood) used two disposable homes
on one network-disabled Linux Sway seat. It copied the pending file
locally. It did not test transport or authenticate a sender.

Cancellation left the released bytes intact and the catalogue unchanged.
On **Review again**, substituting another valid export and trying to
approve it left the catalogue unchanged. Restoring the approved file
allowed acceptance without retyping a path. The recipient had the
requested tag and zero notes. Separate checks refused a wrong device,
wrong digest, missing picker configuration and occupied destination.

Following `2ccb28e`, a prepared release must expire on resize or focus
loss. In the private Sway trial the original optimized build released
the file on Y after shrinking and restoring the window. With direct
event polling during review, neither resize (640 × 460 then 960 × 640)
nor hiding and restoring the window allowed Y to write a file or
change the catalogue. Preparing again and confirming succeeded.
Five selected desktop checks passed with the optimized Linux build
(`50a367cb421b`, Blood 0.0.27) and the same helpers listed below.
This samples one sequence per interruption on the receiver. All 201
uncached headless tests passed, including cancellation copy and the
timeout case where the result remains unknown.

Following `278bfe0`, Blood 0.0.27 passed 199 uncached headless tests,
both lint checks and 13 selected desktop tests. SHA-256 prefixes were
`12e786a76dfa` for development Marrow, `d715e447a7a1` for Circulation
(`e950c90`, opt 1), `a8d3551af2d3` and `0dc2d595654d` for the Fibril
CLI and picker (`c086200`). No new macOS, phone or crash recovery claim.

## Editing received text · observed on Linux

On the changes following `346e44d`, the desktop editor uses Blood
0.0.27's `Document.last_caret()` after applying an edit. Undo should
return to the active end of the original selection. In the
[backward replacement test](desktop/movement_tests.blood), the previous
calculation put the caret at byte 18 instead of byte 3. The test also
checks redo and both deletion directions. Vertical movement uses
`LengthLimit.fit_prefix` to keep a grapheme column across short lines.
These cases sample combining marks, a skin tone, a joined emoji and
CRLF. They do not establish full Unicode 18 coverage.

The [private clipboard trial](desktop/inbox_tests.blood) received text
from stdin, copied it through the desktop, then edited the quoted copy.
After replacement, undo, redo and undo, typing `!` put it before both
selected clusters on reopen. The old reference returned exit 3 with
empty stdout. The [layout checks](desktop/browser_tests.blood) cover
control positions in Relay, Press and Sonar. Marrow borders the outer
panel around the scroll area. The [store](marrow/store.blood) reads
ordinary text and decodes JSON in Blood. It retains no SQLite JSON
row offsets and uses neither SQL random function.

The first [burst trial](desktop/ime_tests.blood) stopped at case 11
with the draft untagged. The compositor advanced twice without forwarding
preedit. The fixture now allows one attempt per typed letter, only
resending after an advanced serial without delivery. It still requires
the outgoing preedit and completion before testing confirmation.
The workflow passed all 199 uncached headless tests and both lint checks.
All 13 selected desktop tests then passed in network-disabled private
Sway. SHA-256 prefixes were `7e5fb792719d` for development Marrow,
`a8d3551af2d3` for Fibril, `0dc2d595654d` for its picker and
`8503299d36cd` for Circulation. No macOS or physical phone run for
this change. Production picker behavior and the desktop release hold
are unchanged.

## App text exchange · observed on Linux

On the JSON input change based on `7f45a37`, Blood 0.0.30 (`b47e811c`)
passed 211 uncached headless tests. The [configured app test](marrow/receive_tests.blood)
failed before the change when replaying a plain delivery as a JSON
string. Seven invalid or blank inputs and an extra argument left the
inspected profile unchanged. Plain input retained literal escapes.
With the optimized CLI (`05792f8d8b9a`), request 42 returned the same
receipt for literal and escaped é. Two JSON values returned exit 2 and
changed text returned exit 3, both with empty stdout. The original
two-line text still matched exactly. These observations cover local
input only.

On the JSON export change based on `3ae147b`, Blood 0.0.30 (`b47e811c`)
passed 211 uncached headless tests. The [CLI tests](marrow/receive_tests.blood)
decode the whole note, check exact output for selected ranges and require
empty stdout for stale and wrong-profile receipts. The separate ranges
case returned exit 2 before implementation. The optimized CLI
(`6b9fb189be9a`) exported lines 2 and 4–5 of five invented lines as one
JSON string, preserving quotes, Δ, a backslash, CRLF and LF. Requesting
line 6 as well gave exit 2, `invalid_lines` and zero stdout bytes.
These checks stop at local stdout. They establish no external delivery.

Following `d61521a`, Blood 0.0.29 (`60aab0c7`) passed 210 uncached
headless tests. The [phone import regression](mobile/review_tests.blood)
failed before the change. In MemFs, 524,160 double quotes and 1,048,576
ASCII letters each stayed outside review, with the input intact, Inbox
empty and Capture still present. Confirming a shorter UTF-8 replacement
created one note. The optimized CLI (`8545b442652b`) returned exit 2,
`too_large` and empty stdout for the quotes. Request 42 then accepted
the shorter input and read it back exactly. No device or simulator run.

Following `d23474f`, Blood 0.0.29 (`60aab0c7`) passed 209 uncached
headless tests. The [busy delivery test](marrow/receive_tests.blood)
held an uncommitted import of request 42 while a separate CLI process
tried that number. In three fresh profiles the CLI returned exit 4,
`busy` and empty stdout. After commit, retrying identical text returned
the original receipt and different text returned `conflict`. After
rollback the other text saved successfully. Each profile ended with
one draft and one import, with exact body readback. This samples a
held write lease, not every lock schedule or an interrupted commit.

Following `a9a864e`, Blood 0.0.29 (`60aab0c7`) passed 208 uncached
headless tests. The [configured app test](marrow/receive_tests.blood)
used a disposable HOME, two independent profiles and request 42. Both
profiles had note 1 at revision 0. An identical retry returned the same
receipt. Different text in the same profile returned `conflict`. After a
profile switch, reading the first receipt returned `wrong_profile` with
empty stdout. An explicit read from the original profile recovered the
exact text. The optimized CLI (`10b1f2bb8590`) also passed the README
pipeline with UTF-8 input and a profile path containing a space. These
checks cover sequential invocations. They do not test simultaneous
changes to the configuration file or divergent copies of one store.

Following `687e327`, Blood 0.0.29 (`60aab0c7`) passed 207 uncached
headless tests. The [separate range test](marrow/receive_tests.blood)
compared all six formats on three ranges, including a CR followed by a
blank LF line after omission. Seven invalid selections returned exit 2
with empty stdout and the inspected profile stayed unchanged. In a
disposable profile the optimized CLI (`10b1f2bb8590`) previewed and
quoted lines 1, 3 and 4 exactly and rejected a final range ending at 5.
Only numbered output identifies gaps. Review the meaning before sharing.

Following `59f9436`, Blood 0.0.29 (`60aab0c7`) passed 206 uncached
headless tests. The [numbered review checks](marrow/receive_tests.blood)
covered blank lines, tabs, quotes, mixed endings, a final unterminated
line and refusal of stale and cross-profile receipts. In a fresh profile
the optimized CLI (`e7a8836d055a`) numbered lines 2 and 3 of a four-line
note, quoted the same selection exactly and returned exit 2 with empty
stdout for 3 through 5. Review assumes private output. The CLI cannot
control terminal history or forwarding. No installed build was changed.

Following `e43948b`, Blood 0.0.29 (`60aab0c7`) passed 205 uncached
headless tests. The [line export tests](marrow/receive_tests.blood)
checked all five formats against the same UTF-8 excerpt with mixed line
endings. Invalid or incomplete ranges, archived notes, stale references
and references from another profile produced no note bytes on stdout.
In a disposable profile the optimized CLI (`7fbad1f3c648`) preserved
line 2 including CRLF, quoted lines 2 through 3 exactly and refused
lines 3 through 5 of a four-line note with exit 2. The caller must
review the line numbers for that revision. No GUI or device was tested.

Following `0977d31`, Blood 0.0.29 (`60aab0c7`) passed 202 uncached
headless tests. The [built CLI test](marrow/receive_tests.blood) opened
all four [guide topics](marrow/guide.blood) with an empty environment.
Unknown topics and extra arguments returned exit 2 with JSON on stderr
and empty stdout. A 1,048,577-byte delivery returned `too_large` and
left the profile unchanged. The optimized build (`188b578feed5`) also
returned the same reference twice for request 42 in a fresh profile,
kept the checked task in checklist output and reproduced the original
bytes in plain output. No installed app or device was exercised.

Following `15bd215`, Blood 0.0.29 (`60aab0c7`) passed 202 uncached
headless tests. The [built CLI](marrow/receive_tests.blood) took a
receipt on stdin and returned a checklist without duplicating boxes
or losing completion. Quoting preserved mixed CR, LF and CRLF endings.
Plain output and both reopened profiles matched the originals.
The [phone model](mobile/review_tests.blood) exported a completed
and an open task in MemFs, keeping the input file and note unchanged.
These examples cover one level of list markers. No live clipboard,
phone or external destination was exercised for this change.

The [built CLI regression](marrow/receive_tests.blood) following
`aa09650` passes stdout from `receive 42` unchanged to `text -`.
Two independently initialized profiles both have note 1 at revision 0
with different UTF-8 content. The wrong profile and an old revision
must return exit 3, empty stdout and the respective JSON error codes
`wrong_profile` and `stale` on stderr. This covers the default output
and all five named formats. Reopening both profiles checks logical
state. A matching retry preserves the original receipt and exact CRLF
bytes, and a fresh reference returns the edit. This assumes distinct
profile tokens and current snapshots. Divergent clones are outside
the check. Blood 0.0.27 passed all 200 uncached headless tests on
Linux. No new desktop or device trial was run for this regression.

On the changes following `31b2c47`, Blood 0.0.27 passed 198 uncached
headless tests. [Receipt tests](marrow/receive_tests.blood) checked
identical retries, divergent input, stale revisions, a distinct profile
with the same ID, multiple references on stdin and UTF-8 output.
The guarantee assumes independent profile tokens and a current local
snapshot. An old receipt cannot select a later revision. There is no
guarantee about what a receiving application does with the bytes.

Thirteen desktop tests passed in network-disabled private Sway after
an initial compiler resource refusal before execution. Development
Marrow SHA-256 prefix `12c1efbf7cb3` used the same Fibril and Circulation
binaries as the capture trial below. The [clipboard trial](desktop/inbox_tests.blood)
passed a real receipt to the configured command on stdin, checked the
checklist, then read back the original, immediate paste and reviewed
quote. [Review tests](desktop/shared_tests.blood) covered cancellation
and an outside edit. The [mobile test](mobile/review_tests.blood) used
MemFs to exercise changed input, occupied output and successful readback.
No device, Files integration, macOS, power-loss or real delivery claim.

## Capture and exchange · observed on Linux

The invariant is that browsing, cancelling an archive and copying a
transformed note leave the original intact. Only an explicit paste adds
another note. On the changes following `a93c82b`, Blood 0.0.27 passed
195 uncached headless tests and both lint checks. The [toolbar
test](desktop/browser_tests.blood) exercised Relay, Press and Sonar at
800 × 480. [Mobile touch events](mobile/surface_tests.blood) moved
between two Unicode lines at 740 × 145 and submitted once. These are
headless samples. No physical phone or macOS verification for this change.

Thirteen isolated desktop tests passed in network-disabled Linux Sway
with invented data. The [clipboard trial](desktop/inbox_tests.blood)
read back the original, plain paste and quoted paste by ID. The
[composition trials](desktop/ime_tests.blood) required a picker built
with Wayland text-input-v3 headers. An earlier build without them never
activated the input method. SHA-256 prefixes were `932288398c59` for
development Marrow, `2b24656394eb` for the optimized Fibril picker
(source `eb8a709`, disposable manifests updated for Blood 0.0.27),
`3dbe23240437` for the Fibril CLI (same source on 0.0.26) and
`8503299d36cd` for Circulation. The [editor trial](workflow/editor.blood)
also passed with optimized Marrow `70687e6383fa`.

The [tag export test](desktop/shared_tests.blood) checks that neither
initial export nor export after a merge includes the first draft ID.
Use fresh catalogues with Fibril `eb8a709`. The earlier trial below
did not check this ID and the earlier format could disclose it.

## One tag through Circulation · observed locally

At `afa3f8d` with Blood 0.0.26 the [private Notes trial](desktop/carry_tests.blood)
used two disposable homes in isolated Linux Sway without networking.
Marrow (development build SHA-256 prefix `e67a28a000c5`) called Fibril
`7499e3d` and Circulation `ca8b68e` (`--opt 1`, `8503299d36cd`).
The sender tagged the older of two notes, cancelled carry, then wrote
one tag. Its bytes matched Fibril's single-tag export. The note text,
account token and unrelated tag were absent. Preparing alone made no
pending file. Confirmation created one with mode 0600. Returning to
the editor changed the original note without adding a copy.

Circulation refused the wrong receiver and released identical bytes
for the right one. Cancelling receiver review preserved the catalogue.
Approval added the tag with an empty Inbox. Separate cases covered a
changed source, wrong digest and occupied destination. The root workflow
passed 194 uncached tests. Five isolated desktop checks passed separately.
This exercises local file exchange only. Physical delivery, sender identity,
power loss and Apple UI behavior remain unverified for this flow.

## Bring in and Send out · observed locally

Private test installs of `7672404` passed CLI help and disposable
profile checks on all three desktops. Each repeated one numeric
`receive` request, observed only ID 1 in Inbox and verified that
`text 1 0` reproduced the original UTF-8 bytes including CRLF.
Each retained its previous executable and settings. SHA-256 prefixes
identify the installed programs.

| Desktop | Marrow | Fibril CLI | Fibril picker |
| --- | --- | --- | --- |
| beefmarchy | `791d31e63ad3` | `da176432ea96` | `c277563624fb` |
| Strix | `b5f9f55e50b2` | `da176432ea96` | `ce2c127d5f5d` |
| Mac build 13 | `98a04c867da1` | `b2714e897000` | `156ccbbaad07` and `6224e170a321` |

The private Sway pairing below ran on beefmarchy only. Installation
opened no live windows or existing note libraries. This desktop change
did not update iOS or lift the release hold.

Based on `bb3722b` with Blood 0.0.26. The [CLI case](marrow/receive_tests.blood)
kept unfinished Capture and Scratchpad text, reused a numeric delivery ID
after a local edit and rejected changed input, blank text, an oversized
encoded note and an archived replay. A stale revision emitted no note text.
The [menu tests](desktop/shared_tests.blood) checked the two directions
and Greek final sigma in titles and labels under an exact tag ID restriction.

Linux private Sway, optimized Marrow, Fibril CLI SHA-256 prefix
`da176432ea96` and picker `c277563624fb`. The [editor trial](desktop/seat_tests.blood)
covered cancellation, stale and fresh retries, a repeated launch, an edit
and an archive during selection. The [clipboard trial](desktop/inbox_tests.blood)
copied and pasted within Marrow and read both notes through the CLI,
including the final two spaces. No live email client or dictation service
was involved.

The [offline test](desktop/flow_tests.blood) used Circulation's
`link_lab.main` from `e8868f2` with two disposable profiles. It exported
one of two notes, refused another device label with exit 3 and no output
file, then released the exact JSON for the intended label. Two reviews
and imports produced one local ID. Fibril's catalogue bytes matched before
and after cancelling both menus and after looking up the receiving profile.
The test supplied the digest independently of the envelope on one host.
This covers local file handoff only. Network delivery, sender identity,
mobile integration and real mailbox or agent submission remain untested.

## Related and Same tag · sampled

Based on `b00223b`, Blood 0.0.26. The [filtered Inbox case](marrow/related_tests.blood)
missed Greek final sigma before case folding. It now finds both the Japanese
and Greek matches in Inbox order and leaves the database unchanged.
The [desktop test](desktop/shared_tests.blood) used a headless window and
two disposable catalogues with the installed Fibril CLI from `d9c3ed5`,
following the [carried merge drill](https://github.com/phren0logy/blood-fibril/blob/737063b/workflow/share.blood).
With Same tag active, Enter rejected the stale selection. Refresh stayed
in Notes. Reopening and choosing the replacement tag showed only the local
note, even though a sender key matched another local ID. This covers one
merge and rename, not a live device transfer or concurrent editing.

## Tour handoff to a vault folder · observed

At `55ecce1` with Blood 0.0.26, an isolated Linux Sway session appended
“Bring spare batteries.” to the antenna checklist and used **Review proposal…**
to preview and confirm a new file in a disposable `Vault/Proposals/` folder.
The 99 bytes read back matched the expected draft front matter and checklist
exactly. All four Inbox notes remained, and reopening the checklist returned
the same text without the front matter. This checks one local file handoff.
It does not test Obsidian itself, synchronization or promotion. See the
[desktop steps](docs/trials.md#browse-linked-drafts-and-review-a-proposal)
and [proposal tests](marrow/proposal_tests.blood).

Based on `1813c5d`, the [private Inbox trial](desktop/inbox_tests.blood)
also exercised one competing write in the first of five Sway rounds.
After the review window mapped, the test process created the target with
trailing spaces and CRLF. Confirmation and a repeated Y returned refusal
on close (exit 3). The outside bytes and CLI readback of note 1 including
history were unchanged. A separate review at a fresh path wrote the
expected Markdown. This samples a local collision, not power loss.

## Returning to a note · sampled

Based on `dcdbfc1`, Blood 0.0.26. The final serial workflow passed 189
uncached headless tests, lint and the optimized desktop build. Five
additional tests passed across two private Sway scenarios and three
Fibril integrations, including [Related](desktop/related_tests.blood).
Leaving a saved editor through Done
should select that same ID. The [filter regression](desktop/notes_tests.blood)
uses three notes and checks both a retained search and a changed title
that falls out of the search. The [palette](desktop/shared_tests.blood)
checks search, cancellation during composition and dispatch at 800 × 480.
The [editor controls](desktop/editor_action_tests.blood) distinguish new,
resumed and filed text. These checks establish behavior in the named
cases. No usability study has been run.

On private Sway with lavapipe, the first virtual keyboard assigned K
the physical slot for 1 after End. A disposable diagnostic build observed
Ctrl+1 and a tenth note. Assigning K first on a separate wtype keyboard
produced Ctrl+K. The optimized uninstrumented [backlink trial](desktop/inbox_tests.blood)
then opened Actions, searched for Linked from, paged, edited the referring
note and verified the exact bodies and IDs of all nine notes. No assertion
about physical keyboard removal or Blood #11641 follows from this run.

The [Sonar](desktop/sonar_tests.blood), [writing](desktop/writing_tests.blood)
and [phone picker](mobile/phone_tests.blood) scenarios used headless input.
Phone catalogue tests used Fibril `6144387` in memory. Build 4 on the
physical iPhone predates these features. See [performance](docs/performance.md)
for the 1,024-note indexing tradeoff and [edit recovery](docs/edit-recovery.md)
for conflict copy limits. No automatic cross-device sync or model-based
similarity is claimed.

## Hound desktop · sampled

The integrated `7e21307` build passed 220 uncached Linux headless tests,
checks, lint and the optimized desktop build. This does not verify input
from a physical keyboard.

On Linux, Marrow `0e23042` with Blood 0.0.30 and Hound `226ed5e` passed
11 focused tag and transfer checks and 22 of 25 isolated desktop tests.
The original executable reproduced all three failures. One launch lost
Δ and two keyboard removal checks failed to reopen the picker after
cancellation. Keep desktop rollout on hold. See the [isolated trials](docs/trials.md).

## Phone catalogue reuse · offline

On macOS with Blood 0.0.30, a native test opened a disposable catalogue
written by Fibril `eb8a709` with Hound tags `226ed5e`. The bytes, writer,
object and tag IDs stayed the same. Adding another tag kept the old IDs.
The [phone tests](mobile/phone_tests.blood) also check profile isolation
and refusal of damaged catalogues. The unsigned arm64 iOS build passed
on the phone branch before integration with the new draft journal. This
checks catalogue reuse only. Start with fresh disposable draft profiles.

## Inbox actions and mobile tools · sampled

At `82ffb0f` with the [batch boundary regressions](desktop/shared_boundary_tests.blood)
added, Blood 0.0.26 passed 168 uncached headless tests and two isolated
Fibril integrations. Both lookup batches must describe one catalogue
revision, and a jump must preserve the selected note ID. The test CLI
recorded 256 keys and one last key. Revisions 4 and 4 succeeded, while
4 and 6 rejected the entire snapshot. With real Fibril `5cc4d22` and
257 invented notes, Same tag excluded a similar tag name, followed the
ID across a reorder and refresh, respected the filter and refused jumps
after a body edit or archive. These checks use headless input. They do
not establish atomicity between separate stores or test live transport.

On the change based on `d855b36`, Blood 0.0.26 passed 167 uncached
headless tests and built desktop.main at `--opt 1`. The invariant for
these cases is that a displayed choice stays bound to its saved note.
An unrelated note must never be edited or exported in its place.

* [Title completion](desktop/completion_tests.blood) covers duplicate
  titles, composition and stale destinations. [Link navigation](desktop/browser_tests.blood)
  covers seven destinations and eight referring notes. One [private
  Sway trial](desktop/inbox_tests.blood) with binary `6694f98342f6`
  followed backlink seven to Route, completed Beacon with Tab and
  checked Route's exact two references, Pier, Beacon and the row count.
* [Daily notes](marrow/daily_tests.blood) reuse a local date after edits
  and backup. Two stale reads exercise duplicate prevention sequentially.
  [History](marrow/versions_tests.blood) restores an earlier revision
  as an edit. [Review](desktop/versions_tests.blood) requires distinct
  confirmation. Live process races and power loss remain untested here.
* [Shared tags](desktop/shared_tests.blood) used real Fibril CLI `5cc4d22`
  and headless input on Linux. Three saved notes, two registered, one
  shared tag. A link to Pier, title search and Same tag led to Radio.
  The exact export contained only source ID 2. Recipient ID 1 had no
  shared assignment in the same catalogue. A later revision blocked
  a stale jump. [File tests](marrow/visual_transfer_tests.blood) also
  cover local edits, changed bytes, conflicting receipts and replay.
  No transport, permission transfer or automatic merge was tested.
* [Mobile controls](mobile/tools_tests.blood) cover local tags, filters,
  stale edits, insertion and the thirteenth backlink with headless input.
  Device keyboard, real touch and shared Fibril tagging remain outside
  these tests.

These are examples under isolated profiles. Large catalogue latency,
exhaustive histories and general desktop readiness remain open.

Private test installations of `82ffb0f` on beefmarchy (`6694f98342f6`),
Strix (`091c8e2103a7`) and Mac build 11 (`6d38f601a2c2`) passed installed
help and disposable saved-note checks. Each retained a backup, one
launcher and unchanged Fibril files. Mac signing and registration passed.
Physical iPhone build 4 passed signing checks. Build 3 was still running
on the phone, so the update was staged only. No live sessions were closed.

## Incoming note links · sampled

The [visible Inbox](marrow/inbox.blood) is the only source for Linked
from. [Headless cases](desktop/browser_tests.blood) cover exact tokens,
duplicates, self-links, filtered and archived notes, references past the
six outgoing map slots, the first six referring notes and navigation in
Relay, Sonar and Press at 800 × 480. On the change based on `7842be6`
with Blood 0.0.26 and `--opt 1` (SHA-256 prefix `bd2e1616c8df`), one
[private Sway run](desktop/inbox_tests.blood) on beefmarchy followed
Pier back to Route and edited Route, leaving Pier and Beacon unchanged.
The scan reads current snapshot text when the panel is visible. Large
Inbox latency and physical device behavior remain unmeasured.

Private desktop installs of `cef5011` replaced `7842be6` with backups
on all three hosts. Each used Blood 0.0.26 with `--opt 1` and passed
installed CLI help and a disposable note readback. SHA-256 prefixes
identify the executables checked on each host.

| Host | SHA-256 prefix | Additional observations |
| --- | --- | --- |
| beefmarchy | `bd2e1616c8df` | Matched the private Sway binary above. Note 1 retained its tag and flag. Launcher and Fibril hashes matched. |
| Strix | `8ad833995993` | Inbox contained only ID 1. Libraries resolved. Single launcher, symlink, Fibril and configuration were unchanged. |
| Mac build 10 | `5c4fd02b0ce0` | Signature, single app registration, CLI symlink, UTF-8 bytes, badge and a second empty profile checked. The headless Linked from test passed. |

The installation checks opened no live GUI or existing note library.
They did not exercise the phone or establish general release readiness.

## Local save confirmation · sampled

On beefmarchy, Blood 0.0.26 built the change based on `6571442` with
`--opt 1` (SHA-256 prefix `e6ca323f1d8b`). A private Sway capture at
320 × 310 showed SAVED LOCALLY, the note title, the shared tag and the
Inbox result in order. [Layout tests](desktop/editor_action_tests.blood)
cover widths 320, 359, 360, 361, 400 and 760 at height 310.
One [paired run](desktop/tagging_tests.blood) passed with Fibril CLI
`e7c38516f310` and picker `30371c74ebb9`, including cancellation, stale
selection, retry and concurrent changes. A missing profile on reopen
produced the expected phase on stderr and empty stdout. This controlled
failure does not identify the cause of earlier intermittent I/O errors.

## Changes while the picker is open · observed

On beefmarchy with Blood 0.0.26, the [private Sway test](desktop/tagging_tests.blood)
on the change based on `27db7c6` ran once successfully with an optimized
Marrow build (`--opt 1`, SHA-256 prefix `1817304da1a4`), Fibril CLI
`49c45748a9ce` and installed picker `64ef98ef615f` (Fibril `875d239`,
identified by file change time and post-run hash). In separate profiles a second
writer edited or archived ID 1 after the picker mapped. In each case
Fibril returned one tag, kitchen/b, for the original account and key at
catalogue revision 5. Full local backups taken after the outside change
and after closing Marrow matched byte for byte. The old build reported
“Saved to Inbox” after the edit. Both new results directed the user to Notes.
The [return check](desktop/editor_batch.blood) is a snapshot. It cannot
exclude later changes or make the two stores atomic.

An earlier local run returned an unlocalized IoError. The installed
picker changed during that trial. Its phase and exact pairing are unknown.
The later instrumented edit assertion on the old Marrow build is separate.
On Strix the prior
`c86d73f` test with picker `3e3fb95035b3` failed under SCHED_IDLE with
an unlocalized IoError and passed at nice 15 with unchanged binaries and
timeouts. Neither failure establishes a cause. The new cases have only
been observed locally. Desktop rollout remains on hold.

## Changed notes before picker launch · sampled

On the desktop change based on `1064b84`, [dispatch](desktop/editor_batch.blood)
requires the [original submission](marrow/session.blood) in the same
account and Inbox at its submitted revision. Before the guard, editing
the note from another session produced the [test picker's](cli/tag_fixture.blood)
launch marker and failed the intended no-launch assertion.

With the guard, [five disposable profiles](desktop/membership_tests.blood)
covered another edit, an edit back to the same text, Trash, Archive and
an unchanged note. Only the unchanged target launched the fixture.
Open loaded the latest text for the edited ID and refused both moved
notes. The newer note stayed unchanged in every case. The
[pad check](marrow/session_tests.blood) includes existing history and
rejects a mismatched account or ID.

Blood 0.0.26 passed 145 uncached headless tests. On beefmarchy the
optimized build `b661ccd4b091` passed four private Sway tests covering
picker retry and reopen, missing Fibril, delayed membership and
composition with CLI `49c45748a9ce` and picker `756ede98130c` (SHA-256
prefixes). The stale-note cases used a process fixture. The local
snapshot does not exclude edits after the check or during picker use.

## Open the note after tagging · observed

On the desktop change based on `29b7039`, a tag retry must keep the
saved reference and **Open note** must use that Inbox ID even after a
new arrival. The [private picker trial](desktop/tagging_tests.blood)
cancelled, rejected a stale choice, then checked the exact tag ID and
unchanged draft bytes. In the single-submit case a second note arrived
before Ctrl+O. Only ID 1 changed from `tile samples` to `tile samples revised`.
ID 2 stayed `new arrival` after close. The repeated-submit case still
had one unchanged note. Both returned focus to Foot.

Blood 0.0.26 passed 144 uncached headless tests and eight private Sway
checks on beefmarchy, including delayed tag readback and composition.
The optimized staged binary had SHA-256 prefix `dca7bf8208d7`, with
installed Fibril CLI `dc9a3547e6ec` and picker `0d6c55538fc4`.
[Receipt controls](desktop/editor_action_tests.blood) ran headlessly
at 320, 400 and 760 × 310. Private Sway renders of the candidate were
inspected at 400 and 760 pixels wide. These checks do not establish
physical keyboard hotplug behavior, Mac focus or general rollout readiness.

## Desktop event batches · sampled

On the editor refactor based on `21cfed6`, the first submit in a single
[input batch](desktop/editor_batch.blood) fixes the text and picker choice.
The [regression](desktop/editor_action_tests.blood) submits `shoal` with
the optional picker, types `!` and tries another submit before syncing.
It checks one Inbox item containing `shoal`, a reopened Quick Capture
containing `shoal!` and no pending picker launch or receipt.

Blood 0.0.26 passed 143 uncached headless tests, checks, lints and the
optimized build. Six of seven private Sway checks passed on beefmarchy
without the optional [input method SDK](docs/trials.md#optional-input-method-sdk).
The input method stayed inactive. With the SDK mounted for a fresh
`--opt 1` build, all seven passed, covering window switching, shortcut,
Waybar, Inbox, conflict recovery, picker launch and composition. This
samples one synthetic input method and does not exhaust event orderings.

## Notes and writing spaces · sampled

On the Notes change based on `32d5192`, Blood 0.0.26, the invariant is
that a view change never submits text or silently chooses a different
note for an edit. [Editor actions](desktop/editor_action_tests.blood)
cover three layouts and three surfaces at 400 and 560 × 340, including
focus loss, composition and opening the saved ID after another arrival.
[Notes controls](desktop/notes_tests.blood) and [layout tests](desktop/browser_tests.blood)
exercise filter clearing, a seven-note page boundary, pending actions
and six links at 800 × 480. [Store tests](marrow/inbox_tests.blood)
check intersecting filters, refusal to reorder a subset and rejection
of a changed proposal source without creating the file.

The [workflow](workflow/main.blood) passed 142 uncached headless tests,
both workspace checks and lints and the optimized desktop build. Six
isolated Sway checks passed on beefmarchy with the staged executable.
They covered window switching, shortcut, Waybar, conflict recovery,
picker handoff and [five Inbox rounds](desktop/inbox_tests.blood).
In the first round, search selected note 3 and the test verified the
exact new Markdown after confirmation. An earlier timed dismissal
failed. A private diagnostic screenshot showed path input still in
progress. The final check waits for file creation before dismissal.
These checks do not establish a latency bound.

[Mobile tests](mobile/navigation_tests.blood) use headless touch events,
including paging and stale selection. The mobile Archive and Trash views
are previews. At that revision, search and filing were desktop-only.
Later [mobile tests](mobile/tools_tests.blood) exercise Inbox search,
tag filtering and flagged notes with simulated input. Neither headless
tests nor installation establish physical keyboard, touch or screen reader
behavior. The desktop hold below still applies.

Private installations of `ded2795` passed CLI help, graphics dependency
and single-launcher checks on beefmarchy, Strix and Mac. The Mac reported
build 5 and passed signature verification. On the physical iPhone,
build 3 was running during the check. Build 4 was signed and staged
separately to avoid interrupting that session. No live UI was exercised.

## One Marrow application · sampled

On the desktop change after `145ed63`, Blood 0.0.26 passed 134 uncached
headless tests and both lint checks. Private Sway screenshots of Relay
Capture and Sonar Inbox with one invented note showed the internal app
ID in both title bars before the change and Marrow afterwards. The
[owner trial](desktop/launcher_tests.blood) checked the title alongside
the unchanged application ID. It and the [Inbox edit trial](desktop/inbox_tests.blood)
passed on the final optimized Linux build. The [shortcut tests](desktop/browser_tests.blood)
cover zero, one and two links and returning after following a link.
The screenshot comparison covers one palette and one window size per view.

At `2def323` with Blood 0.0.26, the [workflow](workflow/main.blood)
passed 133 uncached headless tests and both workspace lint checks.
Six isolated Sway checks passed on beefmarchy against the installed
optimized executable with adjacent libraries and the renamed `fibril`.
The [owner check](desktop/launcher_tests.blood) exercised switching
between separate Scratchpad and Capture text and returning to Inbox.
The other checks covered a private shortcut, Waybar, Inbox navigation,
save conflict and a [Fibril picker handoff](desktop/tagging_tests.blood).
An accepted request does not prove the compositor raised the window.
The [iPhone navigation test](mobile/navigation_tests.blood) exercises a
memory filesystem and simulated events. It does not establish physical
keyboard behavior or lift the Linux keyboard disconnect hold.

The same revision was installed for private testing on beefmarchy,
Strix, Mac and a physical iPhone. After cleanup each Linux host had
one Marrow desktop entry with no separate task actions. LaunchServices
and Spotlight each listed only Marrow.app on Mac. The physical iPhone
listed only Marrow build 3. These are registration checks, not visual
checks of launcher caches. Each desktop command points to its application's executable.
CLI and badge checks used disposable profiles on each desktop.
Strix passed the [editor workflow](workflow/main.blood). Mac passed
Fibril registration and readback plus both Catalogue launch routes
under a disposable home. The signed Mac app and the in-place iPhone
install both reported build 3. The phone retained the isolated bundle
identifier. No live desktop or phone interaction was tested during
installation. These checks do not establish general release readiness.

## Launcher artwork · sampled

On the icon change after `f0687ed`, Blood 0.0.26, Omarchy rendered
[five templates](icons/README.md) for 24 installed palettes. All 120
outputs matched their substituted templates. The lowest foreground,
accent and outline contrast ratios against the tile were 6.66, 3.14 and
3.12 respectively, rounded to two decimals. These are color comparisons,
excluding antialiasing and the surrounding launcher. The private
[Waybar test](desktop/bar_tests.blood) passed once with the new badge and
the installed test editor on beefmarchy. This does not establish cache
refresh in a running launcher or appearance on an Apple home screen.

At `ae76521` both Linux test installations received the templates and
badge. Desktop entry validation covered four launchers on beefmarchy and
three on Strix, which had no separate Tag entry. Strix returned `/// 0`,
`/// 0 ▪` and `/// 1` for empty, unfinished and submitted test data.
Both Mac test launchers passed strict signature verification with distinct
icons at ten sizes and scales each. The device build included the compiled
AppIcon catalog and preserved the scene manifest. After an in-place update
on the physical iPhone, devicectl reported build 2 of the isolated app.
These installation checks did not launch the apps or inspect live drafts.

## Test installations · observed

At `99f05f6`, Blood 0.0.26, both Linux hosts passed 128 uncached
headless tests. Each installed build passed five private [Inbox
rounds](desktop/inbox_tests.blood) and the [Waybar trial](desktop/bar_tests.blood).
The editor, launcher and badge all needed the private renderer library.
The Mac passed 122 applicable tests and skipped six Linux-only tests.
Its installed command line programs exchanged an invented draft in
a disposable profile. The Mac desktop window was not exercised.

On one physical iPhone, the [device build](workflow/simulator.blood)
passed signature and entitlement checks. The installed bundle used
`io.github.phren0logy.MarrowLab.isolated`. A background launch through
devicectl left the same process present after 77 seconds. This checks
startup only. No foreground activation, touch, typing or save was
tested on the phone.

## Installation candidate · sampled

On beefmarchy, Linux x86-64, Blood 0.0.26 `9278c48e`, base `43ed8cd`:

* The [new-file publisher](marrow/proposal.blood) now takes a nonblocking
  directory lock through readback. In the [process drill](marrow/proposal_tests.blood)
  a child held the directory while staging. A case variant was refused
  without another file. After SIGKILL the original review succeeded.
  This requires a stable local directory and cooperating writers. It
  does not protect against outside programs, other replicas or edits.
* A [simulated disk quota](marrow/store_tests.blood) returned Full
  during submission. The reopened journal and raw database bytes matched
  the original. Two identical retries produced one draft and one receipt.
  No physical power failure was simulated.
* [Appearance tests](desktop/appearance_tests.blood) covered a missing
  and partial palette between views and recovery across all layouts.
  With the four `--opt 1` binaries, private Sway passed the [Waybar
  theme swap](desktop/bar_tests.blood) and five [Inbox rounds](desktop/inbox_tests.blood).
  The first tray invocation lacked the bundle setting and failed before
  starting the seat. Neither test establishes keyboard loss handling.
* [Packaging tests](workflow/simulator_tests.blood) check device and
  simulator SDK, architecture, entry and signing separation. They
  cannot establish launch on a phone.

On a Mac at `43ed8cd`, a separate Blood harness on an isolated iOS
27.3 simulator opened the original stash. After profile replacement,
simulator shutdown killed the holder. On reboot a new process opened
the replacement with Press restored and the parked stash intact.
Wrong expected text and missing isolation failed. This exercised the
adapter without UIKit or a write in progress.

## Unpinned workspaces · observed

On 2026-12-29 the root and platform workspaces both selected the
installed default Blood 0.0.26 (`9278c48e`) on Linux without an override.
The release skill and license matched. Frozen fetch verified all 13
root dependencies with no lock change. The platform entry has no package
dependencies or lock, so frozen fetch there reports a missing lock.
Both workspaces passed checks and lint, 122 uncached headless tests
passed and the CLI built. Oath replayed the page certificate with its
own BIR 32 compiler. The installed compiler version report does not
expose BIR, so its BIR version was not independently confirmed.

## Inbox page length · proved

On 2026-12-30 at `1583599` on Linux x86-64, Blood Oath 0.7.5 with
embedded Blood 0.0.27 (`635fdfc`, BIR 33) proved and replayed
[page_rows](desktop/page_index.blood) blob `1d3f75c`. For every unsigned
64-bit count of remaining rows, the result is at most six, at most the
remaining count and equal to one of those bounds. All 2^64 inputs were
admitted with no added axioms. The embedded revision matches the
[release source and its BIR wire version](https://github.com/anomalyco/blood/blob/635fdfc3b31d20361847ba01d5da6d3fd8193937/compiler/bir/bir.blood).
Oath used compiler image `9c5f3ea9` and model `oath-bir-v4`. Installed
Blood reports `b574eb11` and does not report BIR. The proof covers
Oath's intermediate code only. It establishes neither compiler
equivalence nor native behavior, draft persistence or revision checks.
[Compact Inbox and editor context](desktop/inbox.blood) and
[wide Relay](desktop/map.blood) share this cap before adding the start
offset. The certificate covers only the cap. The two-input reverse index
exceeded the verifier's 64 input bits. [Tests](desktop/browser_tests.blood)
cover page boundaries including the final partial page at u64 maximum.

From the repository root with a fresh private directory in `out`, use
the release's bundled standard library.

```sh
unset BLOOD_STD_STORE
export PATH="$HOME/.local/share/blood-oath-0.7.5/bin:$PATH"
blood-oath --version --json
blood-oath prove desktop/page_index.blood desktop.page_rows --out "$out/page.ocp"
blood-oath replay desktop/page_index.blood desktop.page_rows "$out/page.ocp"
```

For the negative control, copy the file to `$out/wrong.blood` and
change only the final return value from 6 to 7. Use that copy for both
commands and `$out/wrong.ocv` for evidence. Both exited 1 with
`ensures_violation` at `n <= 6` for 18446744073709551614. Replaying
the original certificate against the changed source exited 2 because
the reconstructed subject differed. Unknown
results, compiler errors and timeouts do not count as refutations.

During the earlier Blood 0.0.26 run the Linux workflow passed 122 uncached tests. The private Sway trial
failed in the fifth round during concurrent arrival while that workflow
ran. This phase covers mapping the window, opening the pad and submitting
it. The failing step is unknown. A serial rerun passed all five rounds.
Concurrent reliability remains inconclusive.

## Inbox arrival and selection · sampled

On Linux x86-64 (beefmarchy, Codex), Blood 0.0.26 `9278c48e`, base
`bcfc26b`, the [private Sway trial](desktop/inbox_tests.blood) passed
five serial rounds with separate diagnostics for mapping, opening the
Scratchpad, submitting it and checking the saved ID. Timing and retries
were unchanged. The earlier failure preceded the first move key. Its
diagnostic cannot distinguish a mapping delay from a pad or ID failure.

The [MemFs regression](desktop/browser_tests.blood) starts two views
on draft 7. A move using the order from before draft 8 arrived must
leave all eight positions intact. Explicit refresh and an automatic
refresh after arrival must both keep draft 7 selected. Moving it down
in the automatically refreshed view must reopen as 8, 6, 7, 5, 4, 3,
2, 1. These two schedules do not test host contention.

## Matching picker and Press review · sampled on Linux

On beefmarchy, Codex built Marrow `33a32d8` and Fibril `818c8a3` with
Blood 0.0.26 and `--opt 1` in separate clean clones. In headless Sway
the [joint trial](desktop/tagging_tests.blood) (test blob `43c237e`)
ran once with single keys and once with repeated submit, retry and
confirmation. Escape left the registered draft untagged at revision 4.
A rename while the picker was open left it untagged at revision 5.
Explicit retry attached only the previously resolved kitchen/b ID at
revision 6. The path lookup agreed, draft 1 read back unchanged, the
Inbox held only ID 1 and Foot regained focus. No keyboard replacement,
missing leave, physical input or rollout was tested.

| Program | SHA-256 |
| --- | --- |
| Marrow CLI | `17146487c85cd775e74afb4bb9834cd42ecb6b052c3e4c9190c4298c6976f77a` |
| Marrow desktop | `93b8c1b3b6458f363a69dfa6d6026d3482a186a0de93423a06994c28defe1234` |
| Fibril CLI | `067f74b8d97e59f70155d7774006f88bca3adc1ecd9cdd62381e79dbd18cf833` |
| Fibril picker | `c809635302576ce901dc40b8e0408c012d3d288f16c559cf86fb406910a865c7` |

The [private Inbox trial](desktop/inbox_tests.blood) passed five rounds
with development builds on the same base. Round one cancelled an append
to draft 7, pressed Y, selected draft 6 and confirmed twice. Only draft
6 of those two changed, with one insertion and the original stash intact.
Sway could not start swaybg in either trial.

## Mobile resume · observed with simulated storage

On the same Linux host and compiler, [mobile tests](mobile/line_tests.blood)
blob `7443ffa` use synthetic touches at 360 × 420. Replacing a profile
after Keep exposed the replacement stash before the fix. After the fix
both Keep and Send refused a different account, retained the prior text
and revision, and resumed after restoration. The test assumes distinct
account tokens and covers one running session, not a process restart.

## Mobile cold launch · observed on Linux

On Linux x86-64 with Blood 0.0.26, base `4d0696d`, the
[restart test](mobile/restart_tests.blood) launched the [reader](mobile/restart.blood)
in three processes under one disposable HOME. Without the isolation flag
opening failed. With it, two launches restored Press from the same layout
byte. Between them the test parked the original profile and created a new
one. Each launch read its current container's exact UTF-8 stash. Both
stashes survived. The layout snapshot carries no account binding across
launches. This covers normal exits only, without UIKit or a device.

## Desktop layouts and append review · observed

Linux x86-64, Blood 0.0.26, base `8afe5c4`, [layout](desktop/map.blood)
blob `3569a6c` and [Inbox](marrow/inbox.blood) blob `df2ef75`. A disposable
Blood fixture captured Relay, Sonar and Press at 920 × 520 and Quick
Capture at 560 × 340 in private headless Sway with the development build.
Seven invented drafts included a flagged note with two tags and four
links. After P, Y, Y and Escape, reopening found one 40-byte insertion,
unchanged tags and flag, seven drafts and the original 38-byte capture.
The [Inbox seat trial](desktop/inbox_tests.blood) passed five rounds
including filing, editing, focus, clipboard and whitespace refusal.
Sway lacked swaybg. These are sampled Linux results with virtual input.

The [browser tests](desktop/browser_tests.blood) check cancellation,
empty capture, competing source and destination edits, duplicate confirmation
and exact UTF-8 readback on MemFs. The owner rechecks both versions under
the writer lease and writes an ordinary draft edit. Another deliberate
preview can append again. No guarantee covers unreported keyboard loss,
queued confirmation before repaint or physical durability. The
[palette tests](desktop/appearance_tests.blood) include a missing theme
at startup and a directory swap under a disposable home.

## Mobile editing and packaging · simulated

On the same base and compiler, [line editing](mobile/line_tests.blood)
uses synthetic touches on a 360 × 420 surface, earlier rows, mixed LF
and CRLF, composition and Unicode readback. The [packaging tests](workflow/simulator_tests.blood)
check command arguments and cleanup after simulated signature rejection.
This Linux checkpoint did not exercise Xcode, UIKit or a physical device.

## Private bar and live palette · observed

On Linux x86-64, Blood 0.0.26, base `12437a8`, [appearance](desktop/appearance.blood)
blob `c49c32a`, the desktop workflow staged four O1 binaries in a new
private directory. A failed editor build in an earlier attempt removed
its incomplete directory. The successful build used private mounts for
wgpu and Mesa. The [Waybar trial](desktop/bar_tests.blood) ran on a
1280 × 720 headless Sway output with a private session bus and invented
Omarchy colors. Foreground click commands left stale green pixels even
when the badge reported active. With redirected background clicks, the
test observed idle, unfinished and idle colors, two exact paper colors
in the same Press editor, and a right-click Inbox edit of the single
Unicode draft after submission. Sway reported missing swaybg and the
private bus had no desktop portal. This tests Waybar 0.15.0, not the
Omarchy shell, physical input or a live desktop.

The [contrast checks](desktop/appearance_tests.blood) cover six headless
Inbox scenes across all layouts and two low-contrast palettes. The
reader keeps the prior palette when it cannot meet the text threshold.
Arbitrary themes, all controls and physical monitor contrast remain open.

## Proposal exchange · proved within the model

Starting after staging a reviewed draft in a trusted directory, a stopped
exchange must retain both versions. An identical retry must preserve an
outside replacement and all earlier siblings. Blood 0.0.26 on Linux,
[model and conformance test](marrow/exchange_protocol_tests.blood)
blob `ad3afe6`, exhausted 20 states and 45 transitions. Seven first
attempts cover interruption before and after exchange, uninterrupted
execution with and without an outside writer, and interruption after
rollback. Each resulting state allows a further outside save or retry.
The real code on MemFs matched destination bytes, sorted sibling contents
and exit status. The model excludes staging, filenames, file identity,
open handles, directory races, metadata and physical durability.

## Inbox cost · sampled

On Linux x86-64 with Blood 0.0.26, base `0c9dd22` and [benchmark](marrow/inbox_bench.blood)
blob `11a9df7`, run `blood bench marrow/inbox_bench.blood --samples 5 --min-ms 100 --warmup-ms 100`.
The in-memory journal has 1,000 drafts, 100 Unicode matches and one
unfinished capture. Median and p95 were 1.796 and 1.830 ms to load,
10.92 and 13.15 µs to search loaded data, and 1.749 and 1.770 ms to
read badge state. Peak process RSS was 9.9, 9.8 and 9.9 MiB respectively.
These figures exclude disk, process startup and bar rendering. Allocation
and retained data were not measured. Clang 23.1.5 warned about loop
vectorization at the benchmark's O3 setting.

## Private iPhone simulator · observed

At `874f59c`, the Mac installer reported five passing headless
[review tests](mobile/review_tests.blood) with Blood 0.0.29. A separate
iOS 27.3 simulator harness passed twice with memory-backed and real
disposable files. The [import flow](mobile/text_file.blood) refused
524,160 quotation marks and 1,048,576 ASCII letters before review.
Replacing the input with `Shorter Δ` allowed the import and preserved
unfinished Capture.

The stock simulator executable exited 78 without isolation and remained
alive for at least 41 seconds with isolation. These checks did not exercise
UIKit input. The installer verified the offline signature of device build
6 and the signed build 4 rollback, retained both and removed disposable
outputs. No physical device was contacted during this verification.

Claude Opus on the linked MacBook Pro tested a fresh `33a32d8` clone
with Blood 0.0.26 `26b18274`, Xcode 27.3 (27C47), iPhone 17 and iOS
27.3 (24C64) in a private simulator set. The workflow packaged and
verified the ad hoc signature. Without isolation the shipped executable
(`e02ad3f6…`) exited 78 under direct execution, creating no profile and
leaving an existing journal unchanged. With isolation it launched.
The workspace passed 115 uncached tests with five Linux-only skips.

A scratch Blood entry (`564e0222…`) drove the controller touch handler
and UITextField with the original mobile archive. Earlier-line editing,
line insertion and marked text yielded four lines checked by CLI.
The shipped app reopened that note with an unchanged journal digest.
This did not exercise Keep, Send, physical input, real IME, landscape,
Sonar, Press or the later profile replacement guard.

In instrumented normal-speed recordings the keyboard scaled the surface.
One trial of UIViewContentModeTopLeft avoided stretching but temporarily
covered controls during dismissal. Layer gravity alone moved the header.
Neither experiment changed the pinned controller. The tester used Perl
for scratch driver edits and ffmpeg for frame extraction outside the
Blood-only workflow. Treat these observations as exploratory.

Passing one `BLOOD_DB` to both workspaces failed on the Mac. Leaving it
unset worked. The [Linux regression](workflow/simulator_tests.blood)
checks that only the nested build drops the root override. The revised
workflow has not been rerun on the Mac.

## iOS simulator startup · observed

The [scene entry](platform/iosapp/app.blood) with SHA-256 starting
`b06cce3f7338` and the 435fa80 capture archive ran on one disposable
iPhone 17 simulator, iOS 27.3 (24C64), Blood 0.0.26. With no isolation
flag the process exited without creating a profile. With the flag the
first window rendered and the app created a 12,288-byte journal. Both
a refused launch and a subsequent authorized restart left its digest
unchanged. This checks an empty journal. The unsigned device executable
linked but was not run. No physical input, signing for distribution or
device durability claim follows.

The first screen showed button labels in the upper left. In a fresh
simulator on the same platform with [capture](mobile/lib.blood) blob
`41d8f26`, all three portrait layouts showed centered labels and an
unchanged journal. The trial preloaded Sonar and Press using a one-byte
snapshot. It did not tap the control or observe snapshot creation.
[Headless tests](mobile/surface_tests.blood) at 360 × 420 and 740 × 145
checked focus, marked input, rotation during Send and one Unicode save.
Simulator keyboard motion, touch and landscape input remain unverified.

## iOS controller link · observed at 435fa80

The [Blood adapter](mobile/ios.blood) and stock Blood 0.0.26 UIKit
controller and Metal renderer linked successfully as libraries in two
clean Mac checkouts. Each frozen fetch verified 13 dependencies.
Xcode 27.3, minimum iOS 17.4, all archive objects included. Both targets
exported nine functions and the controller class with no unresolved
symbols. Archive SHA-256 digests were

* `ios-sim-arm64` · `1749db520fd7eb7d99405dfa18ce651557499d6918a61a6a03828095552d3e70`
* `ios-arm64` · `c0ba5f237422c15419e36ae7802a7ecc3f6f396f08964dea3b696ea967d77c29`

Linux passed the workflow with 111 uncached tests, lint, CLI build and
the same Clang warning. The shared mobile library also built. The
[line input test](mobile/surface_tests.blood) checked whole-line
replacement, marked text, Return, Unicode readback and reopening after
submission. It used synthetic events. The controller needs an app entry,
a writable snapshot URL and an isolated launch environment. There was
no simulator or device launch. At that revision completed lines were read-only and the
controller rejects multiline paste.

## Linked drafts, review, tray and mobile · observed at 9254222

Linux x86-64 with pinned Blood 0.0.26 passed 110 uncached headless
tests, lint and the CLI build. Clang 23.1.5 warned about vectorization
at O2 and O3. Frozen fetch verified 13 packages. The
[wide browser](desktop/browser_tests.blood) checked a 920 × 520 split,
exact UTF-8 preview bytes and local links after reorder. The
[editor](desktop/caret_tests.blood) checked selection through split and
full-width layouts. [Publication tests](marrow/review.blood) checked
exact output, an outside edit and a stale review.

Two separate development-build trials passed on private headless Sway
with privately mounted wgpu and Mesa. The [Inbox trial](desktop/inbox_tests.blood)
ran five rounds and confirmed one new Markdown proposal with exact
readback. The [launcher trial](desktop/seat_tests.blood) exercised
resident reveal and one save. Sway reported missing swaybg.
The [tray command](desktop/tray_tests.blood) built and its JSON matched
the expected count and marker. No actual bar click or refresh was tested.

The [mobile tests](mobile/surface_tests.blood) routed synthetic touch
events at 360 × 420, exercised composition, stale revisions, retry,
save and reopen, and checked a real temporary profile through the
exported session handle. The Linux shared library built. Linux static
archiving refused desktop UI linker flags. No mobile keyboard, app
bundle, signing, installation or device execution was tested.

## Desktop layouts and Omarchy colors · observed on Linux

Blood 0.0.26 on x86-64, based on db0ee5c. The
[appearance tests](desktop/appearance_tests.blood) check per-task and
shared choices, refusal to overwrite malformed settings, a directory
swap with an absent intermediate path, and a 560 × 340 headless editor
with a selected UTF-8 range and active preedit. The palette test uses
synthetic timestamps and disposable files. It does not time a live
Omarchy switch or establish contrast for arbitrary palettes.

The [private Sway Inbox trial](desktop/inbox_tests.blood) passed five
rounds with freshly built development binaries and privately mounted
wgpu and Mesa. Each round cycled the browser and saved editor separately,
checked exact draft history, applied Sonar to all tasks from Quick
Capture and checked persisted choices and retained text. Sway reported
missing swaybg. No live desktop, mobile host, tray integration, macOS
shortcuts or external picker theme changes were tested here.

## Folder navigation and writing focus · observed at 3d97187

Linux x86-64, stock Blood 0.0.26. The workflow passed 99 uncached
headless tests, lint and the CLI build. Clang 23.1.5 emitted its warning
about vectorization at O2 and O3. No installed editor or profile changed.

The [browser tests](desktop/browser_tests.blood) check the 560 × 340
layout at 0, 1, 6, 7 and 13 rows. They check stale revision refusal,
cancellation, modified confirmation, filing the last row on page two,
read-only Archive and explicit restore. [Writing focus](desktop/caret_tests.blood)
checks the larger field and caret, selection, preedit, unchanged document
revision and recovery controls. [Shortcut tests](desktop/document.blood)
check status-dependent hints for three surfaces, including oversize edits.

Three uncached private Sway tests passed serially with development builds,
an isolated display, software rendering and the input method SDK. The
[Inbox test](desktop/inbox_tests.blood) ran five disposable profiles.
Each checked immediate Unicode input after opening a draft, concurrent
arrival, reorder, cancellation, Trash, Archive, both restores, exact
history readback, clipboard editing after Ctrl+J and blank refusal.
The [conflict test](desktop/recovery_tests.blood) retained the winning
stash and copied the losing buffer to a new pad. The [input method
trial](desktop/ime_tests.blood) exercised cancellation and Unicode commit.
Sway reported a missing wallpaper helper. No visual inspection, macOS
window test, hardware keyboard replacement or physical power cut was
performed. Cancellation on blur depends on the host reporting the event.
The keyboard loss hold below still applies.

## Delayed snapshots and restore faults · Linux x86-64, Blood 0.0.26

**Proved within the model.** At source tree
`19f762a8bdfa59af1e95071b83f9da3eb6b9c5a0`, a duplicate delivery
must preserve local changes and must never restore a trashed copy.
The [delivery model](marrow/import_protocol_tests.blood) assumes one
sender, one receiver, one source ID and two immutable revisions. It
exhausted 41 states and 287 edges. Either revision may arrive repeatedly,
each local copy may be edited once and trashed, and the journal may replay.
Conformance checks the actual owner and replay. This excludes authentication,
multi-item transactions, transport and automatic synchronization.

**Observed at adfa2af.** [Three temporary profiles](cli/offline_tests.blood)
exercised separate approvals, a wrong recipient, reversed arrival, concurrent
edits, duplicate delivery, Trash and receipt lookup. An older copy appeared
first in Inbox. Its source revision remained identifiable. The [SimFs
disk quota](marrow/backup_fault_tests.blood) left a zero-byte database
after restore failed. Retry refused that directory. The backup was unchanged
and another directory recovered the capture. This was simulated exhaustion,
without process termination or power loss.

**Build checks.** With `BLOOD_CC` pointing to a nonexistent executable,
offline checking and eight [owner tests](marrow/owner_tests.blood) on the
VM passed. The native CLI build refused even at `--opt 0`. The VM Inbox
proof exceeded the step budget and was inconclusive. The built CLI ran
`init` and `library` in a fresh directory with an empty environment
apart from an unusable PATH. This does not test a standalone desktop install.

## Local library and writing · be51446

Linux x86-64, Blood 0.0.26, invented profiles on stable private paths.
The workflow passed 93 uncached headless tests, lint and the CLI build.
Clang 23.1.5 warned about optimization at O2 and O3. A fresh checkout
verified 13 frozen dependencies. The installed builds below are unchanged.

**Proved within the model.** Filing must preserve content, history and
submission receipts, and only a matching order and revision can move a row.
The [ordering model](marrow/order_protocol_tests.blood) exhausted 112
states and 7,056 edges with two submissions, one possible edit per ID,
order inputs 2 through 4, both move directions, Archive, Trash, return
and replay. Conformance checks the journal transitions, excluding SQLite,
concurrent processes and larger histories.

**Observed.** [Filing and return](marrow/library_tests.blood) covered a
backup round trip with an active pad and unfinished capture. A [real
transfer](cli/transfer_tests.blood) refused redelivery while filed and
kept the local edit through return. [Backup tests](marrow/backup_tests.blood)
reopened six commands on disk under a new identity and refused damaged
or impossible journals in memory. The 64 MiB limit is a policy bound.
No maximum backup, interrupted restore or physical power cut was exercised.

[Search](marrow/search_tests.blood) checked ten filter combinations.
[Quick Open](marrow/quick_open_tests.blood) and [Markdown](marrow/markdown_tests.blood)
checked selected output and refusals without a browser. [Passage edits](marrow/passage_tests.blood)
checked both directions, changed approvals, stale retries, history and the
encoded note limit. One uncached [private Sway Inbox test](desktop/inbox_tests.blood)
passed during integration. Sway lacked its background helper. These CLI
features have no new graphical controls. Keyboard loss remains open.

## Stock test installations · observed on 2026-12-29

The desktop and its private Marrow CLI must agree on the journal. A
missing private CLI must stop launch. Use a fresh profile for this pair.
Keep prior profiles separate even on rollback. The installed global CLI
predates the [Arrange command](marrow/inbox.blood). No migration ran.

Marrow acb7d3e and Fibril main 259b87a used stock Blood 0.0.26 with
`--opt 1`. These are isolated test builds for invented data only.
The [keyboard issue](https://github.com/anomalyco/blood/issues/11641)
still blocks rollout. Neither the private host patch nor the experimental
search branch was installed.

**beefmarchy, Linux x86-64.** SHA-256 prefixes were `7acc50be` for the
editor, `ac84f564` for the picker, `47219928` for the private Marrow
CLI and `e55e094f` for the local Blood launcher. The launcher runs
`status` by absolute path before opening the editor. Removing that CLI
in staging returned 4. Global CLI hashes matched their prior manifests.
The three menu entries and guide point at the new Marrow profile.

Staged, installed and reinstalled paths each passed a private Sway
[Inbox trial](desktop/inbox_tests.blood) through the launcher and the
single [picker trial](desktop/tagging_tests.blood) with the existing
Fibril CLI. The private harness used one profile for ordering, stopped
after move and removal, and logged the CLI journal readback
`[1,2,3,4,7,6,8]`. Cancellation and stale selection allowed tagging
retry without resubmission. Restoring the previous desktop directory,
menu entries, guide and manifests passed byte checks and a picker smoke.
The private archive holds the prior set, driver changes and logs.
No live menu input, hotplug or stress trial ran.

**Strix, reported by the host owner.** SHA-256 prefixes were `b68eea1e`
for Marrow, `5393c4f2` for the picker, `043cf6f4` and `2bd92702`
for their private CLIs and `0238e411` for the launcher. Three menu
entries select fresh stores. The missing private CLI returned 4.
The installed launcher passed the private Sway Inbox ordering check.
The first staged picker check routed Foot's profile-free stdin control
through the launcher and failed. Only that control used the raw editor
in the corrected harness. Cancellation and stale retry then passed
through the staged launcher. The CLI editor trial and matched backup,
rollback and reinstall checks passed. No live GUI or stress trial ran.

**Mac, macOS 27.4 arm64, reported by the host owner.** SHA-256 prefixes
were `0b26b418` for Marrow, `d92e6e99` for the picker, `b9c653f0`
and `4682b660` for the respective private CLIs, `d1995509` for transfer
and `245af50f` for the launcher. The three icons use a separate directory
with fresh stores. The earlier terminal command retains its own binaries
and profiles. Install, rollback and reinstall matched recorded hashes.
In a disposable home the installed launcher refused an altered review,
then [imported](docs/transfer.md) one approved note with exact readback.
All six actions stopped with exit 3 when the private CLI was absent.
The global Marrow CLI refused the new journal. Marrow passed 78 headless
tests with three Linux-only skips. Fibril passed 139 and the matched CLI
editor trial passed. Capture and Scratchpad path checks used a stand-in.
No real windows, catalogue icon, desktop handoff, Arrange via UI, AppKit
focus, typing or composition were exercised for this pair.

## Patched keyboard loss with the real caller · observed privately

The invariant is that losing the keyboard disarms the picker before
another confirmation. Linux x86-64, Blood 0.0.26, Marrow eee7ad1 and
Fibril ad04e85, default offline builds with Clang 23.1.5 (vectorization
warning). Disposable locks used private host fe4cb85 with the
[unreleased focus patch](https://github.com/anomalyco/blood/issues/11641#issuecomment-8184524988).
The public pin is unchanged. A private Blood server drove two Wayland
connections. [Marrow](desktop/tagging.blood) spawned the real picker.

* Without loss, Ctrl+K, `afé/Δ`, Down and Ctrl+Enter saved only the
  expected suffix ID at revision 5. Driver f09684c6 exited 101 after
  Escape because it stopped answering display sync during teardown.
  Clean control shutdown remains inconclusive.
* Driver 085414f9 serviced teardown and ran only the remaining two cases.
  After Ctrl+K it withdrew the keyboard once without leave and once
  after leave, restored it, sent enter and deliberately omitted the
  initial c. The same suffix and confirmation left catalogue bytes and
  draft unchanged, no assignment at revision 4. The picker answered
  pings 75 and 76. Fresh Ctrl+K, `café/Δ`, Down and Ctrl+Enter yielded
  exactly the pre-resolved tag ID at revision 5 in each case. Each
  profile retained one unchanged `caf` draft. Marrow received one leave
  and one re-entry per case and exited cleanly on Escape. Driver exit 0.

The private archive retains separate sources, logs, SHA-256 manifests
and lock diffs. No stock two-client trial, physical hotplug, observed
first-key loss, real compositor, internal focus counts or Mac coverage.
Marrow's socket was idle during picker interaction. No claim of parent
responsiveness or release readiness follows.

## Integrated disposable profiles · observed and sampled

Linux x86-64, Blood 0.0.26, source af52b94. Assume stable private paths,
cooperating writers, invented data and fresh profiles.

**Proved within the model.** At 1d7d27a the [Inbox proof](marrow/order_protocol_tests.blood)
exhausts 48 states and 1,872 edges. Two submitted rows each permit one
revision-zero edit. Moves and removals use revisions 0 or 1 and order
tokens 2 through 4. Conformance checks response, ordering, retained
history and receipts, including JSON replay from each shortest prefix.
SQLite, larger histories, polling and other protocols fall outside this bound.

* [Storage exhaustion](marrow/exhaustion_tests.blood) exercises SQLite
  under SimFs quotas with seeds 17 and 23. Failed saves preserve the
  capture and replay yields one row. No physical power cut was tested.
* [Inbox](desktop/inbox_tests.blood) checks selection by ID through a new
  arrival, reorder and confirmed removal. One integrated run at 47ca139
  failed without phase details. The diagnostic rerun and five fresh
  profiles passed with a development editor and optimized CLI. The
  next combined run at 599a2b5 failed in round zero during whitespace
  refusal, after ordering checks. Waiting for the resident focus signal
  and reading every 100 ms instead of 10 ms passed five profiles and all
  four selected seat tests, with the same one-second autosave bound.
  Focus timing and reader contention remain possible causes. No evidence
  distinguishes them. [Conflict rescue](marrow/session.blood)
  needs a free pad. No measured polling cost or real rescue chord trial.
  [Caret](desktop/caret.blood) tests cover layout, not a candidate popup.
* [Private launcher](desktop/seat_tests.blood) uses a real isolated Sway
  shortcut, hides and reveals the editor and saves one `pond Δ` draft.
  [Process checks](desktop/launcher_tests.blood) use a fake resident for
  competing launches. Controller death can leave a visible child.
* [Profile transfer](marrow/transfer_tests.blood) preserves capture state
  and checks original identity on replay. At 965c359 one local Circulation
  release matched 521 bytes, SHA-256
  `e4516b3e56010b4b753890e5269e6ac3adc8d17779c21dae795f2da28e1d9972`.
  Preview succeeded with unchanged target status. No import of that packet.
* [Proposal exchange](docs/proposal-edits.md) retains the old inode.
  [CLI regression](marrow/proposal_edit_cli_tests.blood) recovered an
  append through a handle opened before replacement. One sample stopped
  25 of 40 processes and found the replacement in 24 rounds before retry.
  This cannot guarantee recovery for arbitrary simultaneous writers.

## Editor shortcuts during recovery · observed

When a save fails, the editor must keep the visible text and stop
advertising disabled send and close actions. On Blood 0.0.26 the
[shortcut test](desktop/document.blood) passed on Linux x86-64 and
macOS arm64 with document blob `02a1d3b`, main `60374f2` and Inbox
`18883bd`. In a headless scene it read the normal and copy hints for
Quick Capture, Scratchpad and a saved draft. It checked that failed
saves ignore submit and Escape, accept the retry gesture and retain
the text. Before the change the Linux assertion saw the send hint
instead of the copy hint.

The [private Sway conflict trial](desktop/recovery_tests.blood) also
preserved the winning stash and copied the other text into a fresh pad.
The [Inbox trial](desktop/inbox_tests.blood) crossed a page boundary
and edited only the selected draft. Both ran once on private Linux seats.
The Mac check did not exercise a real clipboard, inspect status lines
or open an Inbox window.

## Mac offscreen capture and tagging · observed once

Cancelling a selection or submitting it against a stale catalogue must
leave the draft saved and untagged. A fresh selection must attach only
the displayed tag ID to the same draft.

On 2026-12-29, disposable builds of Marrow `a507205` and Fibril
`0d8de63` ran on arm64 macOS 27.4 (26D5036l), Blood 0.0.26. The
[editor](desktop/main.blood) and picker used `.Headless {}` surfaces
and posted synthetic events to their own queues. The poll loops,
drawing, [process handoff](desktop/tagging.blood) and catalogue writes
ran normally. The sandbox blocked window server access, live input,
application activation, network access and the installed data directory.
An earlier, more restrictive sandbox stopped the editor with exit 3
before capture. The specific service it blocked remains unknown.

| Action after selecting cafe with Down | Picker reply and exit | Catalogue revision | Draft tags |
| --- | --- | --- | --- |
| Escape | `cancelled` · 2 | 4 | None |
| R to retry, select again, another process creates extra, Command+Return | `stale` · 1 | 5 | None |
| R to retry, select again, Command+Return | `ok` · 0 | 6 | Only cafe |

The editor exited 0. The cafe ID resolved before launch matched the
sole attached ID `8397297154027210352:2`. All three reads returned
draft object `8397297154027210352:4`. The Inbox held only draft 1,
`tile samples`, revision 0 with no history.

The disposable editor source blob was `bdd9060ea9ee617fe1c54c97f0f66e6b9955f208`.
The picker harness diff had SHA-256
`02fe42afea1ac6813aeadb8a2d3e3b477307dc6e24f19eb0d5b1ce9d1ecaa8be`.
Both diffs and run logs remain private. This leaves installed desktop
binaries, visible windows, AppKit focus, physical keys, input methods
and Wayland keyboard loss unverified by this run.

## Linux release review · desktop hold

Marrow `abb512dd27fdafd0e56b03b230c183a6fdba849f`, Fibril
`bd99ef0dedb5baf4c04673195d92a8b62bb623c8`, Blood 0.0.26
(`9278c48e`), Linux x86-64 on beefmarchy. Both owners cleared the
timing window. Default optimized builds of desktop.main and cli.main
emitted the Clang 23.1.5 vectorization warning.

**Resume · observed once.** The uncached serial [resume test](desktop/tagging_tests.blood)
passed in private Sway on its first run with the original 120 s outer
and five-second reply limits. The trace before hiding and returning
showed Ctrl+K, caf, two Down presses and leave. After reactivation,
e, Down and Ctrl+Enter, the independent API read returned only cafe,
ID `14913480630382985399:2` resolved before the switch, on draft
`14913480630382985399:4` at revision 5. The sole Inbox entry was 1,
its draft readback was unchanged and Foot received keyboard input.
This closes the exact-ID observation for this pair. It does not
explain the earlier inconclusive run or measure the editor's own lookup.

| Optimized artifact | SHA-256 |
| --- | --- |
| Marrow editor | `55cf1a9df3346a657596145f03a9ad60cda8867734474c84e61cb120ea292cfc` |
| Marrow CLI | `ba699b9924fc9f87e3921db57d2354d5025b447e56f6ed62b08a035b06947d8d` |
| Fibril picker | `b2a43ca0c38332bf96d72e10bd829bb1a965b4814ab7d26dc88d49e87b3d6173` |
| Fibril CLI | `2b89dcc1f6acfd5945b3e68bc5193997f390f2a6605ec099d7ac3408030571d7` |
| Private log | `c7e8dd5a9d2dc6a6d792ab56f05eeb0a75eff4b80a68c1cf5010e95a746d4e59` |

**Host layout · sampled separately.** A disposable development
[probe](lab/metrics.blood) opened a real 560 × 340 Blood UI window
on private Sway with software rendering. It called the saved view's
paint through step_host_with and sampled layout before present.
The separate 14 pt host measurement of the entire quoted membership
line was 237.75 pt for 46 i characters and 702.78125 pt for 46 W
characters. The actual view used its own default styling.

| Input in both Attached and Review | Membership height | Draft height |
| --- | ---: | ---: |
| 46 W | 45 pt | 170 pt |
| 46 i, 15 京, four 👩‍💻, or 47 x triggering count only | 15 pt | 200 pt |

In all ten layouts membership ended at 297 pt and the hint occupied
309–324 pt. These are host measurements. Earlier headless estimates
do not establish them. No pixels, glyph coverage, other scale or
font configuration checked. Sway lacked the optional wallpaper helper.

To reproduce in a disposable clone only, rename desktop/main.blood's
entry to `original`, copy the probe into desktop and build
`blood build --dev desktop.main -o probe`. In the [seat fixture](desktop/seat_tests.blood)
immediately after validating display and IPC, insert this branch
before launching any keyboard. Use the private renderer mounts and
MARROW_RELEASE_DIR pointing to the probe directory. Select
`blood test --tag desktop --show-output -k "private Inbox crosses"`.
This repurposes only the seat setup and gives no Inbox navigation evidence.

```blood
if trial is .Inbox {
    let _ = std.sys.Process.run(isolated(binary, dir, display, []))?
    return true
}
```

**Keyboard loss · open.** The earlier 100 unpaced replacements on
`5c0a3b9` with `21a6380` included 49 immediate attachments, 48
inactive cancellations and three partial deliveries on beefmarchy.
All 51 retries succeeded. This is neither 100 immediate attachments
nor evidence for the current pair. No new batch was run.
The observed last-keyboard removal delivered leave.
[Blood #11641](https://github.com/anomalyco/blood/issues/11641) reports
a separate synthetic Wayland host test. Removing keyboard capability
without leave suppressed blur and the next focus event on re-entry.
That test measured host events. In a separate picker experiment,
[Fibril's simulated missing signal](https://github.com/phren0logy/blood-fibril/blob/ff7bfbe39fa0592167c31c60509f2cc434340392/docs/wayland-keyboard-loss.md)
at `ff7bfbe` allowed the suffix afé/Δ, Down and Ctrl+Enter to attach the
shorter ID at revision 5 in MemFs. The [case at 0d8de63](https://github.com/phren0logy/blood-fibril/blob/0d8de63fd2d0fcbcaa41994810af4426c14b024e/desktop/focus_tests.blood)
checks the shorter selection and stops before attachment. The application
cannot distinguish that sequence from intentional input without a loss signal.

Before recommending release, require one blur before replacement
input on focused capability loss, no duplicate after ordinary leave,
none while unfocused and one focus on re-entry. Verify both removal
orders through the real host and caller. Require cancellation with
unchanged membership after loss, exact ID on explicit retry, immediate
correct IDs for intact café/Δ and intentional afé/Δ, one unchanged
draft and focus return. Reassess the 100 immediate replacements on
the fixed release pair with delivery classes kept separate. Passing
that sample alone cannot cover missing leave.

## Hidden controls in membership names · observed, desktop hold

The earlier Mac arm64 paired review of Marrow `fbd6b20` and Fibril
`2db4cc3` reported 49 distinct IDs and unchanged names after 49
headless attachments and CLI readbacks. That included `café/Δ`.
`café Δ` was display-only because the tag command rejected the space.
The review also found additional invisible characters displayed raw.

Linux x86-64, Blood 0.0.26, desktop tree
`092ad2d279cf1a675f057285fd2051cfe97a2705`.
The [membership regression](desktop/membership_tests.blood) failed
the count assertion for leading U+034F before the fix. It now checks
19 scalars at the start and after lowercase and uppercase ASCII
letters, with unchanged names and IDs. Headless Attached and Review
paint both reported one omitted name for U+2062 between p and q.

The [display rule](desktop/tagging.blood) adds U+034F, U+115F–1160,
U+2061–206F, U+FFA0 and U+1D173–1D17A unconditionally. U+17B4–17B5,
U+180B–180F, U+FE00–FE0F and U+E0100–E01EF trigger omission only
initially or after ASCII letters. Script, keycap and emoji examples
remain intact. This bounded rule leaves some invisible variants,
non-ASCII joiners, equivalent spellings and similar glyphs ambiguous.
Subdivision flags containing tag characters still show a count.
No name normalization, ID shortening or stored format change.

One uncached [private Sway test](desktop/tagging_tests.blood) passed
cancellation and stale selection with Fibril
`bd99ef0dedb5baf4c04673195d92a8b62bb623c8` after frozen fetch.
Both workspaces used `blood build --dev` for desktop.main and cli.main.
The optional swaybg helper was absent. This exercised ordinary labels.
No new Mac, pixel, font or live desktop evidence.

| Development binary | SHA-256 |
| --- | --- |
| Marrow editor | `c7e4f1793f2063562c87602905cfd6dd1eb512f9dddc213415fbee4d5b894658` |
| Marrow CLI | `8de7bc1a0fdb7d1f1d3b9730baa23aaf1a6c83c89293de5f8840437f86cbe8f1` |
| Fibril picker | `b117bc514785f845bb3064770ff7b69c87697c02af9fd42ddffd4c3b29ac775d` |
| Fibril CLI | `edf92c3ff9b707de0cdfddd42222064cc6e1a972f1ce8be0c0f87ee2a87fc00b` |

## Membership names and delayed lookup · observed, desktop hold

Linux x86-64, Blood 0.0.26, desktop tree
`d8af2fd65f4e013c6e62605ec27e6e83ae2403ca`, CLI tree
`36fb69c64cbba87155c584fd6626a94161ca97b7`.
The [membership test](desktop/membership_tests.blood) failed on the
count assertion for U+200B before the display change. It now checks
U+200B, U+202F, other blanks, format characters and malformed joiner
contexts while retaining the original name and ID. Café with Greek,
Japanese, Persian and a joined emoji retain their quoted names.
This is a display heuristic. Joiners between non-ASCII characters can
still be invisible. The tests do not establish visual uniqueness.
Headless layout uses estimated character widths. Neither the Linux
geometry checks nor the reported Mac arm64 headless checks on
`ef4f41d` measure fonts, wrapping on a real display or pixels.

One [delayed lookup trial](desktop/tagging_tests.blood) used the
optimized Marrow `ef4f41d` editor below and CLI SHA-256
`ba699b9924fc9f87e3921db57d2354d5025b447e56f6ed62b08a035b06947d8d`
with the same Fibril `9440e29` picker and CLI listed below.
In private Sway the [fixture](cli/tag_fixture.blood) recorded the
exact get for draft `7010830645118746920:4` and requested a 3 s sleep.
The exact success line arrived 553 ms after starting picker input
(2.5 s test bound). The real API returned just `cafe` with ID
`7010830645118746920:2` at revision 5. Foot regained focus and the
original draft was unchanged and alone in the Inbox. This injected
delay tests the prior optimized editor, before the Unicode change.

The updated development editor passed the private Sway cancellation
and stale-selection test with Fibril `9440e29` in a serial run.
An overlapping headless run superseded the first verdict despite
passing assertions. Only the serial result counts. Sway lacked the
optional background helper. This checks the attachment flow with
ordinary names. Unicode display checks are headless. The workflow
passed 57 uncached tests, lint and CLI build with the Clang 23.1.5
vectorization warning. No live desktop or rollout approval.

## Bounded membership display · observed, desktop hold

Linux x86-64, Blood 0.0.26, desktop tree
`731e633a272d710b65023eeb4ff171d9ea344042`, CLI tree
`3abd4bd3eef6a178f0f069d19933f32d5dc65245`. At 560 by 340 the draft
must retain positive height and the close hint must fit. A confirmed
write stays successful if its optional snapshot fails. Only a fresh
snapshot can supply names. The command reply must contain no names.

The [native tests](desktop/membership_tests.blood) reproduced zero
draft height at 56 tags and a 3.002 second completion for a three-second
lookup on the previous implementation. The new layout checks passed
for 56 short and four 256-byte names in Attached and Review. They
check estimated scene geometry and accessibility text. Quoted names at 48 bytes
fit the display policy. At 49 bytes, or with a no-break space, line
separator, bidi override or newline, only a count appears.

The [Blood fixture](cli/tag_fixture.blood) exercised the editor's
completion path with an existing binding. Normal, malformed, empty
and stalled replies each preserved the exact status line and finished
under 2.5 seconds. The optional lookup timeout is 500 ms. This is a
process timeout, not an end-to-end guarantee. Two disposable mutations
independently failed the intended accessibility assertion. Omitting
lookup produced unavailable. Omitting paint produced empty text.

One optimized private Sway [editor trial](desktop/tagging_tests.blood)
with Fibril `9440e29` passed both cancellation and stale-selection
sequences. Editor SHA-256 was
`58212bef57fe9d76656c284f2fd5449d0eeea380e5128605c9f00b1019156d5d`.
Clang 23.1.5 warned about vectorization and Sway lacked its optional
background helper. No pixel check, new Mac run or keyboard stress trial
on this build. All 57 uncached headless tests, lint and CLI build passed.

## Strix paced composition · observed once

The Strix owner reported one uncached serial run of the [paced
fixture](desktop/seat_tests.blood) with Marrow
`8fd40e2d888757d588d6708720338f53e911e6ed` and Fibril
`9440e296f057b5e9e7c292505e642627a5947d6c`. Blood 0.0.26 prebuilt
all four optimized binaries. Private Sway used lavapipe, wgpu-native
29.0.1.1 and text-input-v3. All 24 starts had matching readback and
focus completions, without preedit resend. Ten cancels and ten commits
stayed untagged at revision 6 before reselection. Four more cancelled
and immediately selected with Down. Each checked the expected tag name
at revision 7, one unchanged draft and Foot return. This fixture does
not independently assert a tag ID or exercise a physical IME.

The command including test compilation took 64.129 seconds. The outer
120-second and individual five-second limits were unchanged. On the
earlier pair, the fifth [pre-reselection marker](desktop/ime_tests.blood)
required delivered composition and untagged readback. Setup had finished.
The old log cannot apportion time between builds and interaction or
identify the cause of that timeout. This single pass does not establish
a latency bound or cover the subsequent membership display changes.

## Saved view membership and resume · desktop hold

Preserve acknowledged attachment even when lookup fails. Only the same
draft may supply current names. The [headless checks](desktop/tagging_tests.blood)
distinguish empty, multiple and unavailable tags, reject a different
draft or object kind and keep names out of the status line.

**Published ordering · observed once.** Marrow
`8fd40e2d888757d588d6708720338f53e911e6ed` and Fibril
`9440e296f057b5e9e7c292505e642627a5947d6c` passed one uncached
[resume check](desktop/tagging_tests.blood) on beefmarchy in private
Sway. Blood 0.0.26 (#9278c48e) built all four optimized binaries.
Clang 23.1.5 emitted the loop-vectorization warning.

The trace showed Ctrl+K, caf, two Down presses and leave. After resume,
e, Down and Ctrl+Enter, the harness received the attachment acknowledgement
and independently checked membership. Draft `10409094570330151459:4`
had exactly the previously resolved cafe ID `10409094570330151459:2`
at revision 5. The editor closed, Foot received back and Return, and
the catalogue, single Inbox entry and unchanged original draft checks
passed. No retry. The test verifies stored membership and focus return.
It does not inspect rendered names or directly observe the editor's own
lookup result. Failure trace retention remains untested.

| Artifact | SHA-256 |
| --- | --- |
| Marrow editor | `69319cbc3c07139da2266403255fad3c335e6846dfe34f2ad6b4058237cef624` |
| Marrow CLI | `ba699b9924fc9f87e3921db57d2354d5025b447e56f6ed62b08a035b06947d8d` |
| Fibril picker | `2096e22c6ac9cf1e5c3d9ad4b6d163ecc3922fac189f1426a2a0a0e28d97d96e` |
| Fibril CLI | `2b89dcc1f6acfd5945b3e68bc5193997f390f2a6605ec099d7ac3408030571d7` |
| Private resume log | `5fe6384b05443f48044287b6a203efa9ec213c67fcb8cb0a4c82fddb86f4bce6` |

**Earlier Linux resume · inconclusive.** Private Sway on beefmarchy, Blood
0.0.26 optimized builds from Marrow `a4f6c6c` plus pending membership
changes and Fibril `5bf044a3c9ae678f3f5a93dfed5f4d285308ac57`.
The first run failed the outer assertion at tagging_tests.blood line 41.
No stage or raw trace survived. A separate diagnostic run (desktop tree
`54a556a0fcba72af2cc0f30a007143bdba7b96c9`) logged Ctrl+K, caf, Down
twice and leave. After resume, e, Down and Ctrl+Enter, the API returned
the resolved cafe ID ending in :2 on draft :4 at revision 5. The draft
and Foot checks passed. This cannot explain the initial failure. The
missing-executable recovery trial passed. Neither run inspected pixels.
Mac headless routing across 13 splits and single events passed according
to the coordinator. That evidence covers routing alone.

| Artifact | SHA-256 |
| --- | --- |
| Marrow editor before ordering fix | `f89d854191c84990262716ad199822e261c2daa67a0f085912bf0a212e711cbe` |
| Fibril picker | `2096e22c6ac9cf1e5c3d9ad4b6d163ecc3922fac189f1426a2a0a0e28d97d96e` |
| Initial log | `bc25204eab5b0946908a3dde7477d61f5a9d3d514394c9c86b405824d72bd80b` |
| Diagnostic log | `4832dd36364e7e5a53360b843e399246e581f4e1ab97b627bd6e586d7ec316ee` |

Both CLI hashes match the active removal table below. The editor emitted
success before its lookup. The test could then contend for the same
[nonblocking lock](https://github.com/phren0logy/blood-fibril/blob/5bf044a3c9ae678f3f5a93dfed5f4d285308ac57/fibril/editor.blood#L167).
No busy reply was captured. The [caller](desktop/tagging.blood) now
finishes lookup before success within the unchanged five-second reply
budget. Desktop tree `fb558cbfb8b1fdd01b07a6f597aa099337b1308f`
passed 54 uncached headless tests, lint and CLI build with the Clang
23.1.5 vectorization warning. The later single pass does not establish
the cause of the original failure.

## Linux desktop candidate · sampled

Marrow `5c0a3b99c7efb2f3720589769ad998d83c6d7fd9` and Fibril
`21a638096c6734ac19ae53819b29321905f5a3dc`, Blood 0.0.26. With one
private Sway seat, intact activated input must attach the exact resolved
ID immediately. Inactive or incomplete delivery must leave the saved
draft untagged. R retries only tagging. Each case checks one original
draft and keyboard return to Foot. The [five-second deadline](desktop/tagging_tests.blood)
covers observation through the initial reply. The subsequent catalogue
and API checks verify name and ID separately.

On beefmarchy the first uncached serial run passed all five tests.
The [seat harness](desktop/seat_tests.blood) built Marrow with `--dev`
and used optimized Fibril CLI and picker builds. Clang 23.1.5 warned
about loop vectorization. The idle control and eight focused controls
passed, including intentional afé/Δ and intact café/Δ. Both stale
selection cases passed. Of 100 unpaced replacements, 49 attached
immediately, 48 cancelled while inactive and three lost the first
key (16, 74, 95). All 51 cancellations retried successfully. The
three partial deliveries remain inconclusive for complete input.
All 48 [composition cases](desktop/ime_tests.blood) passed, including
eight direct Down selections after cancellation. The fixture resent
six undelivered preedits. The private log SHA-256 is
`1e4bdfa15afa0bab1660ad7f6ecf158df3375acf7cd9d0b9fbb511d04c9ff040`.

The coordinator reported an earlier Strix run on Marrow `c12880a`
and Fibril `4b38960` with focused controls passing and 37 immediate
attachments, 12 inactive cancellations and 51 partial deliveries.
Those partial cases cancelled safely and retried correctly. This is
historical evidence for a different pair.

**Strix owner report for 5c0a3b9 and 21a6380 · four of five passed.**
One serial uncached run completed all 100 unpaced ID, draft and focus
checks with 40 immediate attachments, 17 inactive cancellations and
43 partial deliveries safely cancelled and retried. No wholly missed
burst. Eight focused controls, silent recovery, both stale paths and
24 burst IME profiles passed. The paced trial reached its 120-second
outer limit after four complete cases. The fifth reached the untagged
revision-six readback. Its final state is unknown and direct Down after
cancellation was unreached in that trial. No wrong assignment or
five-second reply failure was reported. Load rose but the cause is
unknown. The owner retained the test log. The raw paced trace was lost.

### Active query during last keyboard removal · observed once

The [focused regression](desktop/tagging_tests.blood) used optimized
Blood builds of the same four programs on beefmarchy, desktop test tree
`b05de099977a513c090c5b526099c60376ace1fd`. Ctrl+K reached the picker
and text input enabled and committed before removal. No scratchpad
action occurred. Sway sent wl_keyboard.leave at serial 51, released
the keyboard, then sent a new enter at 63 with no held keys. It
forwarded the first two suffix presses before text input disabled,
then the remaining presses including Down, Ctrl+Enter and Escape.
Cancellation preserved an untagged binding at revision 4. R attached
the resolved café/Δ ID at revision 5 with one unchanged Inbox draft
and focus returned to Foot. These are Wayland events. Internal host
events and removal without a leave remain unverified.

SHA-256 values for this single run follow.

| Artifact | Digest |
| --- | --- |
| Marrow editor | `f1ac31073565951040b86beb7e3d94d162b9d1f1f19a80d5152d8adf91a7483e` |
| Marrow CLI | `ba699b9924fc9f87e3921db57d2354d5025b447e56f6ed62b08a035b06947d8d` |
| Fibril picker | `4a77d48b8d27d7cdeac8a14396271cad7e3eb19c8d06ef456a75106187c2870a` |
| Fibril CLI | `2b89dcc1f6acfd5945b3e68bc5193997f390f2a6605ec099d7ac3408030571d7` |
| Private log | `70c073639f6fcdf2bbe6385852d6e7561685bb6f493496ba65288fd7f7e0d32a` |

Keep rollout on hold. The separate Mac standalone search failure
reported after preedit cancellation is outside this attachment trial.

## Concurrent proposal names · observed outside the supported writer model

Linux x86-64, Blood 0.0.26 `9278c48e`, case-sensitive tmpfs. At
`4d0696d` the paused experiment below still produced two success replies.
Fibril `0ebae26` (`--opt 1`) tried both grant orders. Each first file
stayed in Review with no preview. Granting both revoked the collection.
The reader only saw the collision when granted both spellings.

With [writer](marrow/proposal.blood) blob `3da6525`, one repeat of
the same schedule returned `created` for B and exit 4 `unverified`
with empty stdout for A. Both files matched their earlier hashes, both
journals were unchanged and both retries refused with `occupied`.
The [injected link regression](marrow/proposal_tests.blood) failed
with 0 instead of 4 before the fix and passed afterward. The final
name scan also applies to backup and export. It cannot prevent a
later collision or undo a link that is already visible.

In a separate exact-name trial on `4d0696d`, two different drafts
were reviewed before either writer published. A disposable `--dev`
CLI paused on a test lock after linking and before staging cleanup.
The other CLI refused with `occupied` and empty stdout. Fibril refused
both names of the linked file. After cleanup the first writer reported
`created`, both journals were unchanged and the winning bytes remained.
A fresh reader saw the same inode and digest in Review. Neither session
returned the draft in search. An unrelated approved note retained its
one passage and preview. No promotion, crash or device sync was tested.

### Original observation

Marrow `499e918d3a9ca70e1cc9fef039e14386627969d4`, Blood 0.0.26,
Linux x86-64, case-sensitive tmpfs. The [existing test](marrow/proposal_tests.blood)
covers a case-only sibling already present at the directory scan.
The [exclusive link](marrow/proposal.blood) protects the exact name.
The scan does not reserve other spellings.

One disposable Blood test forced this interleaving with two real CLI
processes built with `--dev`. Separate journals held different invented
drafts. The fixture checked each preview's account, ID, revision,
destination and complete Markdown before feeding it back unchanged.
This simulated approval and controlled scheduling on a real filesystem.

1. Writer A scanned the folder and staged `Proposals/Pond.md`. A
   disposable build signalled readiness and waited before `link_os`.
   Both destination names were absent.
2. Unmodified writer B created `Proposals/pond.md` and exited 0 with
   `created`. A resumed and also exited 0 with `created`.
3. Two distinct inodes held the expected 32 bytes each, including
   `status: draft`. Both identical retries through the unmodified CLI
   exited 3 with `occupied` and empty stdout. Each scan now saw the
   other spelling. Both drafts and journals retained their prior state.

The Fibril owner checked the resulting folder after both writers finished
using `0d8de63` with reader code from `9092741`. Granting `Pond.md`
first yielded Review, empty search scope and no preview. Granting
`pond.md` then revoked the collection and grants. Search reported no
grants and the session exited 5. Both file hashes were unchanged.
Neither proposal had a preview to invalidate. A separate approved
Notes fixture showed an existing preview became unavailable after
collision and a pending search was discarded.

An independent Blood 0.0.26 control on one case-insensitive Mac arm64
temporary volume staged different bytes and tried both link orders.
The second link returned `Exists` each time. Both spellings opened
the first inode. Two unrelated names both linked. This tested sequential
filesystem operations only, without the Marrow publisher.

Keep one naming owner across devices and serialize the entire scan
through readback for each destination folder. Concurrent writers remain
unsupported. These results establish neither race frequency nor Unicode
equivalence, replication behavior or a cross-filesystem guarantee.

## Local proposal readback and handoff · observed

Linux x86-64, Blood 0.0.26, marrow tree
`435ca89084d21a83e1a62f4acb6b0a67c205832f`. Assume a trusted stable
parent and authorized directory listing. Never report creation without
checking all bytes. Never turn instructions or approval claims in the
body into authority. The [writer tests](marrow/proposal_tests.blood)
reproduced exit 0 instead of 3 for a sibling differing only in ASCII
case before the fix. Missing, shorter, longer and same-length altered
bytes at the readback step now return 4 without success output.
Metadata-only edits invalidate approval. Rejected writes retain the
draft, outside file and unrelated source.

The built CLI created the same 179-byte proposal as `d427378`, including
an unfamiliar property in the body, mixed line endings, two trailing
spaces, a relative source reference and an inert instruction. Its SHA-256
was `3e46485b84f0bc603bc1124b455e75042f1eeaf9004b53773fb14f1675ba4cc6`.
Retry reported `matching_bytes`. A separately reviewed lowercase spelling
returned `occupied` with exit 3 and left one identical file. The
[Fibril reader checks](https://github.com/phren0logy/blood-fibril/tree/21a638096c6734ac19ae53819b29321905f5a3dc/fibril)
on these bytes reported Review inside and outside Proposals, with no
preview or model request. No link was fetched by Marrow.

All 53 uncached headless tests, lint, CLI build, the b6873cf editor
trial and eight guest cuts passed. Clang 23.1.5 warned about loop
vectorization. Only the Markdown command changed since the desktop
trial below. This does not check Unicode case equivalence, concurrent
case variants, hostile parent replacement, full Markdown interpretation
or remote delivery. Desktop deployment and independent release remain
on hold.

## Paired import and proposal cut points · observed

The guest used the retired Edit and Submit fixture. See
[profile import recovery](#profile-import-recovery--observed) for the
current process test.

Linux x86-64, Blood 0.0.26, marrow tree
`d2850000bbf4dc9c9dbc0e97a4fdcc30b74c4a0b`, workflow tree
`64d13060013ec479a884c68bdd937737c2c52b43`. A single writer imports
the reviewed pair together. Only a complete proposal may appear at the
destination. The new name must survive a successful directory sync.

The guest drill used eight fresh 128 MiB ext4
images under KVM, guest Linux 7.3.11-1-omarchy, virtio and cache=none.
Each image booted once to the cut and once to check recovery and retry.
Pad and pair cuts bracketed commit. The guest reader
found an empty receiver before pair commit and both notes after it.
Replay retained both IDs, tags, flags and receipts at generation four.
The proposal was absent after a 14-byte write, after file sync before
link, and after link before directory sync. Retry created it in each
case. After directory sync the exact proposal survived and retry reported
`matching_bytes`. The source owner stayed unchanged on retry.

The [native kill test](marrow/proposal_tests.blood) also retained the
14-byte orphan unchanged across a fresh approved publish. The cut is
between a deliberate prefix write and the next operation. These samples
leave interruption inside a syscall, physical power loss and volatile
device caches open.

On Marrow `77427cf`, the local consumer ran once on the 296 bytes
recovered by Circulation `ad5f82a` after its post-link process kill.
The original export matched before and after. Replay preserved divergent
edits and required review. This was a local release, with no independent
device acceptance.

## Fibril b6873cf candidate · sampled, desktop hold

Desktop tree `f971f45fd6e3090de7449217a6d4046ca406b315`, Fibril
`b6873cf5b4dbdc74e0ab3828f0a7ed88f38e13da`, Linux x86-64, Blood 0.0.26.
Five uncached tests passed on private Sway with the optional IME SDK
and four workers. The [replacement trial](desktop/tagging_tests.blood)
requires immediate attachment for an intact focused query, the resolved
tag ID and canonical name, one original draft and focus returned to Foot.
The idle control and eight focused controls passed, including intentional
afé/Δ versus café/Δ. Of 100 unpaced replacements, 46 attached immediately,
40 cancelled while inactive and 14 partial deliveries cancelled safely.
All cancellations retried successfully. The 14 remain inconclusive for
complete delivery. Both stale selection retries passed.

Of 48 [composition profiles](desktop/ime_tests.blood), 40 required an
unchanged binding through rejected confirmations and a distinct tag after
typing x. Eight pressed Down and Ctrl+Enter directly after delivered
cancellation, four paced and four burst. All eight attached only cafe at
revision seven. This covers the attachment picker, not standalone search.
The editor CLI trial passed with the same Fibril CLI. These are functional
observations, with no timing claim or live desktop deployment.

## Initial capture baseline

Linux x86-64, Blood 0.0.26 (#9278c48e), marrow source tree
`7d0d8f71379dd4a4ae0320179dcaee3ca1deb5c2` (Git subtree, including tests).
The uncached workflow passed 15 headless tests, lint and CLI build.
Clang 23.1.5 warned about optimized loop vectorization.

## Proved within the model

One displayed generation can produce at most one Inbox entry. The original
request returns its ID without another journal write. A second request cannot
consume that generation or clear newer text. Assume serialized commands,
immutable receipt input and complete accepted journal rows.

[Protocol conformance](marrow/protocol_tests.blood) exhausted six states
and 36 edges. The alphabet is first edit, hide, submit 11 or 12, later edit
and replay from an empty owner. It checks the implementation's state, reply,
stale refusal and append decision. This is one generation eligible for
submission and one later edit. Replay uses memory. Hidden histories outside
the explored representatives, scheduling, liveness and disk are open.

## Observed

- [Owner examples](marrow/owner_tests.blood) check blank pads,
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

## Explicit profiles and editor sequencing · observed

Blood 0.0.26 on Linux, marrow tree `ebe3a98ac9beaa878d57f69db204e74730cff367`
and workflow tree `12f21c0a54079ff803c863b4466330daf3b945b4`.
All 20 uncached tests passed, including the six-state proof and both
process kills. Lint was clean and the CLI built with the Clang warning above.

- [Two controller traces](marrow/keys_tests.blood) cover delayed Unicode
  input, a double submit, a lost reply with later input and Escape during
  composition, popup and failed pad writes. The later note is returned
  in memory. No desktop adapter or crash recovery of unacknowledged text
  was exercised. No exhaustive controller proof.
- [Profile tests](marrow/main_tests.blood) reject three incomplete metadata
  shapes. [Reopening a sent pad](marrow/store_tests.blood) preserves the
  original receipt, subsequent edit, history and separate active pad.
- [Two-CLI trial](workflow/editor.blood) against a frozen local build of
  Fibril aaa679b326a85f62a33eed0f611b3b5d80d9bd3a passed. After a lost tag
  reply for A, B was saved from a different working directory and registered.
  Readback found A tagged, B untagged and both local drafts unchanged.

## Unused tag recovery · observed

Workflow tree `d8e22384aae887316a3e9c9994f99875eebf6770`, Marrow source
unchanged from 5aa3970, Blood 0.0.26 on Linux. All 21 tests ran uncached,
lint was clean and the CLI built with the same warning. The [editor
trial](workflow/editor.blood) passed against a frozen build of Fibril
ca7463d7bd6e225a3afec1972cceda75120d8183. Capability order and additional
operations are immaterial. With an idle CLI session open, remove the only
assignment at revision 3, look up the name from a fresh caller at 4,
reattach and read back the same tag ID at 5. This covers one session
and two drafts. Actual lock contention and picker input remain untested here.

## Wayland input probe · sampled

Linux, Blood 0.0.26, [desktop](desktop/seat_tests.blood) tree
`43db265d9056ab97351c62e86d96ca2b81309bdf`. A private headless Sway
session used Pixman, wgpu-native 29.0.1.1 and Mesa llvmpipe 26.3.1 with
a persistent virtual keyboard. The renderer and driver were mounted
privately. The compositor logged a missing optional background helper.

- The uncached serial run passed 100 of 100 fresh process launches and
  100 of 100 Sway scratchpad reveals. Each pair verified the combined
  exact string “buy pears café Δ” on Escape and the prior Foot control's
  successful receipt of “back” plus Return. No clicks or priming keys.
- Launch to observed mapping had nearest-rank p50 105.37 ms and p95
  127.43 ms, including polling at 20 ms intervals. Reveal command duration
  had p50 0.685 ms and p95 0.837 ms. Neither measures editable focus,
  input latency or durable acknowledgement. An earlier 100-pair run was
  superseded by another compiler invocation and excluded.
- Before attaching a persistent keyboard, a single probe run returned
  “uy pears” for “buy pears”. Foot passed a separate first-attachment
  control once. A subscription race is plausible, but unconfirmed.
  Earlier attempts lacked the renderer or a compatible Vulkan surface
  and never mapped. No claim for hotplug, typing before map, IME,
  accessibility, clipboard, CPU load, multiline editing, persistent
  app hide/reopen or end-to-end draft storage.

## Profile identity and unknown outcomes · observed

Blood 0.0.26, Linux, marrow tree `92bae7bba01bf94b59b056026053629dcb9e1c94`,
workflow tree `fe55887b3f003c4e84a09817836fc0250387c970`. All 23 uncached
tests, lint and CLI build passed with the earlier Clang warning.

- [Store fixtures](marrow/store_tests.blood) reject the same source token
  and malformed identity. A fork replays its inherited receipt without
  changing the original, then accepts an independent edit.
- [Editor trial](workflow/editor.blood) against Fibril ca7463d7bd6e225a3afec1972cceda75120d8183
  discarded the registration, creation and removal responses without
  consulting exit status. Readback found the removal at revision 4.
  After reassignment, an incomplete removal interrupted before EOF left
  the tag present at 5. A fork replayed its local receipt and registered
  a distinct untagged object under its fresh account at 6.
- One random account pair was observed. No global uniqueness proof,
  automatic clone detection, process kill during fork, recovered writer
  reservation or power-loss guarantee. A malformed request interrupted
  before completion does not model every possible transport failure.

## Store-backed keyboard trial · sampled

Linux, Blood 0.0.26, desktop tree `62f9b4cafe9bd745c52c5036c17607cf9b5619c2`,
Marrow tree `b3de86fce8dec7ac35bfb8ee2a4d9ad6d9f8e539`. Same private
renderer, compositor and persistent keyboard setup as the earlier probe.
The [uncached trial](desktop/seat_tests.blood) passed 100 fresh profiles.
For each profile the first launch and compositor reveal produced exact
two-line Unicode text after Escape. Foot received the return keystrokes.
A second process restored the note, added a line, undid one character
and submitted immediately. CLI readback showed one exact draft and an
empty stash in every case. No observed duplicates or omitted characters.

Nearest-rank p50 and p95 were 126.38 and 127.57 ms to first observed map,
0.695 and 0.788 ms for the reveal command. The trial starts typing at
observed map. It excludes typing before map, cold keyboard attachment,
IME composition, accessibility, clipboard ownership, real user load,
large journals, app-managed warm launch and time to durable acknowledgement.
An earlier short wtype keymap delivered Ctrl+1 for Ctrl+Z and retained a
typo. The final fixture types a pangram to provide a Latin keymap.

[Session examples](marrow/session_tests.blood) cover pad metadata and
identity, refusal after profile replacement, and later input against an
empty or concurrently edited stash. The real seat exercised Quick Capture
only. No timing-independent proof of keyboard delivery or disk failure UI.
All 26 uncached headless tests passed with clean lint. The split CLI built
with the same Clang warning. The two-CLI trial passed against Fibril
c571cf33e897e97628d0ea217efdc7a70a2f0666.

## Independent macOS CLI observation

A separate fresh checkout of 5d03fa966e866d0ba8ca68938c5f701c0d8f06de
on macOS arm64 with Blood 0.0.26 (#26b18274) verified all 12 dependencies
before and after the frozen check, with an unchanged lock. The workflow
passed 25 tests and skipped the Linux-only termination case. Lint, build,
init, status and fork passed. The fork had a distinct account and the
original remained empty and unchanged. No macOS UI result.

## Saved editor to picker · observed

Blood 0.0.26 on Linux, desktop tree `ae54b19100e29119f9e6b9b2dfe0564d2990d317`
with Fibril 48442b706c69d29bb505a9796f42b8cd542cf092. The uncached
workflow passed 27 headless tests and lint, built the CLI with the previously
noted Clang warning, and the separate two-CLI recovery trial passed.

The [private picker trial](desktop/tagging_tests.blood) saved one draft,
read it while the picker was open, cancelled, reopened and changed a tag
from another process. Enter reported a stale selection. A third launch
attached kitchen/b after fresh input. The test checked the status stream,
catalogue revision 6, unchanged local draft, single Inbox ID and keyboard
return to Foot. These checks do not verify rendered pixels, switching to
a third application, a real lost picker reply, or a hung picker. Matching
reply and exit codes are checked separately by a named headless test.

The store-backed 100-profile trial also passed again. Observed map p50
and p95 were 126.15 and 128.87 ms. Reveal command p50 and p95 were
0.695 and 0.780 ms. The prior persistent-keyboard bounds still apply.

## Rapid picker input · sampled

Linux, Blood 0.0.26, desktop tree `c95c45bd520d110c2a7046e315a68ea811396469`,
same Fibril 48442b7 pin. The [picker test](desktop/tagging_tests.blood)
ran one single-key and one repeated-key trace in separate stores on the
same private seat. The second sent two Ctrl+Enter presses, two R presses
per retry and two Returns per confirmation. Both ended at catalogue
revision 6 with one local draft and the expected assignment. Escape and
Foot return passed in both. This samples two delivery schedules and
does not cover arbitrary repeat intervals. All 27 headless tests ran
uncached. Lint and CLI build passed. Only tests changed since b0ed551.

## Resident capture, composition and virtual power cuts

Linux x86-64, Blood 0.0.26 (#9278c48e). Git trees for this checkpoint
are desktop `05c0acea88515a32fe968d818818fe3abeb9a7fc`,
marrow `7b0f75579ae47ee255d12a7eda65967a50a0da58` and
workflow `da7596a13f6f7621ec33a457a49ea7cc43dda3b4`.
All 29 headless tests ran uncached. Check, lint and CLI build passed
with the Clang 23.1.5 optimizer warning. The separate editor workflow
passed with Fibril b41b078b91b268f971ca53fd7d49a5a35a5c16c4.

**Guest recovery · observed.** An acknowledged pad must survive a guest
cut before promotion. A committed promotion must survive a cut before
reply. Both must accept the same request once on replay. The
[power drill](workflow/power.blood) booted two disposable 128 MiB ext4
images on QEMU 11.1.3 with KVM, virtio, cache=none and guest Linux
7.3.11-1-omarchy. Each first boot created and edited a flagged pad with
a tag and Unicode text. The host killed QEMU on the [writer's](marrow/drill.blood)
serial marker once before COMMIT and once after COMMIT. Booting the
same images recovered the active pad and the Inbox draft respectively,
with the expected history. Retrying request 94 left one receipt and one
Inbox ID in each case. This samples two transaction boundaries. The host
remained powered. Mid-commit loss, volatile hardware caches and physical
power failure remain unverified.

**Composition · observed.** The [headless example](desktop/document.blood)
replaced a selected span in one undo step and ignored empty commits.
Dead-key composition works without the extra input method SDK.
The pinned UI package alone lacked text-input-v3 bindings. With the
optional SDK privately mounted, the [Blood input method](desktop/ime_tests.blood)
registered on Sway before map, cancelled one かな preedit and committed
仮名 once. Escape and Ctrl+Enter during both preedits left Inbox empty.
The standard SDK used wayland-scanner 1.26.0 and wayland-protocols
1.50-1. This does not cover late input method startup, candidate geometry,
surrounding-text deletion or a third-party IME.

**Keyboard readiness · sampled.** The [private seat](desktop/seat_tests.blood)
must recover every typed character after readiness. All four desktop tests
passed with the optional SDK. Sway logged an unavailable wallpaper helper.
With a keyboard present, 100 fresh profiles passed map, scratchpad reveal,
recovery, undo, submission and Foot return. Process start to observed map
was 126.04 ms median and 126.49 ms p95. In a separate process, a keyboard
attached after map. Waiting for keyboard enter preserved the initial b
and dead_acute plus e produced é. All 100 subsequent same-process
hide/reopen cycles retained the first Δ and the full preceding stash.
Reopen request to observed focus was 1.75 ms median and 2.31 ms p95.
The two timings have different endpoints. No physical keyboard change,
typing before enter, undo across hide or durable acknowledgement timing
claim. [Session tests](marrow/session_tests.blood) cover another writer
changing the stash and rejection of a replacement account.

**Picker · sampled.** A missing first character must never silently assign
afé/Δ in place of café/Δ. The [integrated trial](desktop/tagging_tests.blood)
removed all keyboards after chooser map and checked Sway inputs. All five
unactivated sequences with Down, repeated Return and Escape cancelled
at catalogue revision 4. Of five immediate Ctrl+K sequences on replacement
keyboards, four attached café/Δ and one cancelled. All six ready-seat
retries attached café/Δ. Each of ten independent stores ended at revision 5,
one Inbox draft and keyboard return to Foot. The two stale and repeated-key
traces passed with explicit canonical kitchen/b selection. In an earlier
trial a second Down picked the renamed alias after the sort order changed.
The fixture now selects by name. Mid-query disconnects, arbitrary delivery
schedules and physical hotplug are outside this sample.

## Picker composition after a local save · observed

A tag selected before IME preedit must stay unassigned through repeated
Enter presses until the user makes a new selection. The local save must
remain unchanged. Linux x86-64, Blood 0.0.26 (#9278c48e), desktop tree
`553753de448d31f297a5f4e5789df4087f8ddbd6`. Both picker builds used
the private text-input-v3 SDK described above. Clang 23.1.5 warned about
loop vectorization while building Fibril.

The [private seat](desktop/seat_tests.blood) launched the actual editor
and picker with two candidate tags. The [input method](desktop/ime_tests.blood)
counted done events including cursor changes and waited for a cursor update
after sending かな. With cafe selected, the fixture pressed Enter, Down,
Enter twice. The negative control on Fibril `b41b078` failed the intended
assertion with cafe attached at revision 5 during preedit.

With Fibril `90baa574e689915b483c79144ec0b1e43fa14e69`, both trials
read an untagged draft at revision 4 during preedit and again after
cancelling or committing 仮名 followed by double Enter. Only a new Down
and Enter attached cafe after cancellation or cafe仮名 after commit at
revision 5. [Readback](desktop/tagging_tests.blood) checked one Inbox ID,
byte-identical draft output and keyboard return to Foot in each profile.
This samples one composition sequence per outcome on Sway. Physical
input methods, other compositors and arbitrary event timing remain open.

The uncached workflow passed 29 headless tests, lint and CLI build.
The two-CLI editor trial and all five private desktop tests passed,
including 100 cold profiles, 100 resident reveals and ten keyboard
replacements. Sway logged an unavailable wallpaper helper.

## Replacement keyboard lifetime · sampled

Assume one replacement keyboard remains attached through retry. Its
immediate input must never assign afé/Δ for café/Δ. After cancellation,
the catalogue must still be at revision 4 and one R must reopen the
picker. The final tag must be café/Δ at revision 5 with one local Inbox
ID and keyboard focus restored to Foot.

Strix reported failures at iterations 0 and 2 on Marrow `4b7135e`.
Both traces required cancellation and retry. The original diagnostics
did not identify which check failed. With stage diagnostics and the
original keyboard lifetime, the [private trial](desktop/tagging_tests.blood)
passed 100 replacements locally with normal scheduling. Constraining
the same test and its children to CPU 3 reproduced a failure at iteration
4. Cancellation and revision 4 passed, then the picker did not map
after R. No incorrect assignment was observed.

The fixture previously disconnected the replacement after Escape and
started another idle keyboard asynchronously before retry. Now the
replacement stays connected through retry and focus return. The hold
starts after the immediate keys. No priming, retry keystroke repetition
or extra delay precedes them. No application behavior changed.

Linux x86-64, Blood 0.0.26 (#9278c48e), desktop tree
`5b3f617b81c4103297c54e7c6332d21f308dc9f1`, Fibril
`90baa574e689915b483c79144ec0b1e43fa14e69`. The revised
[seat test](desktop/seat_tests.blood) passed all 100 replacements on
CPU 3. This supports a fixture timing explanation locally. The exact
Strix cause, physical devices and input during a second disconnection
remain unverified.

A second run passed 100 replacements under normal scheduling. Both runs
also exercised the single and repeated stale-tag retries. The uncached
workflow passed 29 headless tests, lint and CLI build. Other desktop
trials were outside this fixture-only recheck.

## Reopening Inbox drafts · observed

Only the displayed ID in the same profile at the same revision may open.
Saving an edit must preserve metadata, history and the original receipt
without submitting again, replacing a stash or promoting an active pad.
Assume serialized local transactions and a stable profile account token.

Linux x86-64, Blood 0.0.26 (#9278c48e), marrow tree
`cab961474f50d2dfc0e4b805d629f1502222cfe9`, desktop tree
`847d00bf40ed0fa99f201f153642c44b847cc8df`. All 32 headless tests ran
uncached. Lint, CLI build and the two-CLI recovery trial passed with
Fibril 90baa574. Clang 23.1.5 warned about loop vectorization.

[MemFs cases](marrow/inbox_tests.blood) cover an empty list, invalid
index, a newer arrival, edits racing after opening, replacement of the
profile token, receipt replay and preservation of the stash, active pad,
tags, flag and history. A preview boundary case includes a combining mark
on grapheme 36. These are examples. The six-state submission proof does
not cover Inbox navigation or arbitrary concurrent writers.

The [private Inbox trial](desktop/inbox_tests.blood) seeded seven drafts
and a separate stash. Six Down presses crossed the first page. Enter,
Δ and Ctrl+Enter in one command updated only draft 1. CLI readback
showed revision 1 with the original text in history. The other six
previews and stash were unchanged. No pixel, resize, pointer, live
refresh or large-library performance claim.

### Picker timing during concurrent verification

On the first full run with Fibril 90baa57, the cancellation trace
unexpectedly showed cafe at revision 5. The original fixture sent
four letters in a burst and waited for one cursor update. A later
letter could satisfy the preedit wait. The exact ordering of that
failure is unknown. The [revised fixture](desktop/ime_tests.blood)
waits for a cursor update per letter and another after preedit. It
still failed the intended no-attachment check against b41b078 at
revision 5. No picker behavior or status protocol changed in Marrow.

The final concurrent suite passed all six private desktop tests. All ten
cancellations and ten commits with 90baa57 reported serial 6 and an
untagged draft at revision 4 before deliberate reselection. The same
run passed 100 cold profiles, 100 resident reveals, 100 keyboard
replacements and the editor composition trial. The earlier burst
schedule remains inconclusive.

## Strix follow-up · inconclusive

The Strix recheck of e3d8c3e passed 100 replacements on CPU 3. Under
normal scheduling iteration 8 reached revision 5 without finding the
draft under café/Δ. The actual tag was not recorded. A separate run
timed out on iteration 84 with the draft untagged at revision 4.
The earlier local successes do not establish safe attachment on Strix.

The [diagnostic trial](desktop/tagging_tests.blood) now records the stage,
both picker responses, I/O error and path when available. On failure it
queries the actual draft binding, both candidate tags and the local Inbox
and draft before disposing of the profile. The immediate key sequence
and checks are unchanged. This is diagnostic only. Desktop rollout remains
on hold pending investigation of the assignment mismatch.

Desktop tree `ef4c28c0767307155ba455f10f1adff2adbc5c5c`, Linux x86-64,
Blood 0.0.26, Fibril 90baa57. The focused local run passed 100 replacements
and both stale retries. All 32 uncached headless tests, lint and CLI build
passed. The failing Strix path has not yet been recaptured on this tree.

### Assignment diagnostics · observed locally

The [hotplug fixture](desktop/tagging_tests.blood) expects exactly one
Inbox draft and only café/Δ on its catalogue object at revision 5. Even
trials require cancellation at revision 4 before retry. A failure after
that check can therefore originate on retry. In a fresh seeded store
already at revision 3 or later, registration at revision zero can recover
the saved account and draft 1 binding without creating a new one. On
failure the fixture uses that opaque ID for an API get alongside the
CLI get and both path lookups. It prints up to 256 recent private Sway
keyboard, virtual keyboard, app ID, surface commit and text input events.
These events cannot reveal the picker's final query or selected row.

Desktop tree `03b31fe42897b9208227818b9ce3e9d4b452f0ff`, Linux x86-64,
Blood 0.0.26, Fibril 90baa574. Forcing a failure after trial zero's
assignment check produced the expected assertion and recorded both
responses, the draft and tag IDs, café/Δ at revision 5 and input events.
With the forced failure removed, 100 replacements and both stale retry
cases passed locally. Tracing can change scheduling. The Strix mismatch
has no recorded assignment. Fibril 0344fae reports a separate 90baa57
replay with ten event groupings, one correct attachment, two afé/Δ
attachments and seven without attachment. Mounting the field before the
next event changed in 9701c9f. This suggests a cause but cannot establish
what happened on Strix. Keyboard loss without leave is a separate
[host issue](https://github.com/anomalyco/blood/issues/11641).

### Strix follow-up and optional picker trace · sampled

The Strix owner reported 300 unrestricted replacements and six stale
traces passing on d5190d9 with Fibril 90baa574, then 100 replacements
and two stale traces on c225061 with the same picker. The private SDK
and lavapipe runs used freshly built binaries in place of inline dev
builds. The first set counted failures and required zero at exit. The
second retained early exit. Both preserved immediate inputs. These runs
do not explain the earlier revision 5 mismatch or revision 4 timeout.
The desktop hold remains in effect.

On failure the [fixture](desktop/tagging_tests.blood) also reports up to
16 KiB of confirmation rows from a disposable Fibril build using the
[lab probe](https://github.com/phren0logy/blood-fibril/blob/fdfa5f39b4088d470b0b596fc2eb0f23d7a2a467/lab/README.md#picker-confirmation-probe).
Missing evidence is inconclusive because the probe writes after attach.
On Linux x86-64 with Blood 0.0.26 and the probe added to 90baa574, one
forced local failure after trial zero's successful retry showed one
café/Δ confirmation at displayed revision 4. Both opaque IDs matched
the API get at revision 5. The intended seat assertion failed. Desktop
tree `0e3c687397e2060de202aed027c13313df8858e2` removes the forced
failure. No new Strix run or production instrumentation.

## Focus barrier and unpaced coverage · rollout on hold

On Strix, Marrow 2f4b2a8 with Fibril 4b38960 exhausted three attempts
at the suffix case. All three lost input before focus, leaving five
cases unreached. The separate 160-second limit expired after 56 statuses
and 55 complete checks. That pace projects to about 286 seconds for
100 including setup, without identifying the source of the slowdown.
No wrong assignment was observed in this incomplete run.

The [focused cases](desktop/tagging_tests.blood) now restore a keyboard,
observe one fresh empty enter, then inject on a second virtual keyboard.
All eight must complete once with full forwarding. Negative cases require
Escape in the forwarded sequence. This checks delivery, not which event
caused the picker to close. The [unpaced trial](desktop/seat_tests.blood)
still sends the first keys on the replacement itself. One 420-second
outer limit covers the build, startup and all 100 cases on one seat.
Keeping the seat preserves the original global coverage checks. Each
initial reply still has five seconds. Time is logged only after readback
and focus return. A missing diagnostic row forced the intended failure
on the ordinary build and left a 442,053-byte Sway trace in a private
directory after test teardown. Forced outer timeout cleanup is untested.

Desktop tree `5f6aee4ca3d97ab0303f45d90ac55782f4148816`, Blood 0.0.26,
Fibril 4b38960 on Linux x86-64, one test job and isolated Sway.
Ordinary and diagnostic builds each passed all eight focused cases
once and the idle recovery control. All nine required probe rows matched.
The ordinary unpaced trial used 23.060 seconds for setup and 51.704
seconds for 100 complete checks. It observed 49 immediate attachments
and 42 inactive cancellations. Nine partial deliveries cancelled safely
and retried on the original draft. Those nine are inconclusive for
complete delivery. No wrong write was observed. The Strix cost split
and the revised fixture on that host remain unverified.

## Partial input and queued confirmation · observed locally

Desktop test tree `a9bb02f8eab4a35f8f064234c529473999645b5c`, Linux
x86-64, Blood 0.0.26, Fibril 4b38960. The [focused test](desktop/tagging_tests.blood)
requires the forwarded suffix through Escape to match the keys remaining
after the virtual presses before enter. Both builds passed eight focused
cases and idle recovery. Two additional ordinary and one diagnostic
attempt lost the first press and cancelled safely. All three remain
inconclusive for full delivery. No new 100-run sample was taken.

On both immediate diagnostic attachments the server logged no surface
commit between Down and confirmation. The probe matched the intended
IDs. Both ordinary attachments had an intervening commit. A commit from
any surface can interrupt the observation. Neither ordering establishes
what was presented on screen or how the client grouped events.

## Revised picker integration · sampled locally, rollout on hold

Marrow `2f4b2a8`, Fibril `4b38960f9b30fb07d1311f4a8b72442db51b0481`,
Blood 0.0.26 on Linux x86-64, private Sway and lavapipe. The
[joint run](desktop/seat_tests.blood) used six concurrent tests and the
unchanged delivery criteria below. Of 100 replacements, 49 focused
confirmations attached immediately and 42 inactive attempts cancelled.
Nine partial deliveries cancelled safely and remain inconclusive for
delivery. No wrong assignment was observed. All eight focused cases
passed after one additional partial delivery. Idle recovery, both stale
traces, missing-tool recovery and 20 paced plus 20 burst IME cases passed.
The separate disposable probe matched all nine confirmation records
including idle recovery against the saved draft and expected tag IDs.

This checks the Marrow caller. Held-arrow routing belongs to
[Fibril’s tests](https://github.com/phren0logy/blood-fibril/blob/4b38960f9b30fb07d1311f4a8b72442db51b0481/desktop/focus_tests.blood).
These observations do not establish a repaint before confirmation,
physical device behavior, or results on other hosts.

## Keyboard delivery and recovery · sampled locally, rollout on hold

Desktop tree `e178fb772699536a6c807bb437478efee139a958`, Fibril
`67946b2bb3f8029300e82a5eb095cef5a09c15a0`, Linux x86-64,
Blood 0.0.26, private Sway, wtype and lavapipe. A missing reply alone
never authorizes recovery. The [Strix regression](desktop/tagging_tests.blood)
checks the preserved ActiveEmpty key edges through Escape release before
keyboard enter, with no forwarded key. Missing edges, a forwarded release,
reversed order, absent enter and a different expected burst were refused.
The classifier assumes the isolated seat, wtype code order and Sway debug
format. The initial five-second budget includes trace inspection.

An idle replacement keyboard independently exercised recovery in both the
ordinary and diagnostic builds. Each required a single unchanged coffee
draft and no tag at revision 4 before a fresh Escape, explicit cancellation,
tagging retry on the same draft, exact tag ID at revision 5 and Foot focus.
Neither control counts as intact delivery. The complete Strix scheduling
failure has not been reproduced locally on this revision.

One six-test concurrent run on the ordinary build observed 47 focused
immediate attachments, 44 inactive cancellations and nine inconclusive
partial deliveries in 100 unpaced replacements. The nine cancelled
safely and retried. No wrong assignment was observed. Eight separately
focused cases passed after four additional partial deliveries. Both
stale cases, missing-tool recovery and 20 paced plus 20 burst IME trials
passed. The focused probe had three additional partial deliveries and
matched all 12 confirmation rows including the idle control. These
checks do not establish physical keyboard delivery, pointer behavior
or the cause of the earlier Strix outer timeouts.

## Strix first run · delivery missed, two outer timeouts inconclusive

Marrow `d6c1309`, Fibril `9701c9f`, Linux, Blood 0.0.26. The Strix
operator checked the preserved first-run log, `marrow-first.log` lines
177–459. On ActiveEmpty iteration 1 the virtual keyboard sent Ctrl+K,
Down, Return and Escape at 01:58:42.699165–.716074 UTC. The replacement
keyboard entered at .849977. No outgoing keyboard key event was recorded
for the burst. The [initial reply read](desktop/tagging_tests.blood)
reached its five-second limit with no reply. One unchanged coffee draft
and empty tag membership at revision 4 establish no observed write.
The trace establishes neither cancellation nor a picker hang. That
revision failed while awaiting a reply before checking delivery.

Separately, the [outer test limits](desktop/seat_tests.blood) expired
at 120 seconds for paced composition after six pre-reselection records
and at 160 seconds for unrestricted replacement with last status 26.
Neither timeout identifies the blocked operation. High host load was
observed, with no causal attribution. Burst composition passed 20 cases
and missing-tool recovery passed. No timing changes or Strix rerun.

## Focused delivery and distinct IME targets · sampled, rollout blocked

Marrow desktop tree `9697ed9657ebc74cadcea0f7b3821daa64d031ce`,
Fibril `9701c9f`, Blood 0.0.26, Linux x86-64, private Sway. The
[replacement fixture](desktop/tagging_tests.blood) assumes the tested
wtype keymap and Sway server log format. It checks outgoing key presses
and Ctrl state after enter, plus pre-blur keys and leave for scratchpad
cases. This establishes compositor forwarding, not application processing.
The intact cases require immediate attachment and the tag ID resolved
before launch. Cancellation after focused confirmation fails. A first
press sent before enter must cancel safely and is inconclusive for
delivery. Missing evidence cannot count as a focused pass.

Eight focused cases passed on each build. The ordinary run had two
additional pre-focus cancellations, the diagnostic run one. All three
preserved revision 4 and retried only tagging. Each new focused attempt
used a fresh profile. All nine required diagnostic confirmations matched
the query and both IDs. Both ordinary stale traces passed. The revised
100-replacement test has not been rerun. The coordinator separately
reported wrong assignments after a margin click on this picker revision.
Keyboard-only checks cannot clear that blocker.

The [IME fixture](desktop/ime_tests.blood) now seeds four tags and
requires revision 6 before reselection. After the disarmed chords it
types x and requires only cafex or cafe仮名x at revision 7. A late
attachment of cafe or cafe仮名 cannot satisfy that result. Twenty paced
and twenty burst cases passed, half cancel and half commit in each.
This does not test queued confirmation immediately on composition exit.

## Queued activation and Ctrl+Enter · historical sample

Marrow desktop tree `17912ea5b387e840fd8469f4a99ddef694adfc9a`,
Fibril `9701c9fe6481f1327f9c7f66870e31e673ff29de`, Blood 0.0.26,
Linux x86-64. The disposable picker build used desktop tree
`2131fe9107b27e43daa2a0c34959a961ed0e5812`, verified identical to
the published candidate. Fibril's [batch test](https://github.com/phren0logy/blood-fibril/blob/9701c9fe6481f1327f9c7f66870e31e673ff29de/desktop/preview_tests.blood)
exercises mounting and focusing the field before routing queued text.

With the same command, SDK and Marrow sources as the failure below,
all five concurrent tests passed. The unmodified picker passed 100
unrestricted replacements, both stale retries, eight focused
cases, 20 paced and 20 burst IME profiles and missing-tool recovery.
No added waits before input. The focused [fixture](desktop/tagging_tests.blood)
requires Ctrl+K, afé/Δ, Down, plain Return and Escape to leave the
draft untagged at revision 4. The same applies to missing all text,
missing activation and two focus-loss cases. Retry applies café/Δ.
Explicit Ctrl+Enter permits intentional afé/Δ. A second focused run
with the probe matched all eight queries, object and tag IDs to
revision 5 readback. Each retained one unchanged coffee draft and
returned focus to Foot. The two-CLI workflow, 43 uncached headless
tests, lint and CLI build passed. Of 50 activated bursts, 48 attached
immediately and two cancelled before retry (iterations 1 and 95).
All 50 inactive bursts cancelled. The old fixture did not retain focus
evidence for successes, so delivery on those two cancellations is unknown.

The results cover these schedules. They do not establish physical
keyboard behavior, the origin of the historical Strix mismatch or
the user's intent after arbitrary input loss. Keep live rollout on
hold pending coordinated validation of this pair.

## Intact replacement burst · observed wrong assignment on 6561ad9

Marrow desktop tree `17912ea5b387e840fd8469f4a99ddef694adfc9a`,
Fibril `6561ad9de3fbec5ccb75c5a00d914350c38df33d`, Blood 0.0.26,
Linux x86-64, private headless Sway with text-input-v3 and lavapipe.
The [unrestricted trial](desktop/tagging_tests.blood) failed at zero-based
iteration 13. After keyboard removal and an empty input listing the new
device sent Ctrl+K, café/Δ, Down, Ctrl+Enter, Escape without a readiness
wait. The initial reply said attached. No retry took place. One local
coffee draft remained. Catalogue get, both paths and API get agreed
on the wrong assignment at revision 5. The stored object was
`10288412022827387693:4` with tag `10288412022827387693:2` (afé/Δ).
The ordinary picker did not record its query. The server trace shows
both edges of the first text key before the first enable after activation.
It cannot establish which events were in a single client poll.

```text
[01:42:21.216783]  -> wl_keyboard#13.enter(1967, wl_surface#3, array[0])
[01:42:21.216796]  -> wl_keyboard#13.modifiers(1969, 4, 0, 0, 0)
[01:42:21.216821]  -> wl_keyboard#13.key(1970, 0, 1, 1)
[01:42:21.218914]  -> wl_keyboard#13.key(1971, 0, 1, 0)
[01:42:21.220996]  -> wl_keyboard#13.modifiers(1972, 0, 0, 0, 0)
[01:42:21.221019]  -> wl_keyboard#13.key(1973, 0, 2, 1)
[01:42:21.223117]  -> wl_keyboard#13.key(1974, 0, 2, 0)
[01:42:21.225581]  -> wl_keyboard#13.key(1975, 0, 3, 1)
[01:42:21.226197] zwp_text_input_v3#17.enable()
[01:42:21.226199] zwp_text_input_v3#17.set_cursor_rectangle(28, 51, 2, 26)
```

Replay the same five tests concurrently in the private SDK environment
with fresh binaries. Do not add sleeps or wait for the field before typing.

```sh
BLOOD_JOBS=6 BLOOD_NO_VERDICT_CACHE=1 blood test --tag desktop --show-output \
  -k "private replacement loss" -k "private editor" -k "missing Fibril" \
  -k "picker composition" -k "picker burst"
```

The other four tests passed. A separate diagnostic run matched all
eight probe rows to the saved IDs. These successes do not clear the
wrong-target blocker.

## Keyboard replacement after blur · sampled, live rollout on hold

Desktop tree `cbccaaf225a21e2636df9efc13e4dc975be0104c`, Linux x86-64,
Blood 0.0.26. On Fibril a516c59, preselecting afé/Δ before a scratchpad
hide and reveal followed by keyboard replacement and Return attached
that stale selection. The confirmation probe and editor API agreed on
the suffix ID at displayed revision 4 and stored revision 5.

The [five focused cases](desktop/tagging_tests.blood) passed once each
with both ordinary and diagnostic Fibril b4739d1. Without activation,
the suffix and empty queries followed by Down and Return cancelled.
After blur, Return on a previously selected suffix and a new suffix
burst also cancelled. The intact immediate chord attached with the
probe and cancelled on the ordinary build. All cancellations left
revision 4 before retry. All ten trials ended with one Inbox draft,
café/Δ at revision 5 and Foot focus restored. All five probe rows
matched the query and both opaque IDs on readback.

**Earlier control on b4739d1.** In the suffix case, prepend Ctrl+K to the replacement
keys while still omitting the initial c. The diagnostic build attached
afé/Δ on Down and Return. The probe, API and lookup agreed. This injects
a valid shorter query. It does not establish real input loss or explain
the earlier Strix mismatch. Keep the active-query case separate from
the verified focus-loss fix.

## Competing capture and copy recovery · observed locally

Desktop tree `dc0aa9fe8df4079485f7046cdf2f63207699fca6`, Linux
x86-64, Blood 0.0.26. A [private Sway trial](desktop/recovery_tests.blood)
opened 256 repeated Markdown sections, then another writer replaced
the stash. The losing edit and explicit retry both reported unresolved.
With the first window still open, copying its text into a separate pad
and reopening preserved the exact Unicode, line breaks and final edit.
The winning stash survived and Inbox remained empty. The missing-picker
trial also passed with Fibril 90baa574 after removing duplicate review
state. All 43 uncached tests, lint and CLI build passed. No clipboard
persistence claim after closing the owner or interaction with external
clipboard managers.

## Offline draft branches

Following `08b9871`, Blood 0.0.30 (`b47e811c`) ran the
[branch checks](marrow/replica_tests.blood) against the
[branch rules](marrow/replica.blood).

**Proved within bounds.** Assume one authorized draft, unique writer
and counter pairs, and immutable revisions. A branch tip is a revision
whose ancestors have arrived and which has no connected child. Replays
must retain one copy and all such tips, even when Trash competes with
an edit. The five deliveries are the original, two sibling rewrites and
two children of the first rewrite (Trash and a delayed edit). Blood
`verify` exhausted 32 arrival subsets and 160 transitions. Conformance
checked stored revisions and tips against independent presence rules.

**Observed.** An invented profile reopened with one selected saved note,
an active pad and a stash. After local Trash, the model retained the
delayed edit beside Trash. A reviewed decision naming both tips survived
replay and left the profile unchanged. A foreign draft, conflicting ID
and self-parent were refused. Temporarily discarding all competing tips
failed both checks at the expected branch assertions.

### Reviewed file exchange

Following `df84519`, Blood 0.0.30 (`b47e811c`, store `0a10e4f8`) checked
the [local caller](marrow/sync.blood) and [journal](marrow/store.blood).
Use [fresh disposable profiles](docs/transfer.md#sync-one-saved-history).

**Proved within bounds.** For the same five deliveries with all ancestors
included, [conformance](marrow/replica_tests.blood) exhausted 11 sets and
55 transitions. It checks the actual union, branch tips, replay of each
added row and preservation of the visible branch on conflict. Temporarily
choosing the first competing tip failed the preservation assertion.
This covers the finite model and its conformance paths. It does not
exhaust every ordering of local editor states or disk failures.

**Observed.** The [built CLI test](marrow/sync_tests.blood) carried a
two-revision draft between two real temporary profiles with different
local IDs. Repeated imports kept one mapping. Concurrent edits, Trash,
a delayed rewrite and an explicit two-parent choice produced the same
seven revisions after return. A changed file, a stale export or decision
and the wrong local ID refused. Reviews and files omitted the unrelated
notes, stash and active pad. Separate checks covered pre-promotion text,
fork writer separation, invalid graphs, changed journal parents and
full simulated disk followed by retry. The [Linux drill](marrow/store_tests.blood)
terminates the writer before and after committing one two-revision import.

No proof covers arbitrary histories, authorization, ID allocation,
replica persistence, editor coordination or delivery. Maximum files,
power loss during sync and automatic transport remain untested. Oath 0.7.4 targets
Blood 0.0.26 and BIR 32. No Oath result is claimed for this build.

## Offline release and divergent changes · observed locally

Marrow tree `d367610f36c9eaf17c399816bd0d3508757b13a9`, CLI tree
`401691f3ad291f39175a9d80132efb8245f28bc1`, Linux x86-64, Blood 0.0.26.
For Circulation’s `offline-01` trial, the retired fixture exporter
closed the 296-byte pair before editing source draft 1. The updated
selection no longer matched the approval. The consumer ran once on
Circulation’s released file. Byte comparison with the export passed
before and after. The consumer reconstructed the invented sender locally.
It reopened both journals, replayed the pair and refused both cross-edits
against revision zero. Both distinct revision-one notes and their common
history survived until temporary store disposal. The native test also
checked that the reconstructed source equaled the edited exporter and
the receiver had just two notes, no active pad and an empty stash.

The release decision belongs to Circulation. Identical bytes alone do
not establish which caller accepted them. The later source edit was
never transmitted. This covers a fixed lab pair and journal reopen,
not general synchronization, automatic conflict resolution or grants.

## Paired receive interruption · observed locally

CLI tree `6c2bd8a6204d698a8019a5fb39086c9890c60a7a`, Linux x86-64,
Blood 0.0.26. The retired lab command test checked the
temporary-store notice and unchanged payload on one native round trip.
An extra newline failed without success output. The command required
successful temporary directory cleanup before reporting success. Cleanup
failure and process termination during cleanup were not injected.

Marrow tree `4dd3238f1c0a0e7ebe164c4fd6a4ff76dff4886c`, Linux x86-64,
Blood 0.0.26. Both notes and receipts must recover together in the
disposable store. The earlier process drill killed
the real writer after staging all four commands and separately after
commit before reply. Reopening before-commit recovered the untouched
owner. After-commit recovered both rows and both receipts. Repeating
the delivery in either case left pond and willow at generation four.
Both pad kill cases also passed. These four scheduled kills do not
cover power loss or arbitrary interruption inside the storage engine.

## Frontmatter in authored text · observed locally

Marrow tree `787ba0f8658d9599cc295ab0864390b08d0cdeab`, Linux x86-64,
Blood 0.0.26. One [MemFs preview and publish](marrow/proposal_tests.blood)
put the draft header first and preserved the complete authored block
beginning with approval metadata, including two trailing spaces and a
final newline. The source journal recovered unchanged. This checks bytes
only. Interpretation by external Markdown readers remains untested for
this example.

## Interrupted proposal publication · observed locally

Marrow tree `76cb733ccf84f839d475951b87f4a32ce66fb679`, Blood 0.0.26,
Linux x86-64. The [native drill](marrow/proposal_tests.blood) killed a
[child](marrow/drill.blood) holding the writer lease after the shared
staging step twice and immediately after exclusive linking once. The
destination was absent before linking and complete after linking.
Each directory retained one complete staging sibling. Replaying the
original review through publish created the missing proposal, recognized
identical bytes after linking and refused an intervening outside file.
All three preserved the journal and the staging sibling. Only disposable
fixture teardown removed leftovers. No power failure, mid-write kill,
hostile directory changes or automated orphan cleanup were tested.

The native retry test refused absolute and relative symlinks to identical
bytes, preserving the link, target and source state. An independent
macOS arm64 trial on 1df97d6 with Blood 0.0.26 observed the same refusals
after a discarded CLI reply. Replacing the bounded no-follow read with a
following read in a disposable clone failed the intended exit assertion.

## Exclusive Markdown publication · observed locally

Marrow tree `6d9868199540b5052e9677a2dac78a12ddd587a7`, Linux x86-64,
Blood 0.0.26. The [publication checks](marrow/proposal_tests.blood)
assume a trusted stable directory with hard links. A four-byte SimFs
budget left no partial target or staging entry. MemFs confirmed that
identical retry preserved metadata and three different existing contents
were refused unchanged. A native disposable CLI capture produced a
129-byte root Proposal.md with a relative source and heading link.
The first publish reported created and the second matching_bytes.
No staging entry remained. This does not verify an external editor,
power loss, hostile parent swaps or cleanup after SIGKILL.

## Earlier reviewed proposals and selected pair · observed locally

Blood 0.0.26 on Linux x86-64, marrow tree
`3e7cd05dd24d1ab779035608352b6196c2e07189`, CLI tree
`f30d94bd7348c79aa3cbaaeb6e219c95a0abf659`. All 38 uncached
headless tests, lint and both builds passed with the Clang 23.1.5 warning.

The [proposal tests](marrow/proposal_tests.blood) require unchanged
approval before creating a file. They reject a fork, a changed target,
edited approval, traversal, a pad and restored text at a newer revision.
One disposable CLI exercise published multiline Unicode with trailing
spaces and refused repeat creation. Native tags and flags stayed local.
Assume trusted stable parent directories. No claim of atomic file
visibility, recovery from partial writes or power-loss durability.

The retired selected pair tests required exact
ordered bytes for IDs 1 and 3 under 384 bytes. Reordered, duplicate,
private and stale selections failed. A local file round trip preserved
two drafts, one edit and one prior version on replay, then refused a
stale competing edit. The receiver assumes a fresh exclusive disposable
profile. No batch atomicity, general import or transport claim.

On the Strix to beefmarchy run `selected-two-01`, Circulation 79f2896
delivered the 296-byte pair. Marrow f01d4bd ran receive once on the
original recovered hub output. Byte comparison with the sender fixture
passed before and after receive. Replay and stale refusal passed locally.

### Interrupted delivery · observed once

On 2026-12-29,
`cut-strix-1229-01` used Blood 0.0.26, Marrow `a507205`, Circulation
`444a66e` and Fibril `0d8de63`. The retired export and receive trial
used invented Inbox drafts 1 and 3 on one existing Tailscale route from
beefmarchy to Strix. The publisher was killed after creating the hard
link. A wrong receiver was refused with exit 3. After separate explicit
acceptance, both consumers read the same 296 bytes once each and exited
0. The Marrow replay preserved both independent
edits to draft 1 and reported that it needed review. It discarded the
temporary journals. This checks process interruption on one route.
Power loss, independent networks and import into a persistent profile
remain untested by this trial.

## Multiline editing and blank submission · observed

Desktop tree `76a4f2933b4d02ce652fd401ea39aac1f54d80c1`, marrow tree
`6a6e466a6878fcf9ec24b941979ccd2206338e1d`. Linux x86-64, Blood 0.0.26.
The [movement checks](desktop/movement_tests.blood) cover logical
columns across short lines, combining characters, a modified emoji,
CRLF, selection collapse, deletion and undo. [Both capture surfaces](marrow/session_tests.blood)
reopened whitespace after replacing earlier text and rejecting submission.
One [isolated Sway run](desktop/inbox_tests.blood) changed only the
selected draft of seven, then moved a Unicode line via Shift+End, cut
and paste. A blank submit followed immediately by typing persisted the
new stash while the window remained open with seven Inbox rows.
The initial small wtype keymap delivered minus and equals for the two
control chords. The fixture now supplies a Latin pangram. No visual
column claim for wrapped lines, tabs, bidirectional or wide glyphs.

## Earlier single-note transfer lab · observed locally

Only the exact reviewed Inbox version and destination may be exported.
Replaying the same selection after a receiver edit must leave one draft
and preserve the edit. This assumes one fixed request and two fresh
disposable stores. Linux x86-64, Blood 0.0.26, marrow tree
`f56a28a4a82e7e9591b2e232b5cf7950832f8672`, CLI tree
`3530f24170ad109e7ec9d67bef7c3ceac7f1fa17`.

[Examples](https://github.com/phren0logy/blood-marrow/blob/8bd5dc6/marrow/transfer_tests.blood) rejected destination and revision
drift, private rows, invalid bytes, overwrite and a nonempty receiver with
a competing capture. Two [fixture exports](https://github.com/phren0logy/blood-marrow/blob/8bd5dc6/cli/transfer.blood) matched
byte for byte at 145 bytes. Receive read the same file twice around an
Inbox edit and rejected a stale update. All 35 uncached headless tests,
lint and both builds passed with the Clang 23.1.5 warning. No network,
general import, crash between import steps or concurrent merge claim.

## Missing Fibril and native restart · observed

Once the local save succeeds, missing tagging executables and repeated
confirmation must leave exactly one readable Inbox draft. The
[restart trial](desktop/recovery_tests.blood) used Linux x86-64,
Blood 0.0.26, desktop tree `fe32f36245ce665b54708e5b2ce1cce561c7463b`
and Fibril 90baa57 on private Sway. Two profiles each received a
multiline Unicode capture and double Ctrl+Enter with both executable
paths missing. CLI readback showed the complete saved text at revision 0.

One profile stayed offline. In the other, restoring the API alone and
pressing R reached review with one untagged binding at catalogue revision
3. Restoring the picker and retrying attached sky at revision 4. In each
case the test killed Marrow after the status reply, started a fresh Inbox
process, opened the draft and appended one character. Readback showed
only ID 1, one edit, exact original history and an empty stash. This checks
restart after acknowledgement. It does not recover a pending chooser
across restarts or exercise a hung executable.

All 35 uncached headless tests, lint, CLI build, the two-CLI trial and
the focused restart trial passed. The Strix desktop hold remains separate.

## Burst preedit delivery · observed failure and negative control

The invariant for the integrated picker is an untagged draft at revision
4 during delivered preedit and after cancellation or commit, even with
Enter, Down, Enter, Enter during composition and two further Enters
afterward. Only a fresh Down and Enter may attach the reviewed result
at revision 5. A cancelled chooser must allow R to retry tagging on the
same saved draft. Assume one private Sway seat, one input method and
one focused text input at a time.

With Fibril 90baa574e689915b483c79144ec0b1e43fa14e69 the original
Ctrl+K, cafe and Down burst reproduced an unexpected cafe assignment
at revision 5 before the planned commit. The [ordered trace excerpt](desktop/ime_tests.blood)
shows the fourth input-method done before commit(3). No text-input
preedit reached the picker before Return. The fixture had counted the
final query cursor movement as a preedit response. This explains this
reproduction. No trace survives from the original cancellation failure.

The [seat fixture](desktop/seat_tests.blood) now records server events
only inside its disposable compositor directory. The test requires an
outgoing preedit with its done event, then the corresponding empty
preedit or committed text with done before further keys. It resends an
undelivered preedit once if the serial advanced. A missing delivery
fails the trial. The catalogue assertions are unchanged. The negative
control on b41b078 still attached cafe at revision 5 during confirmed
preedit and failed the intended assertion.

**Final observation.** Desktop tree `4be92fcd7acbe317acf15b8670a0a5cb864b66a7`,
Linux x86-64, Blood 0.0.26, Fibril 90baa57, optional text-input-v3 SDK.
All 36 uncached headless tests, lint and CLI build passed. With one
worker both picker tests passed. With eight workers all eight private
desktop tests passed. Each run used 20 burst and 20 paced profiles,
half cancellation and half commit. Half of each group cancelled the
chooser and retried with R before composing. Nine concurrent burst
trials resent an undelivered preedit from serial 3 at serial 4.
All 80 profiles retained revision 4 through repeated confirmation and
ended with the expected single tag at revision 5 after reselection,
one unchanged local draft and keyboard return to Foot.

These are sampled schedules using a protocol client and server debug
output. They do not show what a physical IME does after a stale serial.
A picker cannot guard composition it never receives. No product code
changed. The separate Strix assignment investigation remains open.
