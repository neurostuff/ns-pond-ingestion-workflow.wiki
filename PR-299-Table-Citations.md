# #299 Table citations

*Opened 2026-12-08. Frozen once merged. The system as it stands is described in
[Design](Design).*

The table extractor and its audit ([#297](https://github.com/neurostuff/ns-pond-ingestion-workflow/pull/297))
read a table with its caption and footer, and nothing else. So they cannot tell a table that
reports one seed's connectivity per region from a table whose "Frontal lobe" or "Right"
banners are only its layout. In the 2026-12-08 nu-v24 re-extraction, such tables came out as
one analysis per region or side. James's examples:
- base study 4kHtjyoEHWiy: Tables 1–4 split one motor contrast by region;
- Xhwf7HKBbV6N: "Frontal lobe / Temporal lobe …" banners became analyses;
- epSfHUoi3aac: Right/Left/Bilateral banners became analyses.

What the paper says of the table does tell the two apart ("Table 2 lists the regions whose
connectivity with the left amygdala seed …"). This change adds a `table_citations` stage that
records, for each extracted table, the sentences that cite it.

## Why a stage of its own

Adding the citations must not move any extraction fingerprint. If it did, triage, analyses and
everything after them would go stale across the corpus and force a full nu-v24 re-run.
- **A field on the extraction** would reach existing rows only through `--refresh extract`. That
  refresh keeps the fingerprint, so by the rule in `extract.py` it is always followed by
  `--refresh triage --refresh analyses`. The alternative is an `EXTRACTOR_VERSIONS` bump, which
  re-extracts everything.
- **Folding it into `references`** would bump `REFERENCES_VERSION`, re-run references, and make
  `links`, `sync` and `paper_parse` stale.
- **The stage** hangs off `extract` as `references` does: no network, no gate, keyed by the
  source of the extraction triage judges. Its fingerprint chains on that extraction's
  fingerprint, its `text_sha256` and its table count, and nothing else reads it.
  - `ingest refresh-text` records a new `text_sha256`, which makes the stage stale.
  - The table count is there because a `--refresh extract` that drops a table keeps the
    extraction's fingerprint.

James chose the stage on 2026-12-08. A stage that comes to read it, the audit first, adds this
stage's fingerprint to its own.

## How a citation is found

**By its link.** JATS (`xref ref-type="table"`) and Elsevier (`ce:cross-ref`) name the table's
id. They are placed as `references` places a bibliography citation ([#58](PR-58-References-And-Citations)):
sentinels around the element, the extractor's text builder re-run, and a diff onto the stored
text. A source whose markup links its tables fails without the markup file, as `references`
does. A result from the labels alone would otherwise stay fresh when the file came back.
- An id maps to the extraction's `table_id` through `sanitize_table_id`, the function the
  extractor named the table with. When that fails, the label the markup prints for the table
  is used.
- A publisher page's anchor (`href="#tbl2"`) is placed by its own text and the 40 characters
  before it, with the helper `read_html` uses.
- The tables an anchor names are what its own words cite, read with the table word before
  them. "Tables <a>1–3</a>" names three tables; in "Tables <a>1</a> and <a>2</a>" each anchor
  names one; "Supplementary Table <a>2</a>" names S2. Failing that, an anchor names what its
  target prints, else the number in its id.
- An anchor whose words hold no number ("Open in viewer", "View inline") is page furniture.

**By its label.** This covers PDFs and supplements, which have no links, and the citations a
link leaves out ("Tables 3 – 7" links only 3 and 7). A table's label is matched in the main text,
the text before any appended supplement.
- **Forms matched:** lists and ranges, roman numerals, "Table S3", "Supplementary/Suppl./Supp.
  Table 3", "Supporting Information, Table II", "eTable 1" and PLOS's "S1 Table". The pattern
  is built from `table_captions.LABEL`'s parts.
- **Where a list stops:** a list goes on only in the numerals it began with, so "Table 3, i.e."
  and "Table 2 and I think" name one table. A spaced hyphen after a singular "Table" ends it
  ("Table 2 - 5 participants").
- **A main table's label:** its caption's opening label, else the label its reader kept
  (`table_label` for JATS and Elsevier, ACE's `label`), else its number when it has no label.
  - A label the pattern cannot read ("Table A.1", "Table G.1") names no table. The number
    pubget and Elsevier read from it (1) would hand it the main Table 1's citations.
  - The PDF extractor numbers its tables by position, so a PDF table's number is not used.
- **A supplement table's label:** `supplements.table_label`, else its own caption's label.
  A supplement's "Table 2" is the paper's S2.
- **Left out:** a table's own caption, and printed rows (`|` or tab separated). A caption is a
  label opening its line as a caption opens: "Table 2. Regions …", "TABLE 2 | Regions …",
  "Table 2" alone, or the label followed by the table's own title ("Table 1 fMRI results …").
  "Table 2 lists the regions …" cites the table.

**The sentence** is the one holding the marker. `references` gives a marker just after a full
stop to the sentence before it. That rule is right for "cortex.[3]", but it handed a table's
label line, printed under its footer, to the footer's last sentence, so it is not used here.

Elsevier's text prints a table where it is cited, which can cut the citing sentence in two:
- "…Bremmer et al. (2001) . Table 1⏎[the table]⏎provides a comparison of pVIP peak coordinates …";
- "…are shown in⏎Table 1⏎[the table]".

A citation whose sentence was cut carries the other part: `continued` for the paragraph after
the table when it opens in lower case, and `begun` for the unfinished line before a label left
alone on its line.

## Measurements

**Sample.** The 600 triage-passing articles of the label-only baseline (`cite_find.py`, seed 7),
re-read late on 2026-12-08, with each table whose analyses hold points counted. Run with
`scripts/table_citations_coverage.py`, read-only. Both columns count the same tables, since the
baseline's rule is re-run in the same pass. nu-v24 analyses were still landing, so the counts are
higher than in the brief.

| Source | Tables | Baseline cited | Cited | By a link | By label only |
|---|---|---|---|---|---|
| pubget | 191 | 191 | 190 | 190 | 0 |
| PMC | 40 | 37 | 40 | 40 | 0 |
| Elsevier | 206 | 197 | 205 | 201 | 4 |
| ACE | 76 | 68 | 62 | 45 | 17 |
| PDF | 58 | 40 | 47 | 0 | 47 |
| Supplements | 329 | 148 | 180 | 0 | 180 |

**Found only here (66 tables).** These are citations the baseline's pattern cannot read
("Table III", "Supplementary Tables I–III", "Supp. Table 1", "Tables S1-S7"), and tables with no
label that a link reaches.

**Found only by the baseline (23 tables).** Each one read was a baseline false positive or a
table the text never cites:
- supplements (9): a supplement's own "Table 1" matched the main text's Table 1;
- ACE (7) and pubget (1): caption lines, on pages where readability dropped the link text
  ("(; see  for full results)");
- PDF (5): tables with no label, whose number is their position;
- Elsevier (1): an appendix "Table G.1", which the baseline read as Table 1.

**Precision.** 20 random (table, sentence) pairs from the final run were all right. An earlier
draw found Wiley's "Open in viewer" anchor, now page furniture.

**Left uncited.** 108 of the 329 supplement tables have no label. The paper cites them by their
file's name ("Supplementary Data 1"), which is not matched.
