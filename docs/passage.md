# Review an append or prepend

This adds text at the start or end of a saved Marrow draft in two steps. The
first shows the exact result and changes nothing. The second makes the change
only if you give back the code from that review.

Start with the [disposable profile](../README.md#try-a-disposable-profile)
after saving draft 1 at Inbox revision 0, in the same shell. Use a private
terminal. The preview includes the account token, the added text and the full
resulting note. Keep the text you want to add separately until you have checked
the result.

```sh
printf '\nCount at dusk.\n' | ./.marrow-lab/marrow --profile "$profile" preview-passage append 1 0
```

Check the profile, action, draft, revision, exact insertion and resulting
note. The example should show `Swifts\nCount at dusk.\n`, the `roof` tag
and the original flag. Use `prepend` in both commands for an insertion at
the start. Include every desired space and newline in stdin. Marrow adds
no separator. The input must contain at least one UTF-8 byte, and the
resulting JSON note must fit in 1,048,320 bytes.

Only after approval, enter the reviewed 64-character lowercase digest
at the read prompt. It is the `digest` value at the end of the preview, without
the quotes. Send the identical text again.

```sh
read -r digest
printf '\nCount at dusk.\n' | ./.marrow-lab/marrow --profile "$profile" apply-passage append 1 0 "$digest"
./.marrow-lab/marrow --profile "$profile" draft 1
```

Check each command's exit status. The apply result should show revision 1.
Verify the saved note and previous history privately. The digest compares
the regenerated JSON `change` object with the reviewed one. It cannot
authenticate a reviewer. Apply uses the ordinary local edit transaction,
which rechecks account, Inbox membership and revision. No external note
is opened or written.

Exit 2 indicates invalid arguments or input. Exit 3 means the selection
is missing or the review no longer matches. Keep both versions and review
again. After exit 4 or a lost reply, reopen the draft and compare it before
retrying. A successful edit advances the revision, so repeating the same
command will refuse the old revision. Never substitute a newer revision
without fresh review. See the [caller tests](../marrow/passage_tests.blood)
and [local review rules](weftbook.md).
