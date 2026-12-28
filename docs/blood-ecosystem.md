# How the phren0logy Blood projects fit together

These five projects can be tried separately. Each repository has its own
[Blood](https://github.com/anomalyco/blood) workspace and verification
workflow. The integrations below are planned. Start with the project that
solves your problem.

| Project | Independent use | What you can try today |
| --- | --- | --- |
| [Marrow](https://github.com/phren0logy/blood-marrow) | Capture and edit drafts locally, even when tagging or sync is unavailable. | Run the CLI demo to see how saving a new capture differs from promoting an existing scratchpad draft. |
| [Fibril](https://github.com/phren0logy/blood-fibril) | Organize references to files, URLs, drafts and app objects without reading their contents. | Create, tag and find references in an in-memory catalogue. |
| [Avidity](https://github.com/phren0logy/blood-avidity) | Rank passages supplied by any Blood app. Lexical search will work without a model. | Run the score ordering and tie-breaking tests. |
| [Affinity](https://github.com/phren0logy/blood-affinity) | Turn text into token vectors for any embedding consumer. | Test matrix size and overflow checks. Model inference is still planned. |
| [Circulation](https://github.com/phren0logy/blood-circulation) | Reconcile append-only records between offline replicas. The app decides how to interpret changes. | Run the three-device demo and recovery drills. |

## One example

You save a kitchen renovation note in Marrow. You can stop there. If you
also tag it in Fibril, a failed tagging request can be retried without saving
another draft. Tagging grants no permission to read the note.

Ask “Who pays to move the sink?” and Fibril can send only the passages
you authorized to Avidity. Avidity ranks them by words or, optionally,
uses Affinity's vectors to compare meaning. Fibril checks access again
before showing the source. Revoking access leaves your tags intact.

Separately, Marrow or Fibril could use Circulation to exchange selected
draft revisions or tag changes. Each app keeps control of conflicts and
permissions. Local capture, tagging and search can all work offline.
