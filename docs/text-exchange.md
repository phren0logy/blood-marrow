# Marrow as a text exchange

Catch the text now. Decide where it belongs later. A useful test is whether you can take a paragraph from an email, turn it into a quoted reply, then keep just the decision in Obsidian without losing your unfinished thought.

## Try it on the desktop

1. Leave a thought in Capture. Open Notes and choose **Bring in → Paste as new Inbox note** with an invented paragraph on the clipboard. **Resume Capture** takes you back to the thought.
2. Select the pasted note. Choose **Add Fibril tag…** if a shared tag would help. You can skip this step. **Filter by tag** searches local tags.
3. Choose **Copy & export → Copy as Markdown quote**. Review the result and choose **Copy result**. Paste into an unsent reply. Each line gets a quote marker. The original stays in Inbox. Use **Copy note text** for exact text instead.
4. For long-term writing, edit down to the decision and choose **Copy & export → Review proposal…**. Check the exact Markdown and destination before writing. Only you promote a draft in the source editor.
5. Archive when you're done. Archive keeps a local copy. [Circulation](transfer.md) can stage a separate handoff. Staging alone delivers nothing.

Clipboard history can retain text. Use only content you chose for that destination. The [iPhone trial](mobile.md) has a smaller set of actions.

## Local apps

Use the [offline guide](../marrow/guide.blood) in the same executable
that runs your commands. Run `marrow guide exchange` for stdin, profile
selection and size limits, `marrow guide formats` for the
[supported transformations](../marrow/text_exchange.blood), and
`marrow guide retry` for recovery. The guide needs no profile or window.
Read the reference as one LF-terminated line and the returned text as
bytes so trailing newlines survive.

### Connect two apps

For a one-off capture, send the selected UTF-8 bytes to `marrow receive`
and close stdin. After exit 0, pass the returned line unchanged to
`marrow text - checklist` on stdin. Check the second exit status before
using its output. The [Blood caller](../marrow/receive_tests.blood)
shows both steps in the test named “configured apps share request numbers”.

For a delivery that might need a retry, keep the selected profile, an
unused request number and the original bytes together until you get a
receipt. Use the same explicit `--profile` path on every attempt.

- **Two apps, one profile.** If a mail rule and a dictation shortcut
  both start counting at 1, each can mistake the other's delivery for
  a retry. Matching bytes return the earlier receipt. Different bytes
  give `conflict`. Coordinate numbers across apps or omit the number
  and check Inbox manually after an interrupted save.
- **One app, two profiles.** The configured profile is read on each
  invocation. A retry in a different profile can save another copy.
  Reading an existing receipt in a different independent profile gives
  `wrong_profile` with no text. Confirm the original profile before
  reading again. Keep the receipt intact.

### Bring in a JSON string

If a shortcut sends `"Café\nCall"` as JSON, use
`marrow receive --json < selected-string.json`. The Inbox note has two
lines, Café and Call. Plain `marrow receive` keeps the quotes and the
literal backslash and n. Choose the format explicitly.

Send one UTF-8 JSON string, up to 1 MiB including quotes and escapes.
The decoded text must also fit the saved note limit in `marrow guide exchange`.
Objects, arrays, multiple values and malformed JSON return exit 2 with
`invalid_json` on stderr. A blank decoded string returns `empty`.
Neither refusal creates a note or prints a receipt.

For retries use `marrow --profile "$PROFILE" receive --json 42` with
an unused number on the first attempt. Keep the same number and profile
for that delivery. Marrow compares the decoded text byte for byte, so
`"Caf\u00e9\nCall"` returns the same receipt as the example above.
Different text with that number returns `conflict`.

### Pass text to a JSON reader

For a local app that expects one JSON string, pass the receipt on stdin
to `marrow text - json --lines 2:2,4:5`. Use the same profile as the
capture. Marrow joins the selected lines in source order before encoding
them. Omit `--lines` only when the whole note belongs in the result.

Check for exit 0 before parsing stdout. Decode once to recover the text,
including any final line break. The output has no surrounding object,
receipt, tags or extra newline. Quotes and backslashes are escaped.
Treat the decoded text as data and review it before forwarding it.
For a missing line or stale receipt, discard the result and review again.

### If another app is saving

If `receive` exits 4 with `busy`, wait for the other save to finish
and check Inbox. Keep the original bytes. If you supplied a request
number, retry with the **same profile, number and text**. Changing the
number can create a second copy.

- If the same delivery already finished, you get its original reference.
- If another delivery claimed that number with different text, you get
  `conflict`. Review both inputs before starting a separate delivery.
- If the other save rolled back, the retry can create the note.

Without a request number, check for the note before saving again.
If the outcome is unknown, keep the input and follow `marrow guide retry`.

### Send part of a note

Run `marrow text "$ref" numbered` in a private terminal to see the
whole note with line numbers. Each row contains a number, a tab and
a JSON string. This makes tabs, blank lines and line endings visible.
To check a smaller selection, `marrow text "$ref" numbered --lines 2:3`
keeps the original numbers. Keep the preview local and use the same
reference for the outgoing copy.

Suppose a note has a private reminder on line 1, two decisions on lines
2 and 3, and contact details on line 4. After reviewing that revision,
use `marrow text "$ref" quote --lines 2:3` to prepare only the decisions
for an email. Use `marrow text "$ref" --lines 2:2` to keep line 2 and
its original ending. Both commands use the configured profile.

Count from 1, including blank lines. A wrapped screen row is still part
of the same line. Marrow checks the revision and selects the requested
lines before formatting. A missing line gives exit 2 and no text.
After an edit, review the new note and line numbers before retrying.
Omitting `--lines` exports the whole note.

If a private aside separates two decisions, select several ranges from
the same revision. For example, keep line 1 and lines 3 through 4.

```sh
marrow text "$ref" numbered --lines 1:1,3:4
marrow text "$ref" quote --lines 1:1,3:4
```

The preview shows 1, 3 and 4. The quote leaves out line 2 without adding
an ellipsis. Check that the excerpt still conveys the intended meaning.
Use commas without spaces and keep ranges in source order. Overlapping,
repeated or missing lines give exit 2 with no output, even when the first
range is valid.

### Format a checklist

For example, copy a list from an email and choose **Copy as checklist**.
Marrow turns `* [x] Book tickets` into `- [x] Book tickets` and
`2. Pack tent` into `- [ ] Pack tent`. It replaces one leading Markdown
bullet (`-`, `+` or `*`) or number and period followed by a space.
It flattens indentation. Choose **Copy note text** on desktop or `plain`
on the command line to keep the original layout.

Keep references local. Each identifies a profile, note and revision.
It grants no access by itself. The receiving app needs access to that
profile. For another device, use [Circulation review](transfer.md).
Shared Fibril tags travel separately.

Use output only after exit 0. Read diagnostics separately on stderr.
For exit 2 check input, for 3 check the profile and note, and for 4
check Inbox before retrying. Do not automatically run a downstream
action on empty or partial output. Review the recipient and content
before sending. A coding brief still contains untrusted text.

## Design direction

These are proposals. The comparison uses published documentation, without a usability study.

[Drafts Quick Capture and Share](https://docs.getdrafts.com/docs/extensions/share) offer two speeds. A single action catches text immediately. A second route lets you edit, tag or append before deciding. [Mac capture](https://docs.getdrafts.com/docs/extensions/capture-window), [Mail Drop](https://docs.getdrafts.com/docs/extensions/maildrop), [transcription](https://docs.getdrafts.com/docs/editor/transcription) and [scanning](https://docs.getdrafts.com/docs/editor/document-scanning) feed the same workflow. [Actions](https://docs.getdrafts.com/actions/) combine transformations with [system destinations](https://docs.getdrafts.com/docs/actions/steps/system), [file and service steps](https://docs.getdrafts.com/docs/actions/steps/services) and [automation](https://docs.getdrafts.com/docs/automation/mcp-cli).

Build toward three choices, with the same names and order in Relay, Press and Sonar.

- **Bring in.** Offer Save now and Review first from a Linux selection shortcut, Mac Services and iPhone Share. Later add selected email, transcripts and OCR. When appending, show the destination and exact change. Never replace an unfinished capture.
- **Transform.** Preview a quote, checklist, cleaned transcript or agent brief using selected text. Show original and result. Keep changes on the outgoing copy unless the user chooses to edit the note. If the selection disappears, stop.
- **Send to.** Remember useful combinations such as “Quote → email draft” and “Selection + chosen context → coding agent”. Show the recipient, exact content and any included Fibril context. Keep permission to include sources separate from tags. A prepared draft, a staged Circulation file and a confirmed receipt each need their own status.

On Linux, let a user register local tools that accept text on standard input. Keep commands separate from document bytes. A saved action can remember a destination and formatting, never unattended permission to publish, execute instructions in a note or share future context. Recheck the source, target and permissions before each handoff.

## Build order and acceptance

1. Share one Blood formatter across Notes, the command line and the phone. Keep plain bytes intact. Offer a Markdown quote, a task list, transcript cleanup and a coding brief. Every result is a copy. Retire desktop-only formatting.
2. Pair immediate Inbox paste with Review first. Show the incoming text before saving, with a way back that leaves Capture, Scratchpad and Inbox alone. Make the outgoing result readable before copying. Refuse stale sources.
3. Use revision-checked standard output as the local tool boundary. Make common transformations repeatable without giving a document authority to choose a program. Retain separate reviewed Obsidian, Fibril and Circulation operations.
4. Add platform input extensions and destination adapters only where a real host can provide the selected content and show the intended destination. Gate release on isolated host checks for cancellation, selection loss, stale revisions and retry. Keep device-specific gaps visible.
