# #190 Data sources

*Opened 2026-11-03. Frozen once merged. The system as it stands is described in
[Design](Design).*

The studies, consortia and repositories a paper's data came from (ADNI, the Human Connectome
Project, OpenNeuro) are linked to its analyses in neurostore
([neurostore#1909](https://github.com/neurostuff/neurostore/pull/1909)). That review moved the
rules for *finding* them in text out of neurostore: neurostore keeps each data source's metadata
under an id the client gives (`ukb`) and the links; ns-pond keeps the aliases, their tiers, and
the matching.

## What it adds

- **`ingest data-sources pull`** reads the curated TSV (`ingestion_workflow/data_sources/curated.tsv`,
  400 hand-reviewed entries) and pulls three catalogues: re3data, the SciCrunch registry (needs
  `scicrunch_api_key`) and the JPND Global Cohort Portal. Each catalogue's records go into
  `data_source_records`; the dictionary merged from them goes into `data_sources` and
  `data_source_aliases`, and the aliases' digest into `meta`.
- **The `datasources` stage**, last in the order, reads the text of each paper sync wrote and did
  not retract (the extraction triage judges, as `links` does) and records each data source it
  names with a status: `used`, `deposited`, `borrowed`, `mentioned`, `references_only` or
  `unsectioned`. Its fingerprint carries the dictionary digest, so a pull that changes an alias
  re-reads every paper; one that changes nothing re-reads none.
- **`ingest data-sources export DIR`** writes `data_sources.tsv` for neurostore's
  `manage data-sources load`, `paper_entities.tsv` (entity = data-source id) for
  `manage data-sources link-matches` (which links `used` by default), and `candidates.tsv`,
  the catalogue records that join no curated entry, for review.

The matcher is the one neurostore had (`scripts/data_sources/match.py` there), moved into
`data_sources/matching.py`: before the rules below, it found the same 18 matches on 99 local
papers.

## Decisions

1. **Pull is a command, not a stage.** Stages are per article; a catalogue is not.
2. **Only the curated TSV makes the dictionary.** A scraped record joins a curated entry by RRID,
   re3data id or a full name (or a curated `safe` acronym, which names one thing), never by its
   own acronyms, and adds only its ids and provenance. One that joins nothing is a candidate.
   Matched as entries of their own, the catalogues' records were mostly not data sources (below).
3. **A hit's sentence says how the paper names it.** `use` (its data came from it), `deposit`
   ("uploaded to / deposited on / available via / found in X"), `borrowed` ("the X protocol /
   pipeline / template / ROIs", "the paradigm from X", ICA networks of X) or `mention` ("datasets
   such as X"). A match is `used` when any hit in the abstract, Methods, Results or data
   availability is a use; else `deposited`, `borrowed` or `mentioned`.
4. **No hit inside a URL, and the acknowledgments only mention.** `human-brain-project` sits in
   ArtRepair's URL; funders are named in the acknowledgments.
5. **A catalogue record must name imaging and the brain.** re3data's "magnetic resonance" listing
   returns NMR chemistry databases (BMRB).
6. **The SciCrunch key travels as a header.** In the query string, requests puts it in every
   HTTPError message, and so into logs.

## How far a precise regex gets

On the production catalog, 2026-11-04 (`staging/datasources-20261104/`): 68,285 synced papers
with text, read in 14-22 min with 12 workers. Precision was read by hand on 100 random `used`
matches per row, each judged on every place the paper names the source (`hit_context.py`), not
the first hit. *Used* is strict: the paper's analysed data came from the source.

| run | dictionary | papers with a `used` match | precision of `used` |
|---|---|---:|---:|
| 1, as moved from neurostore | curated + 341 scraped entries | 11,439 (16.8%) | curated 51%, scraped-only 11% |
| 3, the rules above | curated only | 4,607 (6.7%) | **68%** (fresh sample) |

Run 1's curated sample, judged in full: 51 used its data, 14 deposited the paper's own data
there, 14 borrowed a protocol or pipeline, 9 used a template, ROIs or maps derived from it,
12 wrong. Its 100 scraped-only matches were mostly entries that are not data sources: SciCrunch
lists software, atlases, standards and institutions (Talairach Daemon, 1,798 papers; CAT12's
"Structural Brain Mapping Group", 1,395; DICOM; ICBM-DTI-81; MRC CBU; FMRIB), with synonyms such
as "Structural brain" and "Pharmacology".

The rules were written from that sample. On it they keep 50 of the 51 true uses and lift
precision to 85%; on a fresh sample from run 3 it is 68%, so 85% overstates them. The fresh
sample's 32 errors:

| | |
|---:|---|
| 10 | a protocol, pipeline or criteria phrased past the rules ("parameters consistent with those used in the HCP", "ENIGMA definitions", "the HCP FIX+ICA pipeline") |
| 7 | a template or atlas derived from the source (IXI's DARTEL template, HCP tract atlases, Mindboggle labels) |
| 5 | a deposit phrased past the rules ("publicly released as OpenNeuro Dataset", "available from the Radboud Data Repository") |
| 4 | another thing with the same name: HCP for hemiparetic cerebral palsy, ABCD as a card order, the "Münster Neuroimage Cohort", the Framingham risk score |
| 4 | an institution or tool (CABI, NITRC tools, NUNDA as a processing platform) |
| 2 | an example list in a review; a URL broken by a space |

Recall is not measured here: precision came first.

## What is left

- The errors left are a long tail of phrasings; each new rule fixes a few and was written from
  the cases it fixes. Reading the sentence of each hit with a model is the next step if 68% is
  not enough; the stage already keeps each hit's offsets and relation for that.
- Acronym collisions (HCP, ABCD) want the `context` tier, or the full name, for those entries.
- `candidates.tsv` (348 records) is the queue for growing the curated TSV.
