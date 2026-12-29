# How the phren0logy Blood projects fit together

These five projects help you write notes, search text or copy selected records
between devices. Start with one repository. Its build fetches the libraries
it needs. The projects use [Blood](https://github.com/anomalyco/blood),
an early-stage programming language.
None is ready for real notes. Use invented data and disposable folders.

| Project | What it is | What you can do with it alone |
| --- | --- | --- |
| [Marrow](https://github.com/phren0logy/blood-marrow) | A scratchpad with an Inbox | Capture text, reopen a saved draft and recover earlier edits offline. |
| [Fibril](https://github.com/phren0logy/blood-fibril) | A catalogue of tags | Tag files, links and drafts. Search the Markdown files you explicitly allow. |
| [Avidity](https://github.com/phren0logy/blood-avidity) | A ranking library for programmers | Put passages you supply in order, by shared words or by supplied vectors. |
| [Affinity](https://github.com/phren0logy/blood-affinity) | A model library for programmers | Turn text into vectors on your own processor, using model files you download. |
| [Circulation](https://github.com/phren0logy/blood-circulation) | A copying library for programmers | Bring copies of a history back into agreement after working offline, without a server. |

A **vector** here is a list of numbers that a language model produces to
represent a piece of text. Comparing vectors can match a question to a passage
that uses different words.

## What each project needs from the others

| Project | Required | Optional |
| --- | --- | --- |
| Marrow | None of the others | Fibril for shared tags, Circulation for a delivery trial |
| Fibril | Avidity and Circulation, downloaded by the build | Marrow as a source of drafts, Affinity in one local model program |
| Avidity | None of the others | Affinity, or any other source of compatible vectors |
| Affinity | None of the others | Avidity to rank the vectors it produces |
| Circulation | None of the others | Marrow and Fibril appear only in trials |

## Save once, then tag

Marrow saves a draft on your computer. If you turn on tagging, it then gives
Fibril a reference to that draft, made of an account token and a number.
The draft's text and Marrow's own tags are not sent. A shared tag grants no
access to the draft.

If the reply to a tag edit is lost, check whether the tag is already there
before retrying. Leave the saved draft alone.

## Search a selected collection

Fibril's [catalogue package](https://github.com/phren0logy/blood-fibril/blob/cc1ebce/fibril/package.blood)
uses fixed versions of **Avidity** for ranking and **Circulation** for its
record of tag edits. Fibril decides which passages may be searched and gives
Avidity temporary IDs for them. Before showing a result it checks access and
the source file again. Taking access away leaves the tags in place. Finding
a note in a search does not mean anyone approved what it says.

| Search method | Where your words and passages go |
| --- | --- |
| Words, the default | They stay inside Fibril. No model starts. |
| Local model, optional | To a separate program on your computer |
| Online, optional | To the service you configure, only when you ask |
| Local and online together, optional | To both, only when you ask |

The [picker guide](https://github.com/phren0logy/blood-fibril/blob/962cd6a/docs/picker.md#optional-local-search)
shows how to set up local model search. It uses a
[Rust program](https://github.com/phren0logy/blood-fibril/blob/962cd6a/lab/onnx/src/main.rs)
built on ONNX Runtime, a library for running models. This is temporary, until
a Blood library is as fast. A slower [Blood program](https://github.com/phren0logy/blood-fibril/blob/962cd6a/lab/worker/package.blood)
is kept as the reference. It uses **Affinity** to turn text into vectors with
a model called Late 0.6B, and **Avidity** to rank them with a method called
MaxSim. Affinity also has a separate scorer, MiniLM, that reads one plain
ASCII question and passage together. Neither program uses it.

## Exchange selected records

Circulation compares two copies of a history and passes on what is missing.
Its in-memory demo needs no network. Fibril's offline demo uses it to exchange
tag edits while file locations, access grants and excerpts stay on each side.
A separate trial carries two invented Marrow drafts. The receiving application
checks conflicts and permissions itself.

**None of these projects syncs in the background.** A local save, a delivery
receipt and acceptance by the receiving application are three separate events.
One never proves the next. Trials over a real network use
[Iroh](https://github.com/phren0logy/blood-circulation/blob/ec73e56/docs/iroh.md),
an outside connection library, through a separate adapter.
