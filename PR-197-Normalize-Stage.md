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

## The old normalized values are made again

The 27B's records carry the per-field normalizations that study_schema#56 replaced with sidecars:
- `groups[].age_unit_normalized`;
- `category_normalized` on every distribution (sex, gender, race, handedness).

#196's pin (`b7efbdd`) refuses them. So before assigning, the stage drops them and runs pondie's `apply_normalized`, which writes each field's `normalized` sidecar and replaces only entries it wrote before. This was decided 2026-11-04 ("just rerun the normalization, overwriting the old normalized values"). pondie's `apply_derived` runs first, replacing what the model answered in the derived slots, `groups[].is_healthy` among them (decided 2026-11-04: "is_healthy should be derived and not model generated"). The fit's medical step reads the derived flag, so a few "absent by flag" rows differ from out_all2 and from #196's measurements, which read the extracted one. `RENORMALIZE_VERSION` is part of the run's version.

On 200 real evidence records with the real fit, schema errors under `b7efbdd` went from 1,085 to 0, and none failed. 8 workers took 74 s.

**Still needed for upload:** Neurostore pins `488e1ee`, which refuses the `normalized` sidecars. Its pin has to move to `b7efbdd`.

## Tests

`tests/pipeline/test_normalize_stage.py` has 10 tests on the real paper 26klegjq7mhi, with the library stood in for at its two calls (`describe`, `assign`). They cover:
- what is read;
- which run is recorded;
- a new fit;
- a rerun under the same fit;
- stale evidence;
- a failure;
- the workers;
- the old siblings being dropped;
- derived slots replacing the model's answer.

254 tests pass on beast. The real fit was exercised by hand, as described above.
