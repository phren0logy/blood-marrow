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

Run the single `marrow` executable directly. Pass text on stdin, separate
from command arguments. Both commands use the initialized profile named in
`~/.config/marrow/profile`. Supply `--profile /absolute/path` before the
command to select another. Neither command opens a window.

- **In** — Run `marrow receive` with nonblank UTF-8 on stdin. Close stdin.
  Read one reference followed by LF on stdout. Allow up to 1 MiB of input.
  The encoded note must also fit within 1 MiB minus 256 bytes.
- **Out** — Pass the reference as one argument to `marrow text REF`, or
  write it to stdin for `marrow text -`. Append a format if desired.
  Read stdout as bytes so trailing newlines survive.
- **Retry** — For a retryable save, use `marrow receive REQUEST` with a
  unique unsigned 64-bit number per delivery. Keep that number and the
  exact input together. Retrying after an edit never grants access to
  the edit through the old reference.

| Format | Output |
| --- | --- |
| `plain` (default) | Original text including spaces and line endings |
| `quote` | Each line prefixed with `> `, keeping its original LF, CRLF or CR ending |
| `checklist` | One Markdown task per nonblank line, keeping checked and unchecked boxes |
| `clean` | Trimmed nonblank lines joined by a space |
| `brief` | JSON-quoted context and a blank task for you to fill in |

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
