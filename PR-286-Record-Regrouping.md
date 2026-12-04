# #286 Record regrouping of table coordinate sets

The 27B record model reads each paper together with the coordinate sets nu-v23 extracted from its tables, and
sometimes regroups them. It gives one set to several of its analyses, or makes one analysis of several sets.
This PR adds the scripts (`scripts/regrouping/`) that measure how often that happens and whether the record
is right. They also build corrective training rows for the table model from the fixes worth trusting.
The investigation ran on 2026-12-04; it changes no stage.

Everything was read-only. The production catalog was opened `mode=ro` and the beast runs went through
`ns-pond-ro`. No model ran: nu-v23's answers are each paper's stored `analyses` artifact, and its input was
rebuilt from the extraction, the metadata and `CreateAnalysesService._serialise`. Claude subagents judged two
samples, 88 cases in all, against the paper and the table rules (the v23 dataset's `FIX_BRIEF.md`). A script
found every quote they cited verbatim, 234 of 234. Beast work dir: `/data2/james/record-regrouping-20261204/`.

## Definitions

A record links coordinate sets (parse keys) to its analyses in two ways: `coordinate_sets[].analysis`, and
`analyses[].source_table_analysis`. Both are counted.
- **Undersplit:** one set owned by 2+ record analyses. Each owner's evidence quotes some of the set's
  coordinates (three consecutive numbers in a quote, as the atlas's `peak_owners` reads them), which gives
  the shape:
  - `partitioned`: each point quoted by one owner at most;
  - `shared`: no point quoted by one owner alone;
  - `mixed`: some of each.
- **Oversplit:** one record analysis owning 2+ sets.

## 1. Frequency

52,355 papers have a record that read their current parse. Another 21,399 records read an older parse and
were skipped. These papers hold 342,737 coordinate sets: 264,511 from tables and 78,226 from text. 47,012
sets (13.7%) have no record analysis; that is the atlas's "record does not name the analysis".

11,423 papers (22%) have at least one regrouping.

| case | sets / analyses | points | papers |
|---|---|---|---|
| undersplit, table, partitioned | 3,898 sets (3,475 in contiguous row runs) | 29,129 | 2,095 |
| undersplit, table, mixed | 3,141 | 28,959 | 1,883 |
| undersplit, table, shared | 8,471 | 91,649 | 4,323 |
| undersplit, text (all shapes) | 1,985 | 6,181 | 1,460 |
| oversplit, sets from one table | 483 analyses | 8,106 | 294 |
| oversplit, across tables | 1,108 | 24,795 | 488 |
| oversplit, a table set + a text set | 1,195 | 9,981 | 803 |
| oversplit, text sets only | 3,319 | 10,028 | 2,152 |
| oversplit, undoing ns-pond's own sign split | 221 | 2,753 | 111 |

Undersplit sets go to 2 owners in 10,359 cases, 3 in 3,119 and 4+ in 3,962.

The record names the parts of a split `<set name> (<qualifier>)`: 3,699 of the 3,898 partitioned sets, and
5,579 of the 8,471 shared ones.

Shapes found by reading the 60-case design sample (stratified):
- a label column whose value changes (group, emotion, measure, modality) that nu-v23 read as one block: 17;
- per-test statistic columns: 5;
- printed row-group headers: 3;
- anatomy or hemisphere headers: 7;
- continued tables: 2;
- a table restating another table: 5;
- one printed row set reported for several results (F test with post hoc, conjunction): 4;
- record-invented splits: 9 (it splits one result by region or peak);
- record-invented merges: 8.

## 2. Is the record's regrouping right? (60-case design sample, judged against the paper and FIX_BRIEF's rules)

| stratum | record matches paper (yes / partly / no) | nu-v23 right by the rules | the record's fix right by the rules |
|---|---|---|---|
| undersplit, partitioned in row runs (16) | 11 / 5 / 0 | 2 | **11** (1 partly) |
| undersplit, shared (14) | 3 / 5 / 6 | 5 | 3 (2 partly) |
| undersplit, mixed (8) | 2 / 6 / 0 | 0 | 1 (6 partly) |
| oversplit, one table (14) | 6 / 3 / 5 | 2 | 6 (2 partly) |
| oversplit, across tables (8) | 4 / 3 / 1 | 3 | 2 |

So the record is not more accurate everywhere. Where it splits a set into row runs, each analysis
quoting its own rows, it is usually right and nu-v23 usually wrong. Where it shares one set among several
analyses, it is wrong as often as right.

Right, for example:
- `odkcuqueoin3` t0020: "Young vs Elderly" with rows "Anger" and "Fear" becomes two analyses;
- `5drahg6x57an`: +ExtBeh / +FSIQ regressors;
- `n4d4itwa57bt`: Surface Area / Volume / Thickness;
- `lqsrsllyfeq5`: MEG / fMRI.

Wrong, for example:
- `7336baecfnir`: ROI centres split per fusiform ROI;
- `hz2xnynkomoa`: a fALFF set split into one analysis per region;
- `o7tu7av2itv5`: an R/L hemisphere split;
- `fpzzub7ocstw`: weighted centres merged with peaks;
- `4o3e5szuhm5y`: nine subjects' maxima, fMRI and EEG, pooled into one analysis;
- `hi4vb5nxqjw6`: MAIN TDC merged with MAIN MALE.

## 3. Corrective training data

**Trust rules** (`select_trusted.py`). A table passes when the corrected answer keeps exactly nu-v23's
points, every point is printed on one serialised line, and every fix passes its rule:
- **split:** a partition in one contiguous run of rows per analysis; each qualifier printed in the table,
  caption or footer; every analysis gets points; no qualifier naming a brain region, a lone hemisphere or
  a threshold tier.
- **merge:** adjacent sets whose names differ only by anatomy, hemisphere or a cluster/peak number; no
  numbered seeds.

**Validation:** a fresh blind sample of 28 trusted rows, papers not in the design sample. Judges saw nu-v23's
answer and the corrected one as A/B, in random order.

| | correction judged right (yes / partly / no) | nu-v23 right (yes / partly / no) | correction better |
|---|---|---|---|
| splits (20) | 15 / 4 / 1 | 0 / 11 / 9 | 19 of 20 |
| merges (8) | 5 / 3 / 0 | 0 / 1 / 7 | 7 of 8 |

The "partly" verdicts are mostly about other things on the same table: missing empty blocks (rule 6), an
omnibus F test the record left out, a misnamed block. The one "no" is a table with three per-test
p-value columns, where rule 4 wants three copies of every point.

A second, independent check: 353 split candidates are tables v23 already trains on (curated labels).
Against those labels the record's grouping beats nu-v23's in 52 of 88 trusted tables and loses in 35.
- Of the losses read: two were curated labels that missed a printed Direction or Measure column (the
  record is right); two were real record errors.
- One record error was a threshold-tier split; the rule now excludes those.
- The other was a partial split of a side-by-side group table; that case still passes the rules.
- The untrusted candidates lose more often than they win (58 better, 107 worse), which is why the rules
  matter.

**Size:** 884 tables pass. The candidate set holds 799 of them: 764 splits and 35 merges, turning 2,523
analyses into 4,075 over 13,057 points. That is 2.4% of v23's 32,971 rows. Held out:
- 81 tables that are already v23 curated rows, whose curated target the correction would contradict
  (review case by case);
- 4 from nu-v23 benchmark papers.

**Expected effect:** not measurable without training.
- v23 already trains on 81 such tables and still under-splits them, so the pattern is under-learned
  rather than unseen; volume and upweighting are the levers.
- The pattern covers at least 3,898 of 264,511 production table sets (1.5%), in 2,095 of 52,355 papers
  (4%).
- On the atlas, these are the shared sets whose peaks the export now divides by evidence quotes (51,473
  "given to some" peaks). With the table model splitting them, each contrast would get its own Neurostore
  analysis.
- Measure before adopting:
  - hold out ~150 candidate rows by paper as a "label-column grouping" eval (v23 fails these by
    construction);
  - check the sealed nu-v23 bench (94.8% grouping) and the lure set for regressions.
- Not usable yet: the shared sets with per-test statistic columns (rule 4; 5 of the 14 shared cases in the sample).
  The target needs each column's statistic per copy, which the record does not give; that needs its own
  builder or a re-read.

## Candidate set (beast `/data2/james/record-regrouping-20261204/candidate-set/`)

- `record_regroup.jsonl`: 799 rows in the v23 dataset's fields (`article_id`, `source`, `table_id`,
  `title`, `abstract`, `caption`, `footer`, `coordinate_space`, `table_serialised`, `n_analyses`,
  `target_json`, `origin` = "record-regroup", `kind` = "coordinates", `n_tokens`).
  - Input as the analyses stage builds it (production checkout eb690735 `_serialise`, metadata
    title/abstract).
  - `n_tokens` = document + target + 114, the median offset on 300 v23 rows (range 111–118).
  - 11 rows exceed 6,000 tokens.
- `record_regroup_provenance.jsonl`: per row, nu-v23's own answer (`before_json`), the record analyses and
  keys behind each fix, and the checks.
- `held_out.jsonl`: the 85 held-out rows, with the reason.
- `counts.json`.
- Upstream: `candidates/{split,merge,both}.jsonl` hold all 4,373 built rows with their checks;
  `candidates/trusted.jsonl` holds the 884 that pass.
- Judging material: `out/packets/` and `out/judged-design/` (design sample), and `out/valpackets/` and
  `out/judged-validation/` (validation).

Not done: no training, no Hub writes. Records that read an older parse (21,399 papers) were not mapped
through the revision verdicts. Doing so would add roughly 40% more candidates.

## Overlap with the v24 build (`/data2/james/coordinate-fixes-20261117/v24build/`)

`src/vs_v24.py` compares the 799 rows with the v24 additions:
- `column_groups_real` (1,049 rows): 14 of the same tables. The two sets disagree on 12 of the 14; the
  tables are in `out/v24_conflicts.jsonl`.
  - The two sets fix different axes. v24 decides whether side-by-side column blocks are separate analyses;
    the record splits by a row label inside a block (Tone / Listen / Speak, Face / Lips / Fingers, task type).
  - On most of the 14 the record's split looks like a further correct split. It looks doubtful on a few:
    per-participant rows, and a "Task / Hand / Load" split.
  - Settle the 14 by hand before combining the sets.
- `synth_group_pairs` and `most_likely_judged`: no overlap.
- `table-misreads-20261124/v24_to_fix.jsonl` (249): no overlap.

Outside those 14 tables, the record-regroup rows add a pattern the v24 build does not cover: row-label
splits inside one column block.

## Oversplits the record copies: one analysis per row (added after James's example)

James's example is base study 5uYF4coootNM (`446ahxtcvhme`, PMC1679797), Appendix B. Every peak belongs to
one contrast per sub-table, "(a) Generate Regular-Read Regular Present" and so on.
- ACE extracted the seven appendix sub-tables with empty captions. The "(a) …" labels survive only in the
  paper text.
- With nothing naming the result, nu-v23 made each row of sub-tables 3 and 4 its own analysis, named by its
  Structure cell: 13 and 11 one-peak sets.
- The record kept every one as its own analysis, named after the region.

This method finds only fixes the record makes, so it cannot see this class. `src/one_peak_tables.py` counts
tables where every set holds one point and there are 3 or more sets (`out/one_peak_tables.jsonl`):

| | tables | sets | papers | record merged |
|---|---|---|---|---|
| every set one point, 3+ sets | 2,159 of 95,445 | 17,800 | 1,756 | 108 |
| … and the sets are named after brain regions | 415 | 4,343 | 337 | 28 |

Captions of the 415 region-named tables:
- 62 are empty;
- 242 carry only the supplement placeholder "Supplementary file N (….pdf)";
- 111 have a real caption.

So nu-v23 splits per region mostly when nothing tells it the result's name, and the record does not undo
it. Some of the 415 are genuinely one ROI per analysis, so a target needs judging, not a rule. A further 100
one-peak tables are named "Cluster N".

Fixes:
1. Upstream: give these tables their real caption. Recover ACE's lost sub-table captions from the text,
   and the supplement tables' "Table Sn …" titles from the supplement's page text.
2. Training: a judged set of these tables, merged into one analysis per result where the paper says so, for
   v24. The record-regroup rows cannot supply it.
