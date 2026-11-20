# #228 Acquisition modality

`normalize` gives each acquisition's `modality` an `acquisition_modality` sidecar entry on a closed vocabulary. Before this, Neurostore filtered on the extracted wording lower-cased: a bare `mri` (1,011 papers), `other` (1,084 papers), and one-offs such as `ecog`, `electrocorticography`, `ct or mri` and `nasal pressure recording`.

## The vocabulary

study_schema's Modality, lower-cased, plus four values its `MRI` and `other` hide.

| value | parent | what it holds |
|---|---|---|
| `fmri`, `smri`, `dmri`, `mrs` | `mri` | the MRI kinds; `mrs` is MR spectroscopy |
| `mri` | | an MRI acquisition whose kind nothing decides |
| `eeg`, `meg`, `fnirs`, `pet`, `spect` | | the schema's values; diffuse optical (HD-DOT, EROS) is `fnirs` |
| `ct`, `ieeg`, `physiological` | `other` | X-ray CT; ECoG, sEEG, LFP and unit recordings; EMG, ECG, EDA, eye and pupil, pulse, respiration, movement |
| `other` | | an acquisition no rule names: TMS, Doppler, OCT, calcium imaging |

A wording that names no acquisition at all is *unmapped*: a BrainMap or Neurosynth database, a meta-analysis, sequencing, histology, microscopy, a simulation. A wording that names two modalities (`CT or MRI`) is *ambiguous*. Neither gives the acquisition a modality.

James chose the two open questions on 2026-11-19:
- a bare `MRI` is refined from the analyses' measures, and `mri` becomes a parent;
- `ct`, `ieeg` and `physiological` are added under `other`, and non-acquisitions stay unmapped.

## Bare MRI from the measures

A bare MRI takes `fmri`, `smri`, `dmri` or `mrs` when the measure types of the analyses that use it agree.

| measure | reading |
|---|---|
| BOLD, BOLD-derived, cerebral blood flow and volume, connectivity, decoding, RSA | `fmri` (ASL is fMRI in study_schema) |
| grey and white matter, thickness, area, other morphometry, and free-text lesion, susceptibility, relaxometry, myelin and MT measures | `smri` |
| diffusion | `dmri` |
| metabolites | `mrs` |

The extractor links every acquisition of a session to each analysis. So a measure doesn't count when another acquisition linked to the same analysis already has its modality. A grey-matter analysis linked to `[sMRI, ASL]` is the sMRI's, not evidence that the ASL is structural.

## Measured

On the production catalog (beast, read-only), 65,991 normalized records:
- **Bare MRI.** Of 4,022 bare-MRI acquisitions, 509 became `fmri`, 213 `smri` and 39 `mrs`. The other 3,261 stay `mri`.
- **`other`.** Of 1,917 `other` acquisitions:
  - 676 became `physiological`, 368 `ct` and 186 `ieeg`;
  - 279 are unmapped;
  - 354 stay `other`.
- **Pseudo-gold for the refinement.** Each acquisition the extractor labelled fMRI, sMRI or dMRI was relabelled `MRI` in turn. Where the measures decided, they matched the label:

  | label | decided | matched |
  |---|---|---|
  | fMRI | 44,463 of 50,949 (87%) | 100.0% |
  | sMRI | 7,552 of 52,958 (14%) | 97.0% |
  | dMRI | 2,234 of 3,276 (68%) | 93.2% |

  Most structural scans decide nothing because a functional analysis links them beside an fMRI acquisition.

Scripts and outputs: `beast:/data2/james/modality-norm-20261119/` (`modality_scan.py`, `corpus_check.py`).

## Not here

- **Neurostore.** `analysis_features` still reads `modality.value`. It must read the mapped `acquisition_modality` entry first.
- **study_schema.** Its vocabulary manifest needs an `acquisition_modality` entry with these values and parents.
- **Rollout.** The new module is part of the assign code, so every normalization is stale until `--refresh normalize` reruns.
