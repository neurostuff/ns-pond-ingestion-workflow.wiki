# #229 Base-study modality

A `modality` stage gives every paper Neurostore knows a list of acquisition modalities for its base study. A Neurostore filter on base studies reads the list. Stacked on [#228](PR-228-Acquisition-Modality), whose vocabulary it uses.

## Why a base-study list

12,666 of Neurostore's 74,819 active group-level papers had no modality on 2026-11-19:
- 6,919 of them have no analyses at all, so no modality stored per analysis can reach them;
- 8,392 never reached sync, because ns-pond found no coordinate tables in them, so they have no record either.

James decided that a base study's modalities come from its study record when the record states one, and from a regex over its methods section otherwise.

**Why ns-pond decides and not Neurostore:** Neurostore holds full text for only 3,419 of the 12,666, and for just 202 of the 6,919 with no analyses. ns-pond has text for 11,553.

**Delivery** follows `datasources`: a TSV export that a Neurostore `manage` command loads. No new API is involved.

## The text reading (`services.methods_modality`)

- **Where it reads:** the methods section from `coordinate_space.sectionize`, cut at any reference list inside it. When no heading names a methods section, it reads the whole text.
- **When a modality counts:** at least 2 mentions. A generic MRI counts only when no fMRI, sMRI or dMRI does. Reviews aren't read.
- **Mentions that don't count** are those in sentences about:
  - a cited study;
  - the 10–20 electrode system;
  - a clinical EEG workup;
  - a receptor atlas (JuSpace);
  - TMS neuronavigation on an MRI template.
- **Patterns that don't count:** bare `EPI`, which fired on diffusion protocols, and scanner vendor names, which fired on PET tomographs.

## Measured

All measured on beast, read-only; scripts in `beast:/data2/james/modality-norm-20261119/`.

**Against records** (6,000 random uploaded papers whose records state an imaging modality):
- the detector predicts for 97.2%;
- 99.0% share a modality with the record;
- 85.1% have every predicted modality in the record, against 83.0% before the fixes.

| | fmri | smri | dmri | pet | spect | eeg | meg | fnirs |
|---|---|---|---|---|---|---|---|---|
| precision vs record | 96.6% | 87.7% | 62.1% | 75.4% | 69.6% | 72.0% | 84.1% | 88.0% |
| recall vs record | 94.3% | 53.6% | 96.4% | 95.0% | 90.7% | 95.8% | 99.2% | 97.8% |

These numbers understate precision. Of 20 disagreements read by hand, 9 were acquisitions the record had missed: DTI, amyloid PET and EEG sessions.

**Hand-check of 50 random gap predictions** (before the fixes):
- 41–43 had every predicted modality right;
- 47 had at least one right;
- the fixes then removed 5 of the 8 wrong predictions.

**15 random misses:** 12 aren't imaging papers (off-topic journal dumps, reviews, a cookie page), and the full-text fallback reads the other 3.

**Pilot** (786 articles on a catalog copy, run under `ns-pond-ro`):
- 451 of 586 gap papers (77%) get a modality, 56 of them from their own record;
- 199 of 200 record papers agree with their record.

Scaled up, that is about 96% of active group-level papers with a modality.
