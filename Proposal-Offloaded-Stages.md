# Schema extraction, evidence and normalization as ns-pond stages

*Design, 2026-11-04. Settled with James in a grilling session. Nothing is built yet.*

## The question

Schema extraction, evidence extraction and term normalization each run on their own machine, with their own model and environment, on Vista, LS6 or beast. The question is how ns-pond runs all three, records each one per article with provenance that can be read back, and uploads the finished record to Neurostore. ns-pond is the monorepo for the whole process, so it owns both the HPC jobs and the catalog.

## Where each piece is today

| Piece | Code | Runs on | Article key | Output | Run identity |
|---|---|---|---|---|---|
| Coordinate parse, text | ns-pond (`gh/main`, 17 stages) | beast | `article_id`, plus `neurostore` alias | catalog artifacts, `parse/*.json` | fingerprint only |
| Schema extraction: Qwen3.8-27B QLoRA (`ns-27b-e`) | pondie `experiments/astra-distill/vista/`, `tacc/` | Vista gh | `sid` = base_study_id | `pred.jsonl`, then `ns-collect/set-YYYYMMDD/records/<sid>.extraction.json` on beast | none (`extraction_metadata` is the placeholder `vista-compact` / `0`) |
| Evidence: NuExtract3-4B LoRA (`ev1-full`) | pondie branch `astra-distill-ev1-full` | LS6 or Vista | `sid` | the record with evidence spans (`ns_ev1_merge.py`) | in the output's `README.txt` only |
| Normalization (SapBERT, MiniLM, MONDO, taskcat) | taskCategories `astra_build_combined.sh`, moving into pondie `normalized-sidecar` | beast, CPU, about 2h20m per full build | study id | `ExtractedValue.normalized` sidecars, with `mapping_tool` and `confidence` | `manifest.json` |
| Upload | ns-pond `stages/upload.py` | beast | base_study_id | `POST /api/study-schema-uploads/` with `{coordinate_parse, parsed_paper, text}` | no `record`, `run_id` or `pipeline` |

Neurostore already accepts a `record`, a `run_id` and `pipeline{name, version, commit}`. It stores them as a `PipelineConfig` plus a `PipelineStudyResult`, with field claims and evidence.

What ns-pond is missing:
- provenance it can read back (the fingerprint mixes model and version together in a hash);
- any way to run or import work done on a cluster (every model stage calls a live endpoint);
- an upload that sends the record.

## Rejected

- **Live endpoints only.** ns-pond calls vLLM on TACC nodes. Compute nodes exist only for the length of a job and aren't reachable from beast.
- **Ledger only.** Keep the runs outside ns-pond and sync which article ran through which model. That leaves two upload paths and two answers to "what has run".

## The design

### Stages and their order

    sync → record → evidence → normalize → upload

- **Same stage code everywhere.** Each new stage has one `execute()`. It runs in-process against a served endpoint on beast, as `roles` does today, or on a cluster over a **bundle** (Q19). The catalog never goes to TACC.
- **Source** is the extractor family, for example `astra` or `ns-27b` (Q3). Results from different families sit side by side under the same `(article, stage)`. Evidence and normalization artifacts take the source of the record they build on.
- **Article key** everywhere, the HPC side included, is ns-pond's `article_id`. base_study_id travels with it when it exists (Q1). The backfill maps today's `sid` values through the `neurostore` alias.
- **Export selection**: articles that pass `triage` and have at least one analysis. `--articles` overrides it for experiments (Q5).

### When a stage goes stale (Q2, Q8, Q14)

Each stage depends only on what it reads:

| Stage | Fingerprint |
|---|---|
| `record` | run identity + `text_sha256` + a hash of the parse keys it points at (`coordinate_sets[].local_id`, `source_table_analysis`) |
| `evidence` | run identity + `text_sha256` + the record artifact's fingerprint, for the same source |
| `normalize` | run identity + the record content + the vocabulary release |

What each kind of change costs:
- **A new model in any stage** reruns that stage and the stages after it, for that source only. Normalization is at the tip, so rerunning it touches nothing else.
- **A parse change that keeps the keys** leaves records fresh.
- **A study_schema change with a simple migration** reruns nothing. A migration is its own kind of run, and it declares a path mapping. Import applies that mapping to the record, its evidence citations and its normalization sidecars together. The provenance stays the original model's plus the migration step. Only paths the migration can't map (a split field, for example) go stale.

### Parse and record (Q6)

- The parse stays the source of truth for coordinates.
- A record must point into its parse. Import refuses a record that names a parse key the parse doesn't have.

### Catalog, schema v5

- **New `runs` table**:
  - `run_id`, `kind` (model / migration), `stage`, `source`
  - `pipeline`, `version`, `model`, `adapter` (`repo@revision`), `prompt_version`, `schema_version`
  - `code_commit`, `machine`, `config` (JSON), `bundle_id`
  - `created_at`, `imported_at`
- **New `artifacts.run_id` column.** It's null for stages that ns-pond runs itself.
- **Where records live** (Q4): records are catalog blobs, which makes ns-pond the source of truth. Measure one set's gzipped size before the backfill.
- **Which catalog** (Q17): the production catalog on beast is the only one these stages record into. Experiments such as the CBMA set use a private catalog with the same code.

### The bundle contract (Q22)

The contract is a set of pydantic models in ns-pond, versioned with the bundle. study_schema keeps only the record, evidence and sidecar formats, which Neurostore also reads.

- **`bundle.json`**: bundle id, stage, source, ns-pond commit, and the expected upstream fingerprints.
- **`inputs.jsonl`**: `article_id`, `base_study_id`, `text_sha256`, inputs, and the upstream record.
- **`run.json`**: every `runs` field.
- **`results/<shard>.jsonl`**: `article_id`, `text_sha256`, `status`, `record`.

Import refuses a row when:
- its upstream fingerprint has moved, or its text hash differs;
- the record fails study_schema validation, or names a parse key the parse doesn't have;
- its `article_id` is unknown.

Refused rows are recorded as `failed`, with a reason. Import also replaces the placeholder `extraction_metadata` with the real model.

**Too long or no prediction** (Q11): for now, articles over a model's context are `skipped` with a reason, and that counts as done. Ways to read longer papers can come later as model changes. A real failure blocks upload.

### Running on clusters (Q12, Q13, Q20, Q21, Q23, Q24, Q25)

- **Moves into ns-pond** (Q18): inference, merging and the SLURM scripts. Those are `bodies_ns.py`, `shard_ns.py`, `eval_record.py`, `ns_ev1_bodies.py`, `ns_ev1_merge.py`, `eval.sbatch`, `ls6-eval.sbatch`, `env.sh` and `submit_waves.sh`.
  - ns-pond depends on pinned pondie for the shared libraries: the compact format, evidence units and `pondie.normalization`. Moving them into ns-pond later is a package move that changes no behaviour.
  - Training and the experiment journals stay in pondie.
- **`machines:` in the settings YAML**, one entry per machine, with:
  - SSH alias, `work` and `scratch` paths;
  - partition and account;
  - GPUs per node and environment group;
  - maximum queued jobs and an SU cap.
- **Environments**: uv optional dependency groups (`infer-vista`, `infer-ls6`, `normalize`), each with its own lock. `ingest offload setup --machine X` builds or checks them. Apptainer comes later, only if building in place keeps breaking.
- **Commands**, all over an SSH connection that you open and keep open:

  | Command | What it does |
  |---|---|
  | `ingest offload export` | writes the bundle |
  | `ingest offload push` | copies the bundle to the machine |
  | `ingest offload submit` | writes and submits the SLURM jobs (ns-pond generates them) |
  | `ingest offload status` | reads `squeue` and `sacct` |
  | `ingest offload pull` | copies results back and imports each shard as soon as its job ends |

  If the connection is closed, the command stops and the bundle stays pending.
- **Weights**: adapters live in a private Hugging Face repo, pinned by revision. The job merges into `$SCRATCH` on demand and checks the hash before serving.
- **Allocation guard**: `submit` prints an estimate of nodes, hours and SUs, based on recent runs' tokens per second, and needs `--yes` above the machine's cap. It uses LS6 whenever the model fits there.

### Upload (Q10, Q15 and the settled decisions 1–4)

- **Waiting**: a study is uploaded only once its chain is complete: record, evidence and normalization, where `skipped` counts as complete.
- **Choosing a source**: for each study, upload the highest-preference source whose chain is complete. A complete chain that has output in every stage beats one with a skipped stage. Stages from different sources are never mixed.
- **What's sent** (decided 2026-11-04, #195): the record goes alone, with kind `record` plus `parse_id`, once `upload` has sent its parse. It is never sent together with the parse (`parse_and_record`), so parses keep a single path, with `upload`'s gate.
- **`run_id`** = a hash of the record (decided 2026-11-04, #195), not of the upload fingerprint. The normalize fingerprint covers what normalization read, not what it wrote, so a re-import with different output under the same fingerprint would be refused as `RUN_ID_REUSED`.
- **One composite Neurostore config per upload**. Its `config_args` lists the three runs as an ADR 0008 provenance wrapper. This needs a change to Neurostore's `_ingest_record`.
- **Approval**: first uploads and re-uploads after any stage changes both wait for your approval in the ns-pond session. The coverage report shows "N studies changed since upload, by stage".

### Seeing what has run (Q16)

- `ingest report coverage` counts articles by stage, source, run, model and status, and shows how many studies have changed since upload.
- Every import also writes a JSON export for a "Pipeline coverage" dashboard page of its own.

## Phases (Q26)

1. **Catalog v5**: `runs`, `artifacts.run_id`, `ingest runs list`, the coverage report and its JSON export. Then backfill `set-20261101` (64,782 records), the ev1 merge (64,579) and the current normalization build, with provenance rebuilt from the job configs and VISTA-JOURNAL. A record whose text hash doesn't match isn't imported; it goes into the next export.
2. **The bundle contract and the `record` stage**: export, push, submit, status and pull, plus `machines:`, the uv environment groups, adapters on the Hub, and the SU guard.
3. **`evidence`**: the same commands, on LS6.
4. **`normalize`**: merge pondie `normalized-sidecar` and study_schema `feat/normalized-sidecar` first. Imports are a diff keyed by `record_hashes.tsv`.
5. **Upload**: the Neurostore provenance change comes first. Then ns-pond sends the record, first to staging, then as a production batch with your approval.

Each phase that changes how the catalog, the stages or the CLI fit together gets its own `PR-<n>` wiki record, and edits Design, Data safety and Migration in place.
