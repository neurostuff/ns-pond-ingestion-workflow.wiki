# Every model ns-pond uses, published under one Hugging Face org

*Design, 2026-11-27. Nothing on the Hub has changed. PR [#263](https://github.com/neurostuff/ns-pond-ingestion-workflow/pull/263) adds `experiments/hf_models/check_pins.py`, which checks each offload spec's Hub pins. Until James approves the steps at the end, nothing here is done.*

*2026-11-27, later: James created the `neurostuff` org, and the four `jdkent` repos and the `neuro-tables` dataset were transferred into it (steps 1 and 4 below), then renamed to the names James chose (below). Task design v4 and roles v1 were uploaded private, and all six repos got rewritten cards (steps 5 and 6). Commits, tags and visibility are unchanged. Every earlier id redirects, two renames deep and pinned downloads included, and `check_pins.py` passes all nine adapter pins through the redirect. The inventory below describes the state before the transfer.*

## The question

James: "an ns-pond-ingestion-workflow where all the models being used are published on huggingface under the neurostuff organization in a well organized fashion."

That covers three things:
- which models ns-pond loads;
- how their Hub repos are named, carded and grouped;
- how each stage pins the weights it loads, so a run names exactly what it used.

## What ns-pond loads today

Checked 2026-11-27. Sources: the configs on `main` (4415826), pondie at ns-pond's pin `b3b8602`, the `MODEL.md` files under beast `/data2/models`, the run configs on beast, and the Hub, read with beast's cached `hf` login.

### Models we trained

| model | stage, and the name ns-pond uses | weights today | Hub today | license: card / base | training data |
|---|---|---|---|---|---|
| Table parser v23 | `analyses`. `llm_model: nu-v23` (served name), in 15 beast run configs; 4 older ones still name `nu-v21` | beast `/data2/models/nu-tables/v23/weights` | `jdkent/nuextract3-neuro-tables`, **public**. Tags v21, v22, v23 (`d20b4cf`) | apache-2.0 / NuExtract3, apache-2.0 | `jdkent/neuro-tables@v23` (`56f8fd2`), **private** |
| Prose coordinates v3 | `passages`, `prose`, `resolve`. `prose_model: nu-prose-v3` (served name, port 8371), 15 configs | beast `/data2/models/nu-prose/v3/weights` | `jdkent/nuextract3-neuro-prose`, **public**. Tag v3 (`04af466`) | apache-2.0 / NuExtract3 | 15,259 passages, not published (paper text) |
| Set roles v1 | `roles`, loaded in-process. `role_model.path: /data2/models/role-decision/v1/weights`, 13 configs | beast, same path | **none** | not set / `lytang/MiniCheck-RoBERTa-Large`, MIT | 21,370 labelled sets (`roles-audit-20261118/rows_v6_r3.jsonl`), not published |
| Study record v1, 27B | offload `record`: `ns-27b-{e,e-r1,e-r2,e-r4,f,f-long,f-long-r1}.json`, `adapter: jdkent/qwen3.8-27b-ns-record@dbfd846…` and `adapter_sha256` | LoRA adapter on the Hub. Merged per machine at `$SCRATCH/ns-pond-offload/merged/jdkent__qwen3.8-27b-ns-record@<commit>` | `jdkent/qwen3.8-27b-ns-record`, **private**. Tag v1 (`dbfd846`) | apache-2.0 / Qwen3.8-27B, apache-2.0 | Astra's records (gpt-6-astra) for 12,411 papers, not published |
| Evidence v1 (ev1) | offload `evidence`: `ns-ev1.json`, `ns-ev1-r1.json`, `adapter: jdkent/nuextract3-ns-evidence@ea9be65…` | LoRA adapter on the Hub | `jdkent/nuextract3-ns-evidence`, **private**. Tag v1 (`ea9be65`) | apache-2.0 / NuExtract3 | 12,370 papers of the same split, not published |
| Task design v4 | `normalize`. `normalize_model.name: task-design-v4` (served), and offload `td-v4.json`: `weights: /scratch/07723/jdk3232/task-design/merged/td-v4-final` with `weights_sha256` | beast `/data2/models/task-design/v4/weights`; LS6 scratch | **none** | not set / NuExtract3 | 2,524 rows (`sensory-renorm-20261119/out/round4/ft-v4`), not published; the test set is held by James |

`numind/NuExtract3` is itself a fine-tune of `Qwen/Qwen3.5-4B` (apache-2.0).

### Models from elsewhere

| model | where ns-pond loads it | pinned | license |
|---|---|---|---|
| `numind/NuExtract3` | base of four of the six above; offload `model_revision` | `c99dc8f` in the offload specs | apache-2.0 |
| `Qwen/Qwen3.8-27B` | base of the record adapter; offload `model_revision` | `1d4bf0f` (the repo's `main` has since moved to `3756181`) | apache-2.0 |
| `cambridgeltl/SapBERT-from-PubMedBERT-fulltext` | `normalize`: pondie's MONDO linker (`medical_condition` → `_embedding.PHRASE_MODEL`) | **no**: `SentenceTransformer(name)` takes `main`. Beast's cache holds `090663c` | apache-2.0 |
| `opendatalab/MinerU2.5-Pro-2605-1.2B`, `opendatalab/MinerU-4_models_torch` | `extract`, the MinerU PDF route (`mineru[full]==4.0.12`; `MINERU_MODEL_SOURCE` from the environment). Copied to beast `/home/james/.mineru/models` | **no** revision recorded | apache-2.0 |
| `docling-project/docling-models`, `docling-project/docling-layout-heron` | `extract` Docling fallback, and `supplements` | by the `docling` package version. Beast's cache holds `fc0f2d4` (tag v2.3.0) and `8f39ad3` | CDLA-Permissive-2.0 and apache-2.0; apache-2.0 |
| spaCy `en_core_web_sm` | `normalize`: pondie's negation parser | not from the Hub (`spacy download`) | MIT |

`llm_model`'s default, `gpt-5-mini`, is an OpenAI API model; production runs name `nu-v23` instead.

### On the Hub or on beast, but not loaded by ns-pond

- **Superseded served models.** `nu-prose-norole` (3 old configs) and `role-table`/`role-text` from `/data/james/agents/x1-drift` (5 old configs). Not worth publishing.
- **Old table-parser releases.** `jdkent/nuextract3-neuro-tables-v19` and `-v14` (private, separate repos from before the one-repo-per-model rule), and datasets `jdkent/neuro-tables-v14`, `-v20`, `-v21`.
- **Other artifacts.** `jdkent/astra-normalization-fixed` (private) holds pickles and manifests from the retired taskCategories normalization, not a model.
- **Construct claims.** `construct-claim-clf` v1 and `construct-claim-tagger` v1 (beast `/data2/models`, on BiomedBERT, MIT) belong to the construct-claims investigation, not an ns-pond stage. They can join the org when that work becomes a stage.

### The org

Checked read-only with beast's `hf` login (user `jdkent`, OAuth token):
- `huggingface.co/neurostuff` returns 404 as an org and as a user, so the name looks free.
- `jdkent` belongs to no org.
- `neurosynth` is taken, by an org named "NeuroSynth Corp.".
- Orgs are created on the website, not with a token.
- An OAuth `hf` login made before an org existed cannot write to it: the first transfer was refused with 403 until James logged in again on beast.

## What the code shows

1. **Only offload adapters are pinned by content.** `adapter: repo@<40-hex>` plus the sha256 of `adapter_model.safetensors`, checked when `ingest offload push` fetches it (`remote.fetch_adapter`) and again in every job (`cluster/job.py`). `check_pins.py` reads that sha256 from the Hub's LFS metadata, so no download is needed: all nine adapter pins match today.
2. **`weights_sha256` does not identify the weights.** It is the sha256 of `model.safetensors.index.json`. That file is byte-identical in every NuExtract3 merge: nu-tables v23, nu-prose v3 and task-design v4 all hash to `cd67b86e…`. Copying nu-v23's weights to `td-v4.json`'s path would pass the check.
3. **On beast, the served name stands for the weights.** The `analyses` and `prose` fingerprints hold `llm_model` and `prose_model`, never a path or a Hub commit. `MODEL.md` ties each served name to its Hub commit and each file's sha256. Publishing to the Hub changes no fingerprint as long as the served names stay.
4. **The roles identity changes when the same weights are downloaded again.** `set_roles/decision.identity` hashes the encoder's file names, sizes and mtimes, not their content. Loading role-decision v1 from a fresh Hub download would make every roles result stale and re-upload every article.
5. **SapBERT is unpinned.** The condition audit (#259) found the same: an upstream update silently changes MONDO retrieval.
6. **Run identity holds the adapter's repo name.** `RUN_IDENTITY` (`catalog/models.py`) includes `adapter`, and the clusters' adapter and merged directories are named from it (`remote.adapter_dir`, `merged_dir`). If an existing spec named a new repo:
   - records already made stay fresh, because `fresh_sources` checks each artifact against the run that made it;
   - a rerun of that spec's missing papers would mint a new run instead of joining the kept one, so Neurostore would get a second pipeline config for the same weights;
   - the first job would merge the 27B again on Vista under the new directory name, which costs SUs.
   `weights` is not in `RUN_IDENTITY`; the spec's `version` (`task-design-v4`) stands for it.
7. **No revision is recorded for MinerU or Docling models.** A PDF read today and one read after an upstream update have the same fingerprint.

## The scheme

### Repos: `neurostuff/<name>-<base>`, versions as tags

| model | today | proposed |
|---|---|---|
| table parser | `jdkent/nuextract3-neuro-tables` | `neurostuff/table-peak-plucker-nuextract3` |
| prose coordinates | `jdkent/nuextract3-neuro-prose` | `neurostuff/paragraph-peak-picker-nuextract3` |
| set roles | (none) | `neurostuff/peak-purpose-puzzler-minicheck-roberta-large` |
| study record | `jdkent/qwen3.8-27b-ns-record` | `neurostuff/who-what-wherezler-qwen3.8-27b` |
| evidence | `jdkent/nuextract3-ns-evidence` | `neurostuff/says-where-it-says-nuextract3` |
| task design | (none) | `neurostuff/task-tangle-untangler-nuextract3` |
| table-parser data | `jdkent/neuro-tables` (dataset) | `neurostuff/table-peak-plucker-nuextract3` (dataset; datasets have their own namespace) |

What stays as it is:
- **One repo per model, versions as tags.** This is already the rule (models.md, and the tables card).
- **The tag is the version everywhere.** It is also the `/data2/models/<task>/<version>` folder and the served name's suffix, and version numbers keep counting: the table parser's next tag is v24.

What changes:
- **A name that says what the model does, in Dr. Seuss's style.** James chose these on 2026-11-27 from drafts: made-up words, alliteration and rhythm in Seuss's manner, but none of his character names, which Dr. Seuss Enterprises enforces. The first draft used plain task names (`tables-nuextract3`); the repos carried those for a few hours, and those ids redirect too. The served names on beast (`nu-v23`, `nu-prose-v3`, `task-design-v4`) and the `/data2/models/<task>/` folders keep their task names, because the fingerprints hold the served names.
- **The base model stays in the name.** A new base is a new repo, because a tag cannot change the architecture and a pin names both repos.
- **Prefixes go.** The org name says what `neuro-` and `ns-` said. The datasets take their model's name.
- **One form per repo.** A repo holds an adapter or merged weights, never both. The card's `base_model_relation` says which: `adapter` for the record and evidence LoRAs; `finetune` for the merged NuExtract3 models, whose trained Mamba tensors make an adapter-only load wrong.

Rejected: **transferring the repos under their current names.** It saves nothing, because the Hub redirects a renamed repo the same way as a transferred one, and it would keep the inconsistent names.

### Cards

The tables card is the model to follow. Every card has:
- **Front matter.** `license`, `base_model`, `base_model_relation`, `library_name`, `datasets` when public, and tags `neurostuff`, `ns-pond` and `ns-pond-<stage>`.
- **What it does.** One paragraph.
- **How ns-pond runs it.** The stage, the served name or config key, the prompt version (`PROSE_PROMPT_VERSION`, the offload spec's `prompt_version`), and the serve command.
- **Versions, newest first.** For each version:
  - the training data: its dataset repo at a commit, or why it is not published;
  - the recipe, and which step was chosen and on what;
  - held-out numbers with the test set named;
  - known limits.
- **`provenance.json`.** The base revision, the data commit, the training run directory, and each file's sha256, as the tables and prose repos already have.

The numbers come from the repos' own measurements:

| model | held-out numbers already measured |
|---|---|
| tables v23 | neurometabench test half (204 papers): recall 74.0%, grouping 94.8%; 74.5% with the constrained retry |
| prose v3 | gold 78 passages: points 100%, analyses 91.4%; NMB 111: 97.7% / 92.3% |
| roles v1 | held-out sets (articles held out): result recall 579/613 with the guard; 42 of 955 sets that should upload held (roles audit §8) |
| record v1 | against Astra on 481 validation papers: linked cell F1 0.775, entity F1 0.894, schema-valid 0.998 |
| evidence v1 | 481 validation papers: cited-unit F1 0.832 [0.826, 0.838] |
| task design v4 | val 260: task 78.8%, family 88.8%, condition kind 93.6%; the phase-4 gates (task 85%, manipulated axes 80%) were not met, and James accepted v4 on 2026-11-26 |

### Collections, by pipeline stage

| collection | items |
|---|---|
| ns-pond: coordinates | tables, prose, roles |
| ns-pond: study records | record, evidence |
| ns-pond: normalization | task design; `cambridgeltl/SapBERT-from-PubMedBERT-fulltext` |
| ns-pond: upstream | NuExtract3, Qwen3.8-27B, SapBERT, MiniCheck-RoBERTa-Large, MinerU2.5-Pro, MinerU-4 models, docling-models, docling-layout-heron |

Collections list other owners' repos without copying them. Each item's note gives the served name or config key and the revision ns-pond pins, because a collection cannot pin one itself.

Upstream models are pinned by revision, not mirrored into the org: a copy is one more thing to keep in step, and every one of them is still up.

### Pinning: `repo@<40-hex commit>` and a content sha256, for every model a stage loads

- **Configs name commits, not tags.** Tags are for people reading the repo. A tag can be moved afterwards (the tables card says the same).
- **Offload adapters: no change.**
- **Offload merged weights.** `weights` becomes `neurostuff/task-tangle-untangler-nuextract3@<commit>`, and `weights_sha256` becomes a digest over each shard's sha256. The Hub's LFS metadata gives those without a download, as `check_pins.py` does. The directory on the cluster is derived from the pin, as `merged_dir` already is for adapters. This changes the bundle contract (`CONTRACT_VERSION`). It doesn't change run identity, so `td-v4.json` can switch without making any normalize result stale.
- **Beast-served models: no change to what ns-pond holds.** The served name stays the identity. promote.sh's `MODEL.md` records the Hub commit and every file's sha256. Add the upload to promote.sh, so a promoted version is a tag on its repo the same day.
- **In-process models.** `role_model` takes `repo@commit` as well as `path`, downloaded into the HF cache, and its identity becomes a content hash. Make both changes with role-decision v2, which re-runs roles anyway; making them alone re-uploads every article.
- **SapBERT.** pondie gets a revision constant, part of the embedding cache key and the vocabulary stamp. ns-pond re-pins pondie afterwards (not on #261's branch). Check whether the new stamp makes normalize results stale before merging.
- **MinerU and Docling.** Record the revisions they load in the `extract` fingerprint's model state. This is a separate change; until then, write them in models.md.

### Public or private

The rule: weights are public when the terms of whatever made their training targets allow it. Training data stays private whenever it holds paper text (publisher TDM content), as it does now.

| model | weights | data |
|---|---|---|
| tables, prose | public (already) | private (already) |
| task design v4 | public, if the labels' source allows it | private: task documents from papers |
| roles v1 | public, if the labellers' terms allow it (the x1 labels came from gpt-6.1-sol; the audit's from Claude) | private |
| record v1, evidence v1 | **private until James decides**: the targets are Astra's records, written by gpt-6-astra, so OpenAI's terms on training with its outputs apply | private |

Members read the org's private repos with their own token, so TACC and beast jobs keep using James's `hf` login.

## Migration

| model | today → new | how | configs and pins that change |
|---|---|---|---|
| tables | `jdkent/nuextract3-neuro-tables` → `neurostuff/table-peak-plucker-nuextract3` | transfer and rename; commits keep their sha, and the old id redirects | none in ns-pond (beast serves `/data2/models/nu-tables/v23` as `nu-v23`). The `Release` line of `MODEL.md` on beast, and models.md |
| tables data | `jdkent/neuro-tables` → `neurostuff/table-peak-plucker-nuextract3` (dataset) | transfer and rename | the tables card's `datasets:`, and its `provenance.json` in future versions |
| prose | `jdkent/nuextract3-neuro-prose` → `neurostuff/paragraph-peak-picker-nuextract3` | transfer and rename | `MODEL.md` and models.md; the card's link to its tables sibling |
| record | `jdkent/qwen3.8-27b-ns-record` → `neurostuff/who-what-wherezler-qwen3.8-27b` | transfer and rename, private | **none for the seven existing specs**: they keep `jdkent/…@dbfd846…`, which redirects, so their runs keep one identity and the Vista merge is reused. The next record spec names `neurostuff/who-what-wherezler-qwen3.8-27b@dbfd846…` |
| evidence | `jdkent/nuextract3-ns-evidence` → `neurostuff/says-where-it-says-nuextract3` | transfer and rename, private | none for `ns-ev1*.json`; the next evidence spec names the new id |
| task design v4 | beast `/data2/models/task-design/v4/weights` → `neurostuff/task-tangle-untangler-nuextract3` tag v4 | upload | `td-v4.json`: `weights` and `weights_sha256` become the Hub pin, after the contract change. `MODEL.md` and models.md |
| roles v1 | beast `/data2/models/role-decision/v1/weights` → `neurostuff/peak-purpose-puzzler-minicheck-roberta-large` tag v1 | upload | none now. The 13 beast configs' `role_model` switch to `repo@commit` with v2 |
| SapBERT | unpinned | pondie PR, then an ns-pond re-pin of pondie | `pyproject.toml`'s pondie pins |
| MinerU, Docling | unrecorded | record the revisions | models.md; later the `extract` fingerprint |
| v14, v19 repos, old datasets, `astra-normalization-fixed` | stay with `jdkent` | none | none |

A transfer keeps every commit. After each one, run `check_pins.py`: every spec must still pass, with the old ids reported as redirected. If the Hub does not redirect a pinned download (`snapshot_download` at a commit), the existing specs need the new id after all. Such a spec mints a new run on its next export, so re-pin them only between runs.

## In order: what needs James

1. ~~**Create the `neurostuff` org**~~ Done 2026-11-27, with James as admin. Its plan, which sets the private storage limit, is still to decide.
2. **Approve or change the repo names** above.
3. **Decide public or private** for each model, the record and evidence adapters first (OpenAI's terms on Astra's records), then roles and task design.
4. ~~**Transfer and rename the four repos and the dataset.**~~ Done 2026-11-27. `check_pins.py` passes. A pinned `snapshot_download` through each old adapter id, the call `ingest offload push` makes, also works. An actual offload push has not run since.
5. ~~**Upload task design v4 and roles v1**~~ Done 2026-11-27, both private: `task-tangle-untangler-nuextract3@v4` (`430a3cb`) and `peak-purpose-puzzler-minicheck-roberta-large@v1` (`4b4c8e8`). Each has its `MODEL.md` beside the weights, and every LFS file's sha256 matches it.
6. ~~**Write or refresh the six cards**~~ Done 2026-11-27. Each card has what the model does, how ns-pond runs it, its versions with held-out numbers, its limits, and its license and why it is private. The table and prose cards keep their version history as written. The cards are commits on `main`; the version tags didn't move.
7. ~~**Create the four collections.**~~ Done 2026-11-27, private until the visibility decision: [coordinates](https://huggingface.co/collections/neurostuff/ns-pond-coordinates-6b09c18fee8fdffa26cdda22), [study records](https://huggingface.co/collections/neurostuff/ns-pond-study-records-6b09c190c1042d60dc236132), [normalization](https://huggingface.co/collections/neurostuff/ns-pond-normalization-6b09c19122149b1f770c1b40), [upstream](https://huggingface.co/collections/neurostuff/ns-pond-upstream-6b09c191558fe719f27ab122). Each item's note gives its stage, config key and pinned commit. The table parser's dataset sits in the coordinates collection.
8. **Make public** the models chosen in step 3.
9. **Code PRs**, each one reviewed and merged by James:
   - offload `weights` as a Hub pin, then `td-v4.json` (a production pin);
   - promote.sh uploads the tag;
   - pondie's SapBERT revision, then ns-pond's re-pin;
   - the next record and evidence specs name the `neurostuff` ids;
   - `role_model` from the Hub, with role-decision v2;
   - MinerU and Docling revisions in the `extract` fingerprint.
10. **Edit models.md and each `MODEL.md`** once the moves are made.

Each Hub step is a write to a repo outside the codebase: create, transfer, rename, upload, card, collection, visibility. None happens without James's approval typed in the session doing it.
