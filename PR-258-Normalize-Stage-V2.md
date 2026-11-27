# #258 Normalize stage v2

Phase 5 of the normalization redesign. `normalize` asks task-design v4 (NuExtract3 4B, fine-tuned) about each task, and assembles each analysis's contrast identity from the record's structure and that answer. It replaces [#197](PR-197-Normalize-Stage)'s saved fit, taskcat and contrast sets, with no fallback.

## What the stage does

Per article (`NormalizeStage.execute`):

1. **Prepare**, in `normalize_workers` forked processes: renormalize the record, link medical conditions and modalities (both as in #197), and build each task's prompt.
2. **Ask**, for each task with conditions: the answer store first, else the vLLM server `normalize_model.url` names.
3. **Finish:** read each answer through condition vocabulary 3.1, assemble structure with the model's condition kinds, assemble contrast identity, and write the sidecars.

- **Run:** `version` is `design-` plus a hash of the served name, the prompt prefix's sha256, the package's code and data, the vocabularies, pondie's commit and the renormalize version. `fit` is empty.
- **Answer store** (`<catalog_root>/task_design_answers.sqlite`): keyed by served name, template and prompt. A rerun under new assembly code asks the model nothing it was asked before.
- **Failures:** a server that is down or serves another model stops the stage. An HTTP error fails the article, and it is asked again next run. An answer cut at 4,096 tokens, or a prompt over the context, is kept, and the task's sidecar says why it has no answer.
- **Offload:** `ingest offload export configs/offload/td-v4.json` writes one row per prompt the store lacks. `pull` fills the store, not the catalog, and the stage then runs here with no server. A spec may name merged weights on the machine instead of an adapter.

## The prompt is the training prompt

The prefix is round 4's `ft-v4/prefix.txt`, shipped verbatim and pinned by sha256 per served name. The document and the item builder are ports of round 4's `make_ft_doc.document` and `make_task_items_r4.py`.

- Item → prompt: 260 of 260 val rows byte-identical.
- Record → prompt over the production catalog: 259 of 260. The other's sync has failed since 2026-11-24, so it has no text to cut an excerpt from.

## Contrast identity and key v2

`normalization/identity.py` gives each analysis: kind, measure (activation, or connectivity with its method), task else family, baseline type, manipulated axes, shared atoms, each side's atoms, and `canonical`, rendered from these.

**Contrast key v2 = (kind, measure, task or family, baseline type).** The manipulated axes are written to the sidecar and into `canonical`, but are not in the key (decided 2026-11-27). On the fresh sample below, v4's manipulated axes agree with Claude's on 33.6% of condition pairs:

| the 587 pairs | |
|---|---|
| same axes | 197 |
| v4 names fewer axes than Claude | 180 |
| same split of conditions, another axis name | 114 |
| partly overlapping | 54 |
| v4 names more axes | 25 |
| no axis in common | 17 |

Some renames are synonyms (`trunk_orientation`/`orientation`, `reward_value`/`reward`), others are different readings (`side`/`saccade`, `valence`/`operation`). Merging all of them would still give 53%. In the key, the axes would split cross-paper groups on noise.

Axes off the vocabulary ("local" axes) are kept as the model named them, by design: the vocabulary review clusters them and adds aliases. On the sample, 41 of 334 factor values were on local axes.

## Gate: a fresh sample of the production corpus

100 random tasks from articles in none of round 4's splits, labelled by blind Claude subagents (guide c4) and scored with round 4's `score_design.py`.

| | fresh sample | v4 val | gate |
|---|---|---|---|
| task | 71/100 (CI 61.5–79.0%) | 78.8% | 85% |
| old pipeline, same tasks | 56/100 | | |
| family | 86/100 | 88.8% | |
| condition kind | 95.7% | 93.6% | |
| sibling consistency | 98.1% (Claude 98.2%) | 99.7% | 95% |
| manipulated axes | 33.6% | 35.0% | 80% |
| right when "high" (81% of tasks) | 84.0% | 90.7% | |

v4 was right where the old pipeline was wrong on 23 tasks, and the reverse on 8 (exact McNemar p = 0.011). The task and manipulated-axes gates fail, as on val.

**Decoding:** scoring every inventory task by log-probability gained about one point on v3, and voting across checkpoints none on v4. None of 590 answers named a task off the inventory, so constraining the task changes nothing.

## What a full run changes

1,000 articles on a catalog copy:

- 660 normalized with no failures, about 1 s per task on one server.
- 340 (34%) held back: their 27B record is stale against the current parse, so normalize waits for `record`.
- Tasks: 60% keep their task, 19% change, 21% gain one, 4 lose one.
- Contrast sets covered 7.5% of analyses. Key v2 covers all of them, and 94% share a key with another analysis.

## Deleted

taskcat and `data/hed-task`, the citation route, `labels.py`, `contrasts.py`, `records.py`, `ingest normalize fit`, `normalize_fit_dir`, `normalize_fixed_dir`, and the scikit-learn, scipy and sentence-transformers pins in the `normalize` extra.
