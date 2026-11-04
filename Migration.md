# Migrating from the pre-catalog pipeline

## What changed for you

| before | after |
|---|---|
| `ingest run --config c.yaml -m ids.jsonl -s download -s extract` | `ingest run -c c.yaml -m ids.jsonl -s download -s extract` |
| `ingest search --query … --label vbm-1995` | `ingest add --query … ` (writes to the catalog, not a file) |
| `ingest download --manifest ids.jsonl` | `ingest run --stage download --manifest ids.jsonl` |
| `ingest extract --manifest ids.jsonl` | `ingest run --stage extract --manifest ids.jsonl` |
| `ingest create-analyses bundles.json` | `ingest run --stage analyses` |
| `ingest upload-analyses` | `ingest run --stage upload` |
| `ingest sync` (was a no-op) | `ingest run --stage sync` |
| `ingest index-legacy-downloads ace <dir>` | `ingest migrate <old-cache>` |
| — | `ingest status`, `ingest show <id>` |

`ingest run --manifest … --stage …` is unchanged in spirit, so the beast
`nohup` invocations keep working with the same shape.

## Settings that are gone

`force_redownload`, `force_reextract`, `ignore_cache_stages`,
`use_cached_inputs` and `cache_only_mode` were five overlapping ways to say
"ignore the cache". They are replaced by fingerprints plus one flag:

```bash
ingest run --refresh extract      # was: force_reextract / ignore_cache_stages
ingest run --refresh all          # everything
```

`stages:` in YAML is replaced by `--stage` on the command line, because which
stages to run is a property of the invocation, not of the configuration.

`neurostore_base_url`, `neurostore_token` and `neurostore_batch_size` are gone —
upload has always talked to Postgres directly and never read them.

New settings: `catalog_root` (default `./.catalog`), `max_attempts` (3) and
`retry_after_hours` (24).

## Running the migration

See [data-safety.md](Data-Safety) for the full sequence and the guarantees.
The short version:

```bash
ingest migrate /data/alejandro/projects/ns-pond/ingestion-cache-indices -c my_config.yaml --dry-run
ingest migrate /data/alejandro/projects/ns-pond/ingestion-cache-indices -c my_config.yaml
ingest status -c my_config.yaml
ingest run --dry-run -c my_config.yaml      # should be nearly all "fresh"
```

## What is not migrated, and why

- **`gather/*`** (1.66 GB, 2.6M rows) memoised "which identifiers belong to this
  article". The catalog's alias table *is* that memo, and it is populated as a
  side effect of migrating `download` and `extract`. Nothing is lost.
- **`.cache/metadata/semantic_scholar/*.json` and `.../pubmed/*.json`** were a
  second, per-provider metadata cache alongside the sqlite one. The sqlite index
  is migrated; these files are left in place and simply stop being read.

## Search tables need no migration

`searches` and `search_hits` are created, empty, the first time a catalog is opened
by code that has them. The schema version does not change, so no backup copy is
taken and earlier code still opens the catalog and ignores them. Searches run
before they existed were not kept ([#119](PR-119-Search-Provenance)).

## Schema v5: runs (#191)

Opening a v4 catalog with this code adds the `runs` table and `artifacts.run_id`, in
place and with no backup copy, since nothing is rewritten
([#191](PR-191-Runs-And-Coverage)). It took 18 s on a copy of the production catalog
(8.6M artifacts). Earlier code refuses a v5 catalog, so every checkout that opens it
must be updated with it.

## Licence ids respelled (#167)

study_schema paper-parse 0.11.0 spells each licence id as its member name (`cc_by`,
`all_rights_reserved`, was `cc-by`, `all-rights-reserved`)
([#167](PR-167-Neurostore-Handoff-And-Links)). The metadata the catalog stored before then
holds the old spelling, which no longer validates, so sync cannot read it. Once, with the
pipeline stopped and before it runs with this code:

```bash
python scripts/rewrite_license_ids.py <catalog root>                        # dry run
python scripts/rewrite_license_ids.py <catalog root> --apply --backup <path>
```

The dry run opens the catalog read-only and counts what it would rewrite by former id.
`--apply` first copies the catalog to `--backup`, then writes each respelled payload as a
new blob and changes only the metadata rows' `blob` and `summary`. A row it cannot
respell safely is left alone and printed with why, and a second run finds nothing to do.

`PAPER_PARSE_VERSION` 13 then re-syncs every article, and every one is uploaded again,
with its text. ns-pond and neurostore deploy together, since each refuses the other's
schema version; neurostore respells the ids it stored in its own migration.

## Rolling back

Delete the catalog directory. It holds no unique data — every artifact points at
files that already existed, and the legacy indices were never modified.
