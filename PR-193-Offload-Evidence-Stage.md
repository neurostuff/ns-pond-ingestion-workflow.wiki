# #193 Offloaded evidence stage

*Opened 2026-11-04. Frozen once merged. Phase 3 of [Offloaded stages](Proposal-Offloaded-Stages),
stacked on [#192](PR-192-Offload-Record-Stage). The system as it stands is in [Design](Design).*

`evidence` runs through #192's bundle commands, with ev1-full (NuExtract3 + LoRA,
`jdkent/nuextract3-ns-evidence`) on LS6: `configs/offload/ns-ev1.json`, machine `ls6`.

## What it sends and what it keeps

- **Selection.** Articles whose `record` of the source is current (fresh, by #191's rule) and whose
  `evidence` of it is not. A skipped record makes a skipped evidence row, so the chain completes;
  an article with no current record is left out and counted.
- **Request.** `pondie_astra.evidence.prompt_of(record, text)`: the parse's text cut into numbered
  units, then the compact record. The bundle carries each request's `record_digest`, and keeps the
  full record in `records/<shard>.jsonl`, on ns-pond's side only (`push` leaves it out).
- **Pull.** Each answer is merged into that record (`pondie_astra.evidence.merge`: a cited unit
  becomes a span of the value's evidence, source `retriever`). The importer refuses the row when
  the article's record or the parse's text has moved since export.

## Parity

The evidence core (units, tagging, the evidence shape) moved from pondie's `evidence.py` into
pondie-astra unchanged, with `ns_ev1_bodies.py`'s request and `ns_ev1_merge.py`'s merge. On ns-ev1
shard s002, 406 of 500 papers whose text is still where the set links it rebuild the prompt and token
count production sent, and merging their predictions gives the `set-20261101-ev1` records exactly.
On the real paper 26klegjq7mhi (a test), the pulled evidence record equals the set's.

## Records reach ev1 with their keys sorted

Catalog blobs are content-addressed, stored with `sort_keys`, so the record export reads back has
its keys sorted. The 27B wrote keys in no fixed order (its training targets had none), so the
order ev1 saw in production cannot be rebuilt: of 300 production prompts, none survives the sort,
and none survives reordering by the 27B's template either. Lists keep their order, so citations
still land on the same values and the merge is unaffected. Records are sorted from here on (James,
2026-11-04); ev1's quality on key-sorted records is not measured yet.

## LS6

The machine entry (`settings_reference.yaml`) is the A100 partition with one GPU per job
(`CUDA_VISIBLE_DEVICES=0`; a 4B model needs one) and LS6's vLLM traps. Shards are 1,000 papers
with a 2 h limit, about a third of a GH200's rate. The SU rate in the example (3.0 per node-hour)
is to be checked against TACC's.

## Not done here

- A live run on LS6.
- Measuring ev1 on key-sorted records against the order it was trained on.
