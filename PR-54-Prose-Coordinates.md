# #54 Coordinates in prose

*Opened 2026-10-06. Frozen once merged. The system as it stands is described in
[Design](Design).*

Some papers report their peaks only in the text — "greater activation in the
left amygdala (x = −22, y = −4, z = −18; t = 4.1)" — and many report a few
there besides their tables: a correlation computed at a peak, a seed, an ROI
follow-up. The pipeline read tables only. This change adds two stages,
`prose` and `resolve`, behind `prose_enabled`.

```
… → triage → analyses → prose → resolve → space → upload → sync
```

## Why two stages, and where

`prose` is a model call per passage; `resolve` is a merge that costs nothing.
Kept apart, the merge rule can be revised and re-run without one call.

`prose` requires `triage` without its flag. Triage names the extraction it
judged, which is the text read here, but `analyses` only reaches articles
triage passed a table for — and an article with no table worth reading is
exactly the one whose coordinates are in its prose.

`resolve` reads `prose` and, beside it, `analyses`, because `requires` names
one parent. It writes the analyses payload plus one more collection, `prose`,
so `space` reads it unchanged and fills the space of prose analyses that
never named one from the article's Methods and Results.

**Switching it on does not re-upload the corpus.** Where the prose adds
nothing, `resolve` records the analyses fingerprint it passed through and
`space` keys its own on that, so `space` and `upload` stay fresh for every
article already processed from its tables.

## Finding the passages

The detector began as the 2026-10-02 experiment's. On the stage's real
input — the text of the extraction triage chose — it found only **44.5%** of
the 575 NeuroMetaBench gold peaks written in prose: it required a bracket to
close straight after z, so "(−8, −96, 2, Z = 9.15)" and "(Left: −30, 22, −8,
max z: 3.11 …)" were lost. A loose triplet pattern, kept only beside a
coordinate cue (a statistic, "peak", a Brodmann area, an ROI), brings it to
**72.9%**. Every remaining miss is a table that Elsevier's text flattens into
a paragraph, which the table path already reads.

| | recall of prose gold | passages per article | articles with one |
|---|---|---|---|
| experiment detector | 44.5% | 0.09 | 3.7% |
| this detector | 72.9% | 0.15 | 8.3% |

Measured over 5,000 triaged articles. Precision is left to the model: of 30
sampled passages from articles with no table analyses, about half were
citation lists, equations or acquisition parameters. The detector refuses
the shapes that recur — consecutive numbers, citation-shaped brackets,
thousands separators — and the model is told to ignore what is not a
coordinate.

## Reading them

Base NuExtract3 with an instruction, an object-form template with a role per
point, and constrained decoding. Test sets: 78 hand-labelled passages, 111
NeuroMetaBench passages with hand-checked labels, 300 synthetic passages built
from the failures below.

Base NuExtract3, and a fine-tune of it, with an instruction, an object-form
template with a role per point (result, roi, seed, target, prior_study,
figure, other), and constrained decoding. Test sets: 78 hand-labelled
passages, 111 NeuroMetaBench passages with hand-checked labels, 300 synthetic
passages built from the failures the gold set showed.

**Names.** An analysis is named for the contrast, effect or model its
coordinates are a result of — "patients < controls, covarying for IQ",
"positive correlation with craving", "PPI with amygdala seed: threat > safe" —
never a heading, method or region. The labels were redone to this
convention for this change. Base NuExtract3 under the earlier prompt named
analyses after section headings ("Whole-brain analyses"); judged by an LLM
against the labels, names of result points:

| | gold exactly | gold +partly | NMB exactly | NMB +partly |
|---|---|---|---|---|
| earlier prompt | 14% | 44% | 30% | 63% |
| naming prompt (N5) | 31–33% | 72–81% | 50–59% | 86–87% |
| fine-tune, same input | 65% | 93% | 74% | 91% |

What moved the base model: naming rules (most of it), concrete forms rather
than "A > B" placeholders (the model copied the placeholder), letting a peak
sit under several contrasts, and worked examples. A section heading or the
sentences around the passage add a few points; both together no more.

**Constrained decoding was not enough on its own.** The worked examples made
the base model loop, repeating whole analyses until the token budget cut the
JSON off. The schema now requires every key and caps analyses, points and
name length just above the most any label holds, so a loop ends as valid
JSON, and exact repeats are dropped after.

**The fine-tune** is v21's recipe unchanged — LoRA on attention, MLP and the
linear-attention mixers, A_log, dt_bias, conv1d and the norms trained
directly — on 5,875 passages (875 real: luna-labelled silver and NMB; 5,000
synthetic), each with a random choice of heading and surrounding context.
Two epochs, 1.5 h on four 8 GB cards. Against the naming prompt on the same
input:

| | coordinate precision | grouping precision | statistic type | role |
|---|---|---|---|---|
| gold, prompt | 77–81% | 42–46% | 93–94% | 91% |
| gold, fine-tune | 99% | 81% | 96% | 92% |
| NMB, prompt | 83–89% | 76–83% | 91% | 92–93% |
| NMB, fine-tune | 97% | 97% | 98% | 90% |

Recall is 96–98% for both. The prompt's lower precision is repeats: counted
once per coordinate it is 96–98%. Role is where neither improves.

## End to end

The whole path — detector, model, `resolve` against the paper's own table
analyses — over the 67 NeuroMetaBench papers whose prose passages are in the
test split (the fine-tune trained on the other papers' passages):

| | gold peaks held | statistic type / value on added points |
|---|---|---|
| tables alone | 675 of 1,380 (48.9%) | |
| tables and prose, base | 794 (57.5%) | 81.9% / 86.2% |
| tables and prose, fine-tune | 796 (57.7%) | 94.4% / 89.9% |

Over all 154 papers, 222 of the 266 prose gold peaks no table holds are
added; 25 are missed by the detector and 19 are read under a non-result role
(an ROI or crosshair the paper defined from its own result) and so dropped.
The models recover the same gold; they differ in what else they upload.

**In the wild**, on 150 random corpus articles holding a passage — none of
them in any training set — every point `resolve` would upload, judged with
its passage:

| | real results | name right |
|---|---|---|
| base, articles with table analyses | 76% | 72% |
| base, articles without | 93% | 73% |
| fine-tune, with | 98% | 100% |
| fine-tune, without | 99% | 96% |

28 of the 87 articles without any table analysis gain results.

**A second round did not help.** Adding 2,400 corpus passages labelled by luna
(names unreviewed) and 1,500 synthetic passages for the first round's
failures — "lower in A than B" read as A > B, a null reverse contrast taken
as the name, "-6–8 22" — fixed those failures on their synthetic test and
raised the statistic accuracy (98.8% / 97.5% end to end), but merged
covariate-adjusted repeats into one analysis (gold grouping precision 81% →
68%) and slipped in the wild (95% real, 92–94% names). A third round with the
synthetic passages but none of the corpus ones fixed the same failures and
kept the statistics (97.7% / 96.6%), but lost grouping precision as well
(gold 74%, NMB 91%) and was a little behind in the wild (96–99% real, 91–95%
names) — so it is the synthetic set, most likely the passages teaching "one
analysis, though shown separately per condition", that teaches the model to
merge. The first round's model stays the recommendation.

## Resolving against the tables

A prose result within 1 mm of one of the article's table peaks is usually the
text restating it — but not always. Of 277 hand-labelled prose results on a
table peak, a judge reading both called 85 a different analysis at that peak:
a correlation, a conjunction, an ROI follow-up. Keeping a prose result when it
names an analysis computed at a peak, and no table analysis there does, keeps
46 of those 85 and re-keeps 20 of the 192 restatements — 79% agreement. A
coordinate the prose reports under two contrasts stays under both.

Only results are uploaded. Seeds, ROI centres, stimulation targets, display
locations and other studies' peaks are counted in the summary and dropped.

## Found, not fixed

**ROIs and crosshairs at the paper's own peaks are dropped.** The meta-analyses
counted 19 of them; the role cannot tell them from an a-priori ROI quoted
from another study, which must not be uploaded.

**The resolve rule is a heuristic**, at 79% agreement with a judge. A model
call does not beat it: given the passage, the prose analysis and the table
analyses at the peak, base NuExtract3 agrees 71% (it keeps nearly every
overlap) and the fine-tune 75%.

**The fine-tuned weights are on beast only**
(`/data/alejandro/jk-prose-coords/ft/merged-n5-final`), not published.
