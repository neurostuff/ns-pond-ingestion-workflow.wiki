# #287 Table captions from the page and the text

nu-v23 names an analysis after the table's caption. If a table reaches it without one, or with only "Table S3.",
it often makes one analysis per row, named after the row's region. [#286](PR-286-Record-Regrouping) found 2,159
such one-peak tables (3+ sets of one point each). Of the 415 whose sets are named after regions, 62 had an empty
caption and 242 only the supplement placeholder "Supplementary file N (….pdf)". #287 gives tables the caption
printed around them. Measured 2026-12-04 on a `mode=ro` copy of the production catalog, every run under
`ns-pond-ro`. Beast work dir: `/data2/james/table-captions-20261204/`.

## Where captions are lost

The census counts tables triage passed (211,526), with the caption as `analyses` sends it (`src/census.py`).

| reader | empty | label only |
|---|---|---|
| ACE (ACE-parsed and html-scan) | 7,744 | 758 |
| supplement, MinerU | 9,437 | 177 |
| supplement, Docling | 8,934 | 7,289 |
| supplement, sheet | 79 | 1,041 |
| main PDF | 1,137 | 78 |
| Elsevier, pubget, PMC | 682 | 1 |

Each loss has its own cause:
- **ACE's parser** knows only some caption layouts, and its tables never went through `_caption_and_footer`. That
  function read only the tables ACE did not parse. PMC's appendix sub-tables (`<div class="caption">` under an
  "APPENDIX B." heading, PMC1679797) came out with nothing.
- **`_caption_and_footer`** matched a caption block up to its first closing tag. It kept "Table 2" of Springer's
  `<div class=Caption><span class=CaptionNumber>Table 2</span><p>title</p>`, did not open on Wiley's `<header>`
  or a class-less `<figcaption>`, and kept only the first paragraph of a footnote.
- **Supplement readers** leave the caption in the text. MinerU classifies it as a text block; Docling keeps only
  a Word caption's label. The paragraph sits just above the table's rows in the supplement's text.
- **Page-split MinerU supplement tables.** 6,333 of the 9,437 captionless MinerU supplement tables follow
  another table's rows. They are pieces cut at a page break and never joined (below); #287 leaves them alone.

## What #287 reads

- **ACE tables.** One with an empty caption or footnote takes what `_caption_and_footer` finds around its
  `<table>`, located by its figures (`_table_fingerprint`).
- **Markup.** A caption element is read whole: the last caption element before the table, joined to a label
  element just before it, or, when it is a label alone, to the text after it. A figure's legend is never taken. A
  footnote element is read whole.
- **Supplements** (`table_captions`). A table whose caption is empty or a label alone is found in the
  supplement's text by its first data rows. A header repeats from table to table, and matching it found the table
  before: in `dysfm3sjm7ai`, Table S5 was given S4's caption. From there the reader walks up past the table's
  printed block and blank lines, and takes the paragraph above when it opens with a table label. Another table's
  rows or prose give nothing, as does a caption another table of the same file already has. Only those tables'
  HTML is read; sheets keep their sheet names.

## Recovered

| tables | recovered |
|---|---|
| ACE-parsed, empty caption (6,054) | 5,783 (10 of them a label alone) |
| ACE-parsed, empty footnote (9,188) | 2,495 |
| html-scan (3,226) | 640 empty and 692 label-only get a title; 28 figure legends removed; 532 footnotes longer, none lost |
| supplement, Docling label only (7,289) | 3,718 |
| supplement, Docling empty (8,934) | 397 |
| supplement, MinerU empty (9,437) | 684 |

Checked by hand on random samples of 30 per reader. 271 ACE tables remain empty, mostly tables fetched from a
separate page. No label-only supplement caption took a title under another label.

## nu-v23 before and after

The model is nu-v23 (`/data2/models/nu-tables/v23/weights`, TP 2 on GPUs 2,3), with today's code. Each sample was
asked twice on the copy: once with the stored captions, once with the recovered ones (`src/prepare.py`,
`src/re_ask.py`, `src/compare.py`).

| sample | tables | one-peak tables | sets | points | same point set |
|---|---|---|---|---|---|
| ACE, #286 one-peak tables | 136 | 136 → 50 | 1,157 → 431 | 1,157 → 1,145 | 129 |
| ACE, 100 other papers | 275 | 3 → 3 | 884 → 805 | 4,802 → 4,809 | 261 |
| supplements, #286 one-peak tables | 45 | 44 → 21 | 385 → 186 | 414 → 408 | 42 |
| supplements, 100 other papers | 200 | 0 → 1 | 361 → 368 | 2,245 → 2,368 | 183 |

- **Grouping.** The caption fixes it where the one-peak split came from a missing result name. The 50 + 21 left
  are mostly real one-ROI-per-analysis tables, or tables whose caption names no contrast.
- **Points.** They change in 41 of the 656 re-captioned tables, both ways (`out/{ace,supp}-point-diffs.txt`).
  Most of the supplements' +123 are numbers invented from tables with no coordinates (canonical weights, network
  edges, scanner settings, (0,0,0) rows): a caption naming a result makes nu-v23 more willing to read numbers as
  points. There is one large real gain (a hand/finger table, 1 → 51), and there are losses (a 24-seed table
  read as 12).

## Page-split MinerU supplement tables

The supplements production run ([#221](PR-221-Supplements)) read its PDFs with `/data/alejandro/iw-supplements`
(c10e51b). That checkout has no `mineru_convert.continued`, which landed on 2026-11-19 and was extended on
2026-11-28. MinerU's middle JSON isn't cached, so the page condition can't be replayed. Run on the stored pieces
in a chain (`src/would_join.py`, `src/why_not.py`), today's `continued` would join 2,574 of the 6,333. It
misses:
- 706 that repeat the previous page's header;
- 1,371 whose first piece has no header it recognises;
- 1,314 with another header;
- 360 with a width or column-kind mismatch.

Joining them belongs to the MinerU reader, and the PDFs have to be read again.

## Refresh

No extractor or append version was bumped: that would make every ACE and supplemented article stale through the
LLM, as #254 avoided. The papers that change are listed for a targeted `--refresh`:
`out/refresh-ace.txt` (4,598) and `out/refresh-supplements.txt` (2,539).

## One label pattern, and Word captions by position (2026-12-07)

The trigger was `dtmaqepuixep` (base study eyGKqeFhd3nY), whose Word supplement labels its tables "Table ST1" …
"Table ST6". Every label pattern read "Table S" and then a digit, so all six came out uncaptioned, and
Neurostore named each "Supplementary file 1, table #N". Each caption rule held its own copy of the "Table N"
pattern, and every copy missed it.

- **`table_captions.LABEL`** is now the one pattern. It reads:
  - "Table 3", "S3", "S.3";
  - "ST3"/"SM1", where a second letter counts only as a capital before digits, so "Table states" is none;
  - Roman numerals, in lower case only up to four letters ("iii"), so "Table civil" is none;
  - a letter suffix;
  - the Supplementary, Supplemental, Suppl., Supporting, Additional, Online and SI prefixes;
  - "eTable 1", and PLOS's "S1 Table".

  `LABEL_LINE`, `CAPTION_START` and `LABEL_ONLY` derive from it. It is used by the Word reader, the text
  pass, `table_label` (which keeps a label as printed), set_roles' citing sentences, ACE's bare "Table N."
  line, and the PDF table ids (unchanged ids: a prefixed label still names no file).
- **Word captions** take the labelled paragraph since the table before, as they did. When there is none,
  they take the paragraph directly before the table (no picture between) when it can be a title: short, naming
  no table unless it opens as a caption, and not a note, legend, fragment, heading, sentence, ":" introduction
  or abbreviation list.
- **`READ_VERSION` 3.** The digest is stored when the supplements stage runs, so only files read again
  re-join their extraction.

Measured on a `mode=ro` copy of 2026-12-07 (`src/count_forms.py`, `src/word_replay.py`, `out/1207/`):
- **Text pass, newly recovered:** 4,470 PLOS "S1 Table" captions (314 in tables triage passed), 249
  two-letter "Table ST/SM/…" (17), and 679 "Table S.N", "SI Table" and "Supporting Table" (88). Nothing
  it recovered before is lost.
- **`table_label`:** 1,826 tables become "eTable N", 1,774 "S1 Table", 173 two-letter labels, 740 from a
  Roman number, and 219 "Table SN" from "Table S.N" and prefixed labels. A caption that calls itself
  "Supplementary/Supplemental/Supporting/SI Table N" keeps "Table SN" even when other files number
  their tables: 8,239 tables (1,281 passed) gain a label `main` left as file and position. They are mostly
  one file per table; repeated labels are the same table stored twice, or "(continued)" pieces (production
  catalog, `mode=ro`, 2026-12-08, `src/label_lead.py`). 112 plain "Table N" tables go from "Table SN" to
  file and position, because another file numbers the paper's tables as "eTable N" or "S1 Table". These
  are a protocol's, a CONSORT checklist's or a manuscript copy's own tables, and on `main` they named the
  real "S1 Table" twice.
- **Word replay** (Docling on 200 cached `.docx` files, 673 tables): `main` captions 427 tables, the branch
  576. Of the +149, 51 come from new label forms and 98 from the position rule. No caption `main` gives
  changes.
