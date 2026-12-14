# Changes

One record per change that is worth explaining: what it replaced, what it
measured, and the questions that shaped it. These are frozen once merged — the
pages describing the system as it stands are [Design](Design),
[Data safety](Data-Safety) and [Migration](Migration), and each change edits
those rather than adding a second copy of them.

| change | what it did | pages |
|---|---|---|
| [#11 Catalog refactor](PR-11-Catalog-Refactor) | replaced the six stage caches with one article catalog keyed on stable identity | [before](PR-11-Before) · [benchmarks](PR-11-Benchmarks) · [profiling](PR-11-Profiling) |
| [#29 Keep every table](PR-29-Keep-Every-Table) | stopped the extract stage filtering, and kept the caption and footnote with every table | — |
| [#51 Coordinate space from the text](PR-51-Coordinate-Space) | added a `space` stage that reads an unknown table's space from its caption, Methods and Results | — |
| [#54 Coordinates in prose](PR-54-Prose-Coordinates) | added `prose` and `resolve` stages that read coordinates written in the text and merge them with the tables' | — |
| [#58 References and citations](PR-58-References-And-Citations) | added a `references` stage: each extraction's reference list and in-text citations, placed in its text; pubget keeps superscripts | [measurements](PR-58-Measurements) |
| [#59 Text refresh](PR-59-Text-Refresh) | added `ingest refresh-text`, and rebuilt 381,005 JATS texts with their superscripts without re-running a stage | — |
| [#60 Crossref reference lists](PR-60-Crossref-Reference-Lists) | added a `reflist` stage: Crossref's list, named by OpenAlex, for sources that mark nothing and entries without DOIs | — |
| [#119 Search provenance](PR-119-Search-Provenance) | kept each `add --search` run in the catalog and added `ingest searches` to select its articles by provider | — |
| [#144 Corresponding authors](PR-144-Corresponding-Authors) | read each paper's corresponding authors and their emails from every source, one extractor per source | — |
| [#148 Structured authors](PR-148-Structured-Authors) | wrote each paper's authors with ORCID and OpenAlex ids, affiliations with ROR institutions, and correspondence | — |
| [#154 Crossref batched lookup](PR-154-Crossref-Batched-Lookup) | asked Crossref of many DOIs per query, packed by size, and saved the id lookup every 500 articles: 30× faster, resumable | — |
| [#158 Registry batched lookup](PR-158-Registry-Batched-Lookup) | read the registration checks' DOI records from one Crossref list query instead of doi.org one at a time: 11× faster, same decisions | — |
| [#167 Neurostore handoff and paper links](PR-167-Neurostore-Handoff-And-Links) | sent the text and licences to neurostore with one licence spelling, and added `links` and `linkprobe`: each paper's links, and whether its OSF and OpenNeuro data hold NIfTI files | — |
| [#189 MinerU PDF extractor](PR-189-MinerU-PDF-Extractor) | read every PDF with MinerU first, from the page image, and with Docling only what MinerU cannot read: 98% of ACE's coordinates on symbol-as-digit PDFs, against 15% | — |
| [#190 Data sources](PR-190-Data-Sources) | pulled data-source catalogues into the catalog and added a `datasources` stage naming the studies and repositories each uploaded paper used: a `used` match for 6.7% of papers, 68% of them papers that used the source's data | — |
| [#191 Runs and coverage](PR-191-Runs-And-Coverage) | kept each run made away from ns-pond in a `runs` table, added the `record`, `evidence` and `normalize` stages it imports into, and `ingest report coverage` | — |
| [#192 Offloaded record stage](PR-192-Offload-Record-Stage) | made the record run itself: bundles exported from the catalog, pushed to a cluster, submitted as Slurm jobs under an SU guard, and pulled back through #191's import | — |
| [#193 Offloaded evidence stage](PR-193-Offload-Evidence-Stage) | ran ev1 evidence the same way, on LS6, from each article's current record, merged back on pull | — |
| [#195 Record upload](PR-195-Record-Upload) | added `record_upload`: each article's complete chain sent to Neurostore as one record, with the runs that made it | — |
| [#197 Normalize stage](PR-197-Normalize-Stage) | ran `normalize` in ns-pond against a saved fit: each evidence record assigned, its run the fit and the assign code | — |
| [#221 Supplementary material](PR-221-Supplements) | added a `supplements` stage: each article's supplementary files from PMC, Elsevier, Springer and publisher pages, read and appended to its extraction; on 600 articles +20% analyses, +22% points | — |
| [#228 Acquisition modality](PR-228-Acquisition-Modality) | gave each acquisition's modality a closed-vocabulary sidecar: the schema's values plus `ct`, `ieeg`, `physiological` and `mrs`, and a bare MRI read from its analyses' measures | — |
| [#229 Base-study modality](PR-229-Base-Study-Modality) | added a `modality` stage: each Neurostore base study's modalities, from its records or else its methods text, for every paper Neurostore knows; 77% of the papers without one get one | — |
| [#243 Carry claims across a new parse](PR-243-Carry-Claims) | uploaded a new parse as a revision of the one neurostore holds, so a 27B record's claims follow it: 60% of the papers re-parsed with v23 need no new 27B run | — |
| [#258 Normalize stage v2](PR-258-Normalize-Stage-V2) | replaced #197's fit and contrast sets with task-design v4 per task and contrast identity assembled from the record: task right on 71 of 100 fresh tasks against 56, and every analysis keyed | — |
| [#261 Condition-linker fixes and the one Modality writer](PR-261-Condition-Fixes-And-Modality) | took pondie#36's condition-linker fixes and spelled out each item's abbreviations before triage: MONDO precision 95/110 → 130/132 and recall 95/183 → 130/183 on 280 graded items; and left `Modality` to pondie, in study_schema's spelling | — |
| [#286 Record regrouping](PR-286-Record-Regrouping) | measured how the 27B record regroups nu-v23's table sets and built corrective rows from the fixes worth trusting: row-run splits right where shared sets are a coin flip; 799 candidate rows, 26 of 28 judged better than nu-v23's answer | — |
| [#287 Table captions](PR-287-Table-Captions) | gave ACE and supplementary tables the caption printed around them when the reader dropped it: 5,783 of 6,054 captionless ACE tables and 4,799 supplement tables; one-peak splits 180 → 71 on the #286 tables re-asked | — |
| [#299 Table citations](PR-299-Table-Citations) | added a `table_citations` stage: the sentences citing each table, from the markup's links and the table's label, with no other fingerprint moved; a citing sentence for 205 of 206 Elsevier and 40 of 40 PMC coordinate tables, against 197 and 37 by the label-only baseline | — |
| [#305 One table reader for the audit](PR-305-Audit-Table-Reader) | made the table audit read tables through nspond_tables instead of its own parser, and audit every table nu could not read: about 10 coordinate tables (~770 locations) its parser saw no x/y/z columns in are now chosen; 6,605 tables newly chosen over 93,803 audited articles | — |

## Adding one

Whether a change earns a record is decided by
[AGENTS.md](https://github.com/neurostuff/ns-pond-ingestion-workflow/blob/main/AGENTS.md)
— roughly, architecture and measurements earn one; bug fixes and new flags do
not. This page covers the layout.

GitHub wikis are flat: a file committed at `Foo/Bar.md` is served at
`/wiki/Bar`, so directories buy nothing and page names are a single global
namespace. Hence the `PR-<n>-` prefix — without it, the second change wanting
a "Benchmarks" page would have nowhere to put it.

For a change that earns a record:

1. Add `PR-<n>-<Short-Name>.md` as the record, plus any `PR-<n>-<Topic>.md`
   pages it needs. Open each child with a breadcrumb back to the record.
2. Add a row to the table above.
3. Edit the living pages so they describe the system *after* the change.
   Records are frozen once merged; living pages are not.
4. Add the group to `_Sidebar.md`, which renders on every page.
