# Preview a saved draft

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

## Supported blocks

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
