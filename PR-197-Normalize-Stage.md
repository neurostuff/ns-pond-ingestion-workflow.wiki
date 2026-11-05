# #197 Normalize stage

Phase 4 of [Offloaded stages](Proposal-Offloaded-Stages): `normalize` runs in ns-pond, assigning each article against a saved fit from #196's library (`ingestion_workflow.normalization`). It is stacked on #196.

## What it reads and makes

- **Its input** is the article's fresh evidence record, or its record when evidence was skipped. A stale input is not normalized: the article waits until evidence catches up.
- **Its artifact** is the whole record with its `normalized` sidecars (tasks, conditions, groups' medical conditions, and contrast sets on `analyses[].name`). This is what `record_upload` (#195) sends.
- **Its run** is the fit plus the code that assigns:

  | run field | holds |
  |---|---|
  | `fit` | the fit's `fit_id`, which is its fingerprint |
  | `version` | `assign-` plus a hash of the assign code, the vocabularies and pondie's commit |
  | `model` | `taskcat + <embedding>@<revision>` |

  A new fit or new assign code is a new run, and every normalization made under the old one is stale. A rerun under the same fit is the run first kept (#191).
- **Without `normalize_fit_dir`**, the stage holds imports, as `record` and `evidence` do. An import is checked against the same input.

## Fit once, refit on request

`ingest normalize fit --out DIR` fits over every article's normalize input and prints the fit_id. Set `normalize_fit_dir` to `DIR/<fit_id>` to assign with it. `--refit-of FIT` records which fit a refit replaces. Nothing refits on its own.

From #196's measurement, a fit over 90% of the corpus with the rest assigned against it:
- task labels agree with a full refit 98.8% of the time;
- 78% of held-out contrasts get no contrast set, against 66% under a full refit;
- most of that gap is new sets that only a refit can form.

## Speed

Measured on beast with the real 100% fit, while the head fit was also running:
- One process takes 3.5–9 s per paper after a 42 s load. That's days for 65k papers.
- `normalize_workers` forks processes after the first paper has loaded the fit, so they share it. With 4 workers, 12 papers took 61 s.

## Blocker for upload: no study_schema accepts a normalized record

| study_schema pin | refuses |
|---|---|
| #196's (`b7efbdd`, study_schema#56) | the 27B records' legacy `category_normalized` and `age_unit_normalized` |
| main's and Neurostore's (`488e1ee`) | the `normalized` sidecars |

The record needs its legacy fields moved into sidecars, and Neurostore needs the same study_schema as ns-pond. Until then every record upload would be answered `422 SCHEMA`.

## Tests

`tests/pipeline/test_normalize_stage.py` has 8 tests on the real paper 26klegjq7mhi, with the library stood in for at its two calls (`describe`, `assign`). They cover:
- what is read;
- which run is recorded;
- a new fit;
- a rerun under the same fit;
- stale evidence;
- a failure;
- the workers.

254 tests pass on beast. The real fit was exercised by hand, as described above.
