# #221 Supplementary material

[PR #221](https://github.com/neurostuff/ns-pond-ingestion-workflow/pull/221) · [Changes](Changes)

Many papers report their coordinates only in a supplement. An analysis there needs the main
text's groups, tasks and contrasts, so the supplement is **appended to the article's extraction**,
not kept beside it. Every stage that reads an extraction then sees one article.

## Starting point: anthonyangg/supplementary-extraction

[Anthony Yang's repo](https://github.com/anthonyangg/supplementary-extraction) (November 2026):
per-publisher scripts and a combined pipeline. It fetches full text from PMC, then Elsevier, then
Springer, downloads the supplements, reads them with Docling and pandas, and extracts coordinates
with a pandas port of ACE's table rules.

- **Routes:**
  - PMC: supplements from PMC's Cloud Service bucket (`pmc-oa-opendata`, each package's `media_urls`).
  - Elsevier: the full-text response's `<objects>`, fetched with the Article API key.
  - Springer: ESM files at `static-content.springer.com`.
- **Formats:**
  - `.docx`, `.doc` and `.pdf` through Docling, with OCR off. A Word table's caption is the nearest "Table N" paragraph before it.
  - `.xlsx` and `.xls` are read one table per sheet, the sheet's name as its caption; `.csv` with pandas.
- **Licence:** none, so all rights are reserved, and it can be neither vendored nor depended on.
- **Output:** the run summary committed in `c1f983c` covers 528 studies.
  - PMC never ran (an import error), and Springer refused every request ("premium feature").
  - Elsevier served 68 studies. 23 of them gave 821 coordinate rows, all from supplements.
  - Its PMC matcher falls back to "the next file of the same extension", which can attach the wrong file.

**Decision (James):** ns-pond's own code, crediting the repo in `NOTICE`. ns-pond already reads
the same PMC bucket (`PmcExtractor`). Its Elsevier client already parses the attachments, with a
public CDN URL. `pdf_engines` reads PDFs, and triage plus the extractor model replace the rule
extractor. What is taken is the knowledge: the routes, the types worth fetching, and the Word
caption rule.

## Design

```
download → supplements → extract → …
```

- **`supplements`** (default run): one artifact per article, source `""`. It lists from every
  route the article has (`supplement_routes`), fetches what can be read (`supplement_max_mb`,
  default 50), and reads it.
  - **pmc**: by PMCID. The newest package version is matched to the JATS
    `supplementary-material` hrefs by name; the JATS comes from a downloaded copy, else from the
    package. An href the package lacks is listed as such.
  - **elsevier**: the stored XML's `mmc*` objects, from `ars.els-cdn.com`, with the
    `e-component` label and caption.
  - **springer**: the stored JATS's ESM files.
  - **publisher**: links on ACE's stored page. These are whitelisted hosts and paths: Elsevier
    CDN, old ScienceDirect MiamiMultiMediaURL links (rewritten to the CDN), Springer ESM,
    `inline-supplementary-material-N`, silverchair, Wiley `downloadSupplement`, `/doi/suppl/…`,
    Frontiers files. A link elsewhere counts when its path says it is supplementary and names a
    readable file.
  - **Reading:**
    - PDFs together through `pdf_engines`;
    - `.docx` with one Docling converter, and `.doc` via LibreOffice first;
    - sheets and CSV as one CSV table per sheet, with the rows as text;
    - `.txt` as text.
  - **Passed over:** images, video, archives, and peer-review or reporting files. A file
    fetched twice under two names (PMC's copy of an Elsevier mmc) is read once.
  - **Outcome:** a transient host failure fails the article, so it is retried. "None" is OK.
- **`extract`** appends what was read (`services.supplements.append`).
  - **Text:** after the extractor's text, including its figure legends. Nothing before it moves,
    so caption, reference and link offsets hold. It goes under `Supplementary material`, one
    `Supplementary file k (name): label caption` block per file.
  - **Where:** the joined text goes under `cache_root/supplements/<article>/joined/`. The
    extractor's own text is kept as `base_text_path`.
  - **Tables:** `s<k>-<id>`, `table_number` None, `metadata.supplement = k`, and
    `metadata.table_label` "Table S3" (a supplement's own "Table 3" is the paper's S3).
  - **Payload:** `ExtractedContent.supplements` records each file's span, route, url and table ids.
  - **Fingerprint:** an article with no read supplement keeps its old fingerprint. With one,
    it is `fingerprint("extract", source, version, supplements.fingerprint, upstream=download)`,
    and the summary records `supplements_fingerprint` and `base_fingerprint`, which
    `current_extractions` checks against.
  - **Re-append:** when only the supplements changed, the stored extraction is appended to
    again without reading the download.
- **Downstream:**
  - **passages** reads the appended spans whole: the body ends at the legends or the first
    supplement.
  - **paper_parse** gives the appended material one `supplement` section, fills
    `ParsedPaper.supplements` and sets `ParsedTable.label` from `table_label`.
  - **create_analyses `_redundant`** keeps the main text's copy of a repeated table.
  - **refresh-text** skips supplemented texts.
  - **roles** cites supplement tables by `table_label`.
  - **space** reads the caption, then the main Methods. A supplement's own Methods line counts
    only in plain-text sources.
- **Provenance:** a supplementary coordinate traces through the `s<k>-` table id to
  `Analysis.metadata.table_metadata.supplement`, to `ParsedTable.label` and `raw_path`, and to
  `ParsedPaper.supplements[k]`. A first-class `ParsedTable.supplement` field would be a
  study_schema change, deferred (James).
- **Licences:** a supplement goes out under the decision sync already makes for its copy's text.

## Pilot (2026-11-16)

beast `/data2/james/supplements-20261116/`: a backup-API copy of the production catalog, the
sample's blobs, every stage under `ns-pond-ro`. 600 random synced articles of 69,190, seed
20261116. PDFs read with Docling (MinerU not in the pilot venv). Analyses by `nu-v21`.

| | |
|---|---|
| asked (a route) | 572; 28 no route (PDF-only) |
| listing any supplementary material | 238 (39.7%) |
| with a supplement fetched and read | 180 (30.0%) |
| files read | 290: PMC 171, Elsevier 97, publisher 22 |
| by type | docx 140, pdf 83, doc 35, xlsx 18, csv 8, txt 5, xls 1 |
| listed, not read | other types 77; JATS href not in the PMC package 49; HTTP 403 24 (publisher); review files 3 |
| supplement tables | 607 in 133 articles |
| passing triage | 216 (main text in the same articles: 242 of 489), in 88 articles |
| supplement analyses | 418, 3,074 distinct points, in 74 articles |
| points no main-text table holds | 2,756, in 71 articles |
| articles whose only analyses are supplementary | 16, none of which had analyses before |

Against the sample's baseline (2,083 analyses and 12,251 points in 458 articles), supplements add
**+20% analyses, +22% points and 16 articles**.

The same model re-run on the main text of the 152 analysed articles gave 633 analyses against
658 before and 3,240 points against 3,357, a drift of −4% that bounds the comparison's noise.

Checked against the source:

- In the six articles with the most new points, 937 of 946 new points are a row of their
  supplement table as read, and none is in the main text.
- Four of those articles were re-read from the original Word files with python-docx rather than
  Docling: 486 of 486 sampled new points are rows of their tables. Examples:
  - 39986617 (mmc1.docx, Elsevier): 186 points, test anxiety contrasts.
  - 22613776 (mmc1.doc): 93 points, controls and MDD patients, with no main-text table at all.
  - 33508891 (s001.docx, PMC): 92 points, n-back contrasts.
  - 23049832 (six .doc files, PMC): connectivity tables.

Not measured: prose coordinates in supplement text, MinerU, roles, space, sync, upload and the
27B record. The analyses predate the Word caption rule, which renames those tables "Table S<n>".

### Traps the pilot found

- **A catalog copy holds production paths.** Code that writes beside a recorded path writes
  into production whatever the config says. The first version wrote the joined text beside the
  extractor's, which put 165 new files under `ns-pond/source/` (removed, with James's OK). The
  joined text now goes under `cache_root`, and pilots run under `/data/james/bin/ns-pond-ro`,
  which mounts the tree read-only.
- **The scheduler re-runs a batch in halves when `execute` raises.** One bug that raised for
  every article with a PDF read every Word file 10–23 times.
- **Docling's Word converter cost seconds to build and was built per file.** It is now built
  once per process. Word reading is CPU-bound, at about 5 s a file.
