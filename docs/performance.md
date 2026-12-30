# Inbox links at 1,024 notes

The desktop map asks for outgoing links on every draw and incoming links
when the backlinks panel is open. Mobile also uses these queries. A link
must connect two distinct displayed Inbox rows. Outgoing results follow
first mention, incoming results follow display order, and repeats count
once. A refused refresh must preserve both the rows and their links.

[Inbox](../marrow/inbox.blood) now parses each displayed note once when
building the snapshot. A temporary map resolves IDs. The snapshot keeps
two lists per row and two positions per distinct directed edge. Scanning
sources in display order makes the last incoming position sufficient to
detect repeated mentions. The lists stay separate from row equality so
another note can add a backlink without making the selection stale.
Archive and Trash skip indexing. There is no on-disk index.

## Observed bounds

[The Blood fixture](../marrow/scale.blood) records 1,024 edits and 1,024
submissions in one MemFs database transaction, then reopens the journal.
Each note names the next note in a ring, the first draft, the next note
again and a missing draft. This yields 2,046 directed edges. Each scan
asks for every row once on the same snapshot. Reopen includes journal
replay and snapshot construction. Setup precedes the timed loop.

Two alternating baseline and indexed pairs on an i7-13700K, Blood 0.0.26
(9278c48e), using dcdbfc1 with the same benchmark code. Each cell gives
the two run medians in microseconds per iteration.

| Workload | Baseline | Indexed |
| --- | ---: | ---: |
| All incoming queries | 20,107 / 20,972 | 7.49 / 11.43 |
| All outgoing queries | 806 / 818 | 7.29 / 9.08 |
| Reopen | 1,112 / 1,119 | 1,180 / 1,528 |

The separate profile includes setup, one reopen and both full scans.
It checks 2,046 results in each direction. Median wall time fell from
44.61 to 12.10 ms over three runs after one warmup. Instructions fell
from 599.14 to 112.12 million. Cumulative allocation counts rose from
98.5 to 100.6 thousand and buffer copies from 49 to about 2,100.
Allocated bytes and retained bytes were not measured.

Repeated queries benefit at the cost of more work on every Inbox open,
filter and refresh, even if links are never shown. Peak process RSS across
benchmarks was 9.7–10.0 MiB before and 9.9–10.1 MiB after. This does not
isolate retained index memory. The compiler warned about a known Clang
23.1.5 vectorization issue on both builds. Timings are observations on a
shared machine. They do not measure single-frame latency, disk I/O, long
note bodies, dense graphs, desktop interaction or crash recovery.

## Reproduce

Run from the workspace root. For the baseline, use dcdbfc1 with only
the same scale file added. Keep compiler, machine and flags identical.

```
blood test -k 'scale links'
blood bench -k scale_ --samples 7 --warmup-ms 100 --min-ms 100
blood profile marrow.scale_profile --alloc --runs 3
```
