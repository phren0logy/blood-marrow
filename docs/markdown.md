# Write and preview Markdown

## Desktop editor

Open **Writing** in Quick Capture, Scratchpad or an
open Inbox note. Relay, Sonar and Press share these controls. On Mac use
Command in place of Ctrl.

| Shortcut | Action |
| --- | --- |
| Ctrl+M | Open or close the writing tools |
| Ctrl+B, Ctrl+I, Ctrl+E | Wrap the selection in bold, emphasis or inline code markers |
| Ctrl+D | Add a checkbox to the caret line or toggle its existing checkbox |
| Ctrl+J | Hide the surrounding controls for focused writing, or bring them back |
| Ctrl+P | Preview this document or return to its Markdown source |

With no selection, formatting places the caret between the markers.
Press the same shortcut again with the text still selected to unwrap it.
Ctrl+Z undoes a formatting or task change in one step. Each edit uses the
usual save path for this document. Opening the tools, changing focus and
folding sections leave the document unchanged.

In preview, click a heading to fold its section up to the next heading
of the same or higher level. Click a task to check or uncheck it. With
the keyboard, use ↑ and ↓ to bring a line to the top and Space to act on
that line. Home and End jump to the first and last visible lines. Scroll
within each group of twelve lines and use Page Up or Page Down to move
between groups. Esc returns to the source and clears the folds.

The local preview recognizes headings, bullets, quotes, checklist items
and triple-backtick or triple-tilde code fences. It shows pipe rows in
monospace and styles bold, emphasis and inline code when they occupy a
whole line. Mixed inline markup, HTML, image syntax and links stay literal.
Nothing opens or fetches a linked resource.

## Export an HTML preview of a saved draft

This turns one saved draft into a web page you can open in a browser. It does
not change the draft or publish anything.

Save the [disposable example](../README.md#try-a-disposable-profile) first and
use the same shell. The command takes the draft's ID and revision, shown under
`version.Inbox`. The first draft is 1 at revision 0. Keep the page in the
private lab folder.

```sh
(set -C && ./.marrow-lab/marrow --profile "$profile" preview-markdown 1 0 > "${lab:?}/swifts.html")
```

Open the local file only if the command succeeds. The shell creates the
file and can leave it empty or incomplete on error. Choose a fresh filename
for each preview. The HTML includes the selected body, including any
private text or URLs in it. It omits history, tags, flags and other drafts.
Marrow opens no viewer and fetches no resources.

The command checks the current Inbox revision when it reads the draft.
Exit 2 means invalid arguments. Exit 3 with `stale` or `missing_draft`
means you need to review the selection again. On exit 4, discard any
partial output and follow the [recovery guidance](weftbook.md#cli-outcomes).
The preview makes no edits and grants no approval. Use the separate
[proposal review](weftbook.md#review-and-publish-a-new-file) before publishing.

### Supported HTML export blocks

```markdown
## Evening count

- Check the roof
- Compare counts

| Bird | Seen |
| --- | --- |
| Swift | 3 |
```

Use one to six leading hashes followed by a space for headings. Start
flat list items with `- `, `* `, `+ ` or one to nine digits and `. `.
Ordered lists display consecutive numbers starting at one. Tables need
outer pipes, at least three hyphens per separator cell and equal column
counts. A mismatched row ends the table. Blank lines separate paragraphs.

This [block renderer](../marrow/markdown.blood) trims line edges for
display. It has no nesting, code fences, escaped pipes, alignment markers
or inline formatting. HTML, links and images appear as text. Use the saved
Markdown for exact spacing and line breaks. [Headless tests](../marrow/markdown_tests.blood)
compare emitted HTML and recovered profile state. They do not exercise a browser.
