# #191 Runs and coverage

*Opened 2026-11-04. Frozen once merged. Phase 1 of
[Offloaded stages](Proposal-Offloaded-Stages). The system as it stands is described in
[Design](Design), [Data safety](Data-Safety) and [Migration](Migration).*

Schema extraction (the 27B on Vista), evidence (ev1-full) and normalization (beast) ran
outside ns-pond, and the catalog knew nothing of them: a collected record's only
provenance was the placeholder `extraction_metadata` `vista-compact` / `0`. This change
records each run and each article's output of it, and imports the three sets already
collected. Nothing here calls a model or submits a job.

## What the catalog holds

Schema v5:

- **`runs`**, one row per run: `run_id`, `kind` (model / migration), `stage`, `source`,
  `pipeline`, `version`, `model`, `adapter`, `prompt_version`, `schema_version`, `fit`,
  `code_commit`, `machine`, `config` (JSON), `bundle_id`, `created_at`, `imported_at`.
- **`artifacts.run_id`**, null for the stages ns-pond runs itself.

A run is its model and inputs. Its **identity** is `kind`, `stage`, `source`, `version`,
`model`, `adapter`, `prompt_version`, `schema_version` and `fit`. The code that drove it
(`pipeline`, `code_commit`), where and when it ran, and the job settings in `config`
(shards, `max_len`, vLLM flags) are not part of it.

One identity is one run under one id, `minted_id` (`<version>-<12 hex of the identity>`).
A rerun with the same model and inputs, such as the papers a run missed, is that run:
`ingest offload export` gives the bundle the kept run as it was first kept (its first
`created_at`, `machine` and `code_commit`), and `record_run` refuses a second id for one
identity. So the 2026-10-28..31 waves of 27B jobs are one record run, their per-wave
settings in its `config.waves`. A `run_id` names one run for good: keeping another
identity under it is refused too.

`fit` is the fingerprint of the fitted model a normalize run assigned with (the contrast
classifier, citation index and contrast sets). Assigning new papers with an existing fit
keeps the run; a refit is a new run. The backfilled build fitted and assigned at once,
so its `fit` is the build's (its `built`, code hashes, parameters and vocabulary).

Neurostore keys a record's config on these runs (neurostore ADR 0018, neurostore-spec
#121), so a rerun lands in the record's existing config.

## The stages

`sync → record → evidence → normalize → upload`, one artifact per extractor family
(`ns-27b` for the backfill). They run only when named, and their plans never have work:
what is missing or stale counts as blocked, "waits for an offload import".

| stage | fingerprint |
|---|---|
| `record` | run identity + the parse's `text_sha256` + the parse keys the record names that the parse still has |
| `evidence` | run identity + `text_sha256` + the record artifact's fingerprint **and its content digest** |
| `normalize` | run identity + the record's content digest + the vocabulary release (`config.vocabulary`) |

A parse change that keeps a record's keys leaves the record fresh; one that drops a key,
or a new text, makes it stale. The evidence fingerprint takes the record's content as
well as its fingerprint, which the proposal does not: a second run of one model is the
same identity, can word the record differently, and evidence cites the record's values.

The content digest (`record_digest`) is the sha256 of the record's canonical JSON without
`extraction_metadata`, which says who made a record, not what it holds.

## Import

`ingest offload import RUN.json RESULTS.jsonl[.gz] --catalog DIR`. Each row:
`article_id` or `base_study_id` (through the `neurostore` alias, which wins), `status`
(`ok`, `skipped`, `failed`), `reason`, `text_sha256`, `record`, and for evidence and
normalize `record_digest` of the record they read. The row format is what the bundle's
`results/<shard>.jsonl` will be in phase 2.

A row is refused, and recorded `failed` with the reason:

- its text hash is not the parse's;
- it names a parse key (`coordinate_sets[].local_id`, `analyses[].source_table_analysis`)
  the parse does not have;
- its record fails study_schema's `extraction-record` JSON Schema;
- (evidence, normalize) the record it read is not the article's current record of the
  same source.

A refusal never replaces an OK artifact of another run. An unknown article is counted and
left out. `skipped` (too long, no prediction) counts as done. Import replaces
`extraction_metadata` with the run: `extractor_model` the run's model,
`extractor_version` its `run_id`, `source_text_hash`, `extraction_date`. Evidence records
carry the record run's, not the evidence model's.

## Seeing what ran

- `ingest runs list`: each run, and its articles by status.
- `ingest report coverage`: articles by stage, source, run, model and status, and the
  uploaded studies whose sync (a different `parse_id`), record, evidence or normalize
  artifact changed after their upload.
- Both read the catalog read-only. The report, and every import, writes the JSON export
  to `<catalog>/coverage.json` for the dashboard page.

## The backfill

`scripts/offload_backfill.py` turns the collected sets into runs and results. The runs
come from pondie's job configs and `VISTA-JOURNAL.md`:

| run | stage | made by | from |
|---|---|---|---|
| `ns-27b-e-20261028-s000` | record | Qwen/Qwen3.8-27B + `jdkent/qwen3.8-27b-ns-record`, setup e, `max_len` 49,152 | shard s000 |
| `ns-27b-e-20261028` | record | same, `max_len` 65,536 | s001–s084 |
| `ns-27b-e-20261030` | record | same | s085–s103, jobs 1110622–1110640 |
| `ns-27b-e-20261031` | record | same | s104–s136, jobs 1112034– |
| `ns-ev1-20261102` | evidence | numind/NuExtract3 + `jdkent/nuextract3-ns-evidence` | `set-20261101-ev1` |
| `astra-norm-20261031` | normalize | SapBERT + MiniLM + MONDO + taskcat, MONDO 2026-09-01 | `astra_norm/out_all/current` |

**Weights.** Both adapters are private Hub repos, tagged `v1`, and each run names its
adapter as `repo@commit`:

| adapter | repo | commit |
|---|---|---|
| `r3-27b-full/adapter-final` | `jdkent/qwen3.8-27b-ns-record` | `dbfd846bd3e1259039eb2f3117dc12bd733c640a` |
| `ev1-full/adapter-final` | `jdkent/nuextract3-ns-evidence` | `ea9be65e535cec75ba9a03dc637352b96d07e9b6` |

Each repo holds the adapter as trained on Vista (sha256 checked on Vista, on beast and on
the Hub), its training config and log, and a card. Its `adapter_config.json` names the base
model by its Hub id and revision, where the trained copy named a Vista path.

**Text hash.** The records carry none. The converter reads the `Text:` of the prompt the
paper's shard sent and compares it with the parse's text file decoded the way the prompt
builder read it (`read_text`, universal newlines). When they match, the row carries the
file's sha256, which is the parse's `text_sha256`; otherwise the prompt text's own
sha256, which import refuses. Of 64,782 papers: 62,736 the parse's text, 2,030
another text, 16 no parse.

**Normalization.** The build normalized 51,491 records: 14,910 Astra's, left out (the
catalog holds no Astra record), and 36,581 of the 27B's from an earlier collection
(`records_all`). Each study's payload is its rows of the build's derived `analyses`,
`tasks`, `conditions` and `groups_medical` tables. A study whose record changed since
that collection is refused as built on another record.

**Size.** The records gzip to 0.42 GB as blobs, the records with evidence to 1.09 GB
(measured on a 1,500-record sample of each before the run).

### Against a copy of the production catalog

Copied 2026-11-04 to `beast:/home/james/offload-backfill-20261104/catalog` (6.7 GB, 8.6M
artifacts). The v4 → v5 migration took 18 s and no copy.

Each run imported in turn (`ingest offload import`), rows by what was recorded:

| run | rows | ok | skipped | refused | text hash | schema | parse key | no parse | no / other record | wall |
|---|---|---|---|---|---|---|---|---|---|---|
| `ns-27b-e-20261028-s000` | 463 | 438 | 4 | 21 | 15 | 6 | 0 | 0 | — | 60 s |
| `ns-27b-e-20261028` | 38,498 | 36,215 | 79 | 2,204 | 1,689 | 420 | 89 | 6 | — | 25 min |
| `ns-27b-e-20261030` | 9,346 | 8,982 | 45 | 319 | 100 | 167 | 50 | 2 | — | 7 min |
| `ns-27b-e-20261031` | 16,475 | 15,613 | 65 | 797 | 220 | 508 | 55 | 14 | — | 10 min |
| `ns-ev1-20261102` | 64,589 | 61,242 | 10 | 3,337 | 2,022 | 0 | 193 | 22 | 1,099 / 1 | 69 min |
| `astra-norm-20261031` | 36,570 | 32,116 | 0 | 4,454 | — | — | — | — | 2,598 / 1,856 | 40 s |

- **Records**: 61,248 kept of 64,782, 193 skipped as too long, 3,341 refused. The text
  hash refuses 2,024, the papers whose prompt read another text than the parse holds
  now; study_schema refuses 1,101 (records the 27B wrote that the schema does not
  allow); 194 name parse keys the parse no longer has; 22 have no parse.
- **Evidence**: 61,242 kept. It is refused wherever its record was (1,099 "no record of
  this source", and the same text-hash and key refusals), and once where its record is
  not the one evidence read.
- **Normalization**: 32,116 kept. 2,598 studies' records were refused, and 1,856 were
  normalized from a record the later collection replaced, so are refused as built on
  another record.
- Six rows' `base_study_id` is held by another article than their `article_id` (the
  pair was merged since): the base study's article was taken.
- Article counts in `ingest runs list` are one or two lower than rows where two rows
  land on one merged article.

`ingest report coverage` on the copy took 37 s before the import and reports, after:
60,913 of the 66,490 uploaded studies changed since upload (record 60,913, evidence
60,908, normalize 31,835, sync 0). That is every imported record: none of them has
been uploaded yet. Sync, the only stage an upload already covers, shows no drift.

The import writes one blob per kept artifact; the import's peak resident memory was
470 MB (evidence).

## Deploying

A v5 catalog is refused by code at v4 ("update the code instead"), so once the
production catalog is opened by this code every checkout that opens it must be at this
commit or later. The migration only adds a column and a table, so it takes no backup
copy. Importing into production waits for James's approval.
