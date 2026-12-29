# Search the local Inbox

On desktop, open **Notes** and choose **Search Inbox** or press Ctrl+F
(Command+F on Mac). Type text and press Enter. **Flagged** and **Tag**
narrow the same results. Choose **Inbox** to see all notes again.
Search covers the current text of Inbox notes only. Archive, Trash,
Capture, Scratchpad and earlier versions stay out of the results.

The command line uses the same matching rules and prints matching draft numbers.
First [create a disposable profile](../README.md#try-a-disposable-profile), the
folder that holds your drafts. Use the same shell, so that `$profile` is set.

Keep searches and results private. Other users of the computer may see
command arguments in the process list, and your shell may save them.

```sh
./.marrow-lab/marrow --profile "$profile" search 'café'
./.marrow-lab/marrow --profile "$profile" search '' roof
./.marrow-lab/marrow --profile "$profile" search '' '' flagged
./.marrow-lab/marrow --profile "$profile" search 'café' roof flagged
```

With only the README's `Swifts` note saved, the second and third commands
print `[{"id":1,"revision":0}]`. The first and last print `[]`, which means
nothing matched. A higher revision means you have edited the note since.

`search QUERY [TAG [flagged]]` requires all supplied filters to match.
An empty string skips that filter. The query matches a literal, case-sensitive
substring of current text, including Markdown. A tag must equal a complete
native tag. Neither filter normalizes Unicode. The last argument accepts
only `flagged` or an empty string.

On success, stdout contains one JSON array in displayed Inbox order, for
example `[{"id":3,"revision":0},{"id":1,"revision":2}]`. No matches gives
`[]`. The scan excludes previous revisions, removed rows, Quick Capture
and the active Scratchpad. It reads one local snapshot without calling
Fibril or opening linked files. A hit can go stale and grants no access
or approval. Check the profile and revision before acting. The separate
`draft ID` command also discloses history.

Invalid filters give exit 2, a missing profile gives 3 and a store or
output failure gives 4. Discard partial output on failure and follow the
[CLI recovery guidance](weftbook.md#cli-outcomes).
