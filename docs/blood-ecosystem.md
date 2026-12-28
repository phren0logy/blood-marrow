# How the phren0logy Blood projects fit together

Each project has its own [Blood](https://github.com/anomalyco/blood) workspace
and verification workflow. Start with the one that solves your problem.

| Project | Owns | Works independently |
| --- | --- | --- |
| [Marrow](https://github.com/phren0logy/blood-marrow) | Draft text, edit history, local saves and recovery | Capture a thought, reopen it and send it to the Inbox without a tag service. |
| [Fibril](https://github.com/phren0logy/blood-fibril) | References, shared tags, search permissions and presentation | Organize links and files without copying them into a new editor. |
| [Avidity](https://github.com/phren0logy/blood-avidity) | Lexical retrieval, similarity, reranking and relevance evaluation | Rank supplied passages without a model, or rerank candidates with supplied token vectors. |
| [Affinity](https://github.com/phren0logy/blood-affinity) | Tokenization, model execution and numerical validation | Produce token embeddings without a search index. Independent validation of the experimental CPU model is still open. |
| [Circulation](https://github.com/phren0logy/blood-circulation) | Replication, reconciliation and retry of selected records | Reconcile offline histories. The application chooses what may travel and resolves conflicts. |

## From a draft to a search result

Save a renovation note in Marrow. If you choose to tag it, Marrow passes
Fibril a stable reference. A failed tag edit can be retried without saving
the draft twice. The tag grants no permission to read the note.

For a search such as “Who pays to move the sink?”, Fibril supplies only
authorized passages to Avidity. Avidity orders candidates before pagination.
Fibril rechecks access and source revisions before showing evidence.
Revoking access leaves the tags intact.

Ordinary search is lexical. The reranking demo uses supplied vectors.
Affinity can supply model outputs for ranking experiments. If a future
cross-encoder scores a query and a passage together, Affinity computes the
score and Avidity decides how it affects the order.

Replication is optional. A Fibril replica can receive a tag assignment
without receiving a local file path, a grant or a search index. A delivery
receipt records past delivery. The application still decides whether to
accept a proposed change.
