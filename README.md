# Marrow

Marrow is a scratchpad for unfinished text. It saves drafts on your computer,
moves one to an Inbox when you ask, and keeps earlier versions so you can go
back. Once built, it needs no account, server or network connection.

It is an experiment for people comfortable with a command line, and for
developers studying how a note editor can avoid losing text. It is written in
[Blood](https://github.com/anomalyco/blood), an early-stage programming language.

**Use invented notes and disposable folders only.** There is no general
release. Start with the command line program. The desktop window has been
tested on Linux and macOS in isolation, and its release is on hold. On Linux
with Wayland, it can fail to notice that a keyboard was disconnected
([Blood #11641](https://github.com/anomalyco/blood/issues/11641)).
See the [Linux trials](CLAIMS.md#linux-release-review--desktop-hold) and
[Mac offscreen test](CLAIMS.md#mac-offscreen-capture-and-tagging--observed-once).

## What stays private

- Marrow keeps your notes in a **profile**, a folder you name. It holds
  unfinished text, old versions and removed drafts. It is not encrypted.
- Saving to the Inbox is local. It never publishes a Markdown file, sends a
  copy or lets another program search the text.
- Trash hides a draft. **It does not erase the text.**

## Try a disposable profile

Use the newest official [Blood release](https://github.com/anomalyco/blood/releases),
including prereleases, as your installed default. You also need Clang 16 or later. The
finished program does not need Clang.

Run these from the root of this repository. The first command downloads the
packages Marrow uses. Stop if the second reports a change.

```sh
blood pkg fetch
git diff --exit-code HEAD -- package.lock
blood pkg fetch --frozen
blood build cli.main --opt 1 -o blood-marrow
```

Clang 23.1.5 can miscompile some loops at higher optimization levels, so this
uses `--opt 1`. For other builds on the Clang 23 line, use 23.1.8 or newer, or
point `BLOOD_CC` at another compatible compiler.

### Save a note

Use the same shell for every example below. `umask 077` keeps the new files
readable only by you. Stop on any error.

```sh
umask 077
mkdir -p .marrow-lab
lab=$(mktemp -d "$PWD/.marrow-lab/run.XXXXXXXX")
profile="${lab:?}/swifts"
./blood-marrow --profile "$profile" init
./blood-marrow --profile "$profile" apply <<'EOF'
{"Edit":{"base":{"Capture":{"generation":0}},"note":{"text":"Swifts","tags":["roof"],"flagged":true}}}
EOF
./blood-marrow --profile "$profile" status
```

`init` prints a random account token. Keep it private. `apply` reads one
command as JSON. In the `status` reply, check that `capture` shows generation 1
and the exact note above, and that `inbox` is empty. The note is saved, but
still counts as unfinished text.

### Send it to the Inbox

The `request` number is yours to choose. Use a new one for each new submission.

```sh
./blood-marrow --profile "$profile" apply <<'EOF'
{"Submit":{"request":9,"displayed":{"version":{"Capture":{"generation":1}},"note":{"text":"Swifts","tags":["roof"],"flagged":true}}}}
EOF
./blood-marrow --profile "$profile" draft 1
```

Expect these two replies.

```text
{"Saved":{"id":1}}
{"version":{"Inbox":{"id":1,"revision":0}},"note":{"text":"Swifts","tags":["roof"],"flagged":true},"history":[]}
```

Your note is now draft 1 at revision 0. Each edit raises the revision.
Repeating the identical submission returns ID 1 again. It does not create a
second draft. See the [CLI tests](marrow/main_tests.blood) and
[bounded replay proof](CLAIMS.md#proved-within-the-model).

## Work with the local library

```sh
./blood-marrow --profile "$profile" library
./blood-marrow --profile "$profile" search 'Swifts' roof flagged
./blood-marrow --profile "$profile" quick-open 1 0
```

`library` lists every draft by location. The [search](docs/search.md) should
return `[{"id":1,"revision":0}]`. `quick-open` takes that ID and revision and
prints only the current text, here `"Swifts"`. Use the same two numbers to
[preview the draft as a web page](docs/markdown.md) or to
[add text at the start or end](docs/passage.md).

To put a draft away, read `account` and `order` from `library`. Then run
`archive ACCOUNT ORDER ID REV`, or `trash` with the same four values. Both hide
the draft from search and keep its history. To bring it back, read `library`
again and use `return-to-inbox ACCOUNT ORDER ID REV` with the Archive or Trash
entry. It returns to the top.

If you installed an earlier desktop test build, do not open this profile with
it. Those builds predate these commands.

## Recover a local save

Check the exit code after each command.

| Exit | Meaning | What to do |
| --- | --- | --- |
| 0 | It worked | Read the reply. An empty search is also a success. |
| 2 | The command or its input was wrong | Correct it and try again. |
| 3 | Marrow refused, often because the draft changed | Read `library` or `draft ID` and decide again. |
| 4, or no reply | The result is uncertain | Reopen the same profile with `status` before retrying. |

- **A submission may not have finished.** Check `draft ID` first. If you retry,
  use the **same request number and the same displayed note**.
- **`stale` means you were looking at an old version.** Keep your text and
  compare. To edit a saved draft, use its current `Inbox` version as the `Edit`
  base. Never submit that Inbox draft again.
- **The profile looks damaged.** Keep it for recovery.

Each `apply` reads one JSON command up to 1 MiB. Every note needs `text`,
`tags` and `flagged`. For a longer working page, send `"OpenPad"` to open a
Scratchpad and read the active pad from `status`. Submitting a pad keeps its ID.

## Optional workflows

Try each of these in a disposable profile.

- [Back up and restore](docs/backup.md) a whole profile. The backup includes
  removed drafts and unfinished text.
- [Copy selected drafts](docs/transfer.md) to another profile, with a review
  on each side.
- [Create a Markdown file from a draft](docs/weftbook.md#review-and-publish-a-new-file)
  after checking the exact text. Let only one person or program choose file
  names in a folder. [Exit 4](docs/weftbook.md#cli-outcomes) can mean the file
  is already visible.
- [Replace one passage](docs/proposal-edits.md) in a Markdown file already
  marked as a draft. Marrow keeps the previous file for recovery.
- [Try the desktop window](docs/trials.md) in an isolated session. It has
  [three layouts](docs/trials.md#choose-a-desktop-layout) and can
  [show linked drafts and review a new file](docs/trials.md#browse-linked-drafts-and-review-a-proposal).
  On Linux it needs Clang 19 or later, because the
  [desktop package](desktop/package.blood) builds C code from Blood's `ui` package.
- [A tray icon for the Omarchy desktop](docs/tray.md), a
  [keyboard launcher](docs/private-launcher.md) and a
  [phone library](docs/mobile.md) are separate trials.

## Where other projects fit

Marrow does not need any of these.

- [Fibril](https://github.com/phren0logy/blood-fibril) is a catalogue of tags
  for files, links and drafts from different programs. Marrow's desktop window
  can [give it a reference to a saved draft](docs/trials.md#confirm-a-shared-tag).
  The text and Marrow's own tags stay here. If the reply is lost, check whether
  the tag is there before retrying it. Never resubmit the draft. You can
  [test this recovery](docs/trials.md#fibril-editor-recovery) with both
  command line programs.
- [Circulation](https://github.com/phren0logy/blood-circulation) is a library
  for exchanging selected records between devices. A separate
  [two-note trial](docs/trials.md#selected-note-transfer-lab) can use it.
- Weftbook is a separate set of rules for handling shared notes. Its repository
  needs permission to open, so the
  [rules Marrow follows are written here](docs/weftbook.md).

See [how the five Blood projects fit together](docs/blood-ecosystem.md).

## Check your copy

The [workflow](workflow/main.blood) checks the code, runs the tests that need
no window, looks for style problems and rebuilds `blood-marrow`.

```sh
blood run workflow.main -- verify
```

Without Clang, run `blood check` and
`blood test --engine vm marrow/owner_tests.blood` once the packages are
downloaded. This runs eight tests of the saving rules. The larger Inbox proof
exceeded the step limit in this mode.

[Design and ownership](DESIGN.md), [evidence and gaps](CLAIMS.md) and
[contributor instructions](AGENTS.md) cover the experiment and its limits.

## License

[MIT](LICENSE) © 2026 Andrew Nanton. The bundled Blood skill carries its
[own MIT notice](.agents/skills/blood/LICENSE).
