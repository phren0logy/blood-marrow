# How the phren0logy Blood projects fit together

Start with the repository for the job. Each has its own [Blood](https://github.com/anomalyco/blood)
workspace and checks. The five public projects build without access to the
private experiments repository. Use invented data and disposable profiles.

| Project | What you can do on its own |
| --- | --- |
| [Marrow](https://github.com/phren0logy/blood-marrow) | Capture text, reopen an Inbox draft and recover earlier edits offline. |
| [Fibril](https://github.com/phren0logy/blood-fibril) | Tag references and search Markdown files you explicitly allow, without an editor or model. |
| [Avidity](https://github.com/phren0logy/blood-avidity) | Rank supplied passages by words or rerank candidates with supplied token vectors. |
| [Affinity](https://github.com/phren0logy/blood-affinity) | Run CPU inference on supplied text with local model files, without a search index. |
| [Circulation](https://github.com/phren0logy/blood-circulation) | Reconcile offline histories and retry selected records in memory without a server. |
| Blood experiments (`blood-language-experiments`, private) | Run the starter and review cross-project trials. This repository maintains the shared guide. Its nested **Perfusion** lab checks synthetic WebGPU projections against Affinity’s CPU reference. |

## Save once, then tag

Marrow saves the draft locally. Its optional Fibril integration passes a
stable reference to a separate process. The body and Marrow’s own tags stay
local. If the attachment reply is lost, check membership before retrying
the tag edit. Leave the saved draft alone.
A shared tag grants no access to the draft.

## Search a selected collection

Fibril’s [catalogue package](https://github.com/phren0logy/blood-fibril/blob/cc1ebce/fibril/package.blood)
pins **Avidity** for ranking and **Circulation** for its operation journal.
Fibril chooses eligible passages, gives Avidity request-local IDs and checks
access and source revisions again before display. Revoking access leaves
the tags intact. A searchable note still needs a separate decision to count
as approved.

Word search runs in process. The [optional local worker](https://github.com/phren0logy/blood-fibril/blob/cc1ebce/lab/worker/package.blood)
pins **Affinity** for Late 0.6B encoding and **Avidity** for MaxSim ranking.
Affinity’s separate MiniLM scorer handles one ASCII query–passage pair at
a time. The worker does not use it. Online and combined searches require
explicit permission to send the query and selected passages to the configured
service. A word search never starts a model or sends text.

## Exchange selected records

Fibril’s offline demo exchanges catalogue operations while paths, grants
and excerpts stay local. A separate trial carries a fixed pair of invented
Marrow drafts through Circulation. The receiving applications check conflicts
and permissions themselves. Neither trial enables background sync. A local
save, a delivery receipt and acceptance by the receiving app are separate
outcomes. Circulation’s [Iroh trials](https://github.com/phren0logy/blood-circulation/blob/ec73e56/docs/iroh.md)
use a separate transport adapter. The in-memory demo needs no network.
