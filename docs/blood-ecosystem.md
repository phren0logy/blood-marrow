# How the phren0logy Blood projects fit together

Use [Marrow](https://github.com/phren0logy/blood-marrow) to capture text,
[Hound](https://github.com/phren0logy/blood-hound) to build tagging and search
into an app, and [Circulation](https://github.com/phren0logy/blood-circulation)
to exchange selected records after working offline. All three use
[Blood](https://github.com/anomalyco/blood), an experimental programming
language. Use invented data in disposable folders.

## Save a thought

Marrow saves a draft locally before you choose what to do with it. You can
reopen the draft and recover earlier edits offline. When you add a shared
tag, Marrow identifies the saved draft by account token and draft number.
The note text and local labels stay in Marrow. If the reply is lost, check
the current tags before retrying. You do not need to save another copy.

## Find a passage

Hound brings three earlier projects into one workspace. Fibril became
**Tags**, Avidity became **Ranking** and Affinity became **Embeddings**.
The archived repositories preserve earlier revisions for existing callers.

The Tags module groups references to drafts, files and links. Ranking can match
words without a model. The Embeddings module turns text into vectors on a
local CPU. Vectors are lists of numbers that represent text. Comparing
vectors helps find passages with similar meanings. Retrieval combines word
and vector ranks. Context selects whole passages that fit a text budget.
The application decides which passages the reader may see. A tag grants
no access.

## Exchange only what you choose

Circulation compares histories, adds missing records and ignores exact
repeats. The application chooses what to share and how to handle conflicts.
Hound’s [Tags package](https://github.com/phren0logy/blood-hound/blob/main/tags/tags/package.blood)
uses Circulation for tag history.

In Marrow’s [tag transfer trial](https://github.com/phren0logy/blood-marrow/blob/main/docs/transfer.md#carry-one-fibril-tag),
you can carry the `radio` tag and its history, including possible earlier
names. The file excludes note text and tag assignments. Staging creates a
local file. Move it privately. Before releasing the file, the recipient
compares its digest with the sender over a separate trusted channel.
The recipient then reviews the tag separately before importing it.
