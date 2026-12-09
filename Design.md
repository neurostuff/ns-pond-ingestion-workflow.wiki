# Design

## One sentence

The pipeline maintains a **catalog of articles**; each article carries one
**artifact per (stage, source)**; an artifact is reused when its **fingerprint**
still matches, and recomputed otherwise.

Everything else follows from that. There is no second way to find out what is
cached, and no stage reaches into the cache on its own.

## The model

```
Article ──< Alias        (pmid / pmcid / doi / neurostore -> article)
   │
   └─────< Artifact      (stage, source) -> status, fingerprint, blob, summary
              │
              └──< Attempt   (append-only: when, ok, error)
```

### Article identity is assigned once and never recomputed

An article gets an opaque `article_id` the first time it is seen. Every
identifier ever associated with it becomes an **alias** pointing at that id.
Enrichment adds aliases; it never changes the id.

```python
cat.register(Identifier(pmcid="PMC10634720"))          # -> "a7Kq2mNp"
cat.register(Identifier(pmcid="PMC10634720",
                        pmid="37961286"))              # -> "a7Kq2mNp", + alias
```

### Two ids, and they are not the same

| | assigned | shape | exists when |
|---|---|---|---|
| `article_id` | by the catalog, at registration | 12 lowercase base32, `lsfb2vznhrfz` | always |
| `base_study_id` | by **Neurostore**, during upload | mixed-case shortuuid-12, `5Qk2mNpXyJKH` | only after a successful upload |

`article_id` has to exist before anything is downloaded, because download,
extract, metadata and analyses all key on it. `base_study_id` cannot exist until
upload has run — where it is either created or *discovered* by matching an
existing base study on DOI or PMID — and most articles never get one. So they
are separate, and the catalog records the mapping: on a successful upload the
`base_study_id` is written as a `neurostore` alias, which makes
`ingest show <base_study_id>` work.

The two shapes are deliberately different so they cannot be confused where both
appear.

#### What goes into an `article_id`

One string: `"<kind>:<value>"`, from the strongest identifier the article had
when it was **first registered** — pmcid, else pmid, else doi, else neurostore.
Nothing else contributes.

| identifiers held at first registration | seed | id |
|---|---|---|
| pmcid, pmid, doi | `pmcid:PMC10634720` | `lsfb2vznhrfz` |
| pmid, doi | `pmid:37961286` | `ckw3v7eecmlk` |
| doi only | `doi:10.1016/j.neuroimage.2023.120` | `6rgtrdiydfza` |

**The id never changes once assigned.** A doi-seeded article that later learns
its pmcid keeps `6rgtrdiydfza` and gains an alias; its artifacts are untouched.
That is the invariant the rest of the catalog rests on.

The consequence is that the id is reproducible for a given first-observation,
not canonical: a catalog that happened to see the pmcid first would have named
the same article `lsfb2vznhrfz`. Two catalogs agree only when they saw the same
identifier first — true for a repeated migration over the same caches, which is
what the reproducibility is for, and false in general. Nothing depends on it
being canonical: `article_id` never leaves the catalog, `ns-pond` paths use the
Neurostore `base_study_id`, and a random id passes every test here except
cross-catalog agreement (`test_a_random_id_would_also_be_correct`).

When a merge does happen, the **older** article keeps its id, since it has had
longer to accumulate artifacts and is therefore the smaller rewrite.

This is the fix for [finding 1](PR-11-Before). Resolution is a single
indexed lookup on `aliases`, so `identifier_aliases`, `expand_target_aliases`
and the four `_hydrate_*_from_cache` copies all disappear.

When two ids that were thought distinct turn out to name one article, the
catalog records a **merge** (`articles.merged_into`) rather than deleting a row.
The older article keeps its id, since it has had longer to accumulate artifacts,
and the other's artifacts are handed over to it. Where both sides hold the same
`(stage, source)`, the better of the two is kept — a success over a failure,
then the more recent. Nothing on disk is ever unlinked by a merge — see
[Data safety](Data-Safety).

`ingest status` reports any artifact left attached to a retired article, and
`ingest repair` hands them over.

### An artifact is what a stage produced for one article

```
(article_id, stage, source) -> status, fingerprint, blob_sha, summary, error
```

`status` is one of:

| status | meaning | retried? |
|---|---|---|
| `ok` | produced, reusable | only if fingerprint changed |
| `failed` | transient failure | yes, under backoff |
| `permanent` | 404, no PMC record, paywalled | never, without `--refresh` |
| `skipped` | source cannot handle this id | no |

Recording `failed` and `permanent` is the fix for
[finding 7](PR-11-Before): a paywalled article stops being retried on
every run, and `tmp/failed_pubget_downloads.txt` stops being necessary.

### A search run is kept

`ingest add --search` records each run in two tables beside the aliases:
`searches` (the query as given, the years, the time, and per provider the query it
was sent and its record, article and no-ID counts) and `search_hits` (provider and
the article a hit resolved to, after registration and enrichment). Hits are read
through `articles.merged_into`, so a merge needs no rewrite and any process may
merge. `ingest searches manifest` selects a run's articles by provider; see
[#119](PR-119-Search-Provenance).

### Fingerprints replace five flags

Today: `force_redownload`, `force_reextract`, `ignore_cache_stages`,
`use_cached_inputs`, `cache_only_mode`. Their interactions are undocumented and
partly contradictory.

Instead, each stage declares what its output depends on:

```python
def fingerprint(self, ctx, article):
    return fp("extract", self.source, EXTRACTOR_VERSION,
              upstream=ctx.artifact(article, "download", self.source).fingerprint)
```

An artifact is **fresh** iff `status == "ok"`, its fingerprint equals the one
computed now, and its blob still exists on disk. Otherwise it is work. Change
the coordinate prompt and every analysis goes stale automatically — which is
what `create_analyses._stamp_matches` already does correctly for one stage, and
is here generalised to all of them.

The only override is `--refresh <stage>`, which ignores freshness for that stage.

### Blobs, not fat rows

The catalog row holds identity, status, fingerprint and a *small* summary (the
handful of fields that get queried or displayed). Anything large is gzipped into
a content-addressed store and referenced by hash:

```
<cache_root>/blobs/ab/abcd1234….json.gz
```

Identical payloads deduplicate for free. For metadata this is the fix for
[finding 4](PR-11-Before): `raw_metadata` goes to a blob, the row
keeps title/authors/abstract/journal/year/license/oa, and the 5.2 GB index
becomes a ~600 MB one.

### One connection, opened once

`Catalog` is a context manager holding a single WAL connection with the schema
created once at open. `load_index()`-per-lookup, and the file descriptor it
leaked each time, are gone ([finding 5](PR-11-Before)).

## Stages

A stage is four things and nothing more:

```python
class Stage(Protocol):
    name: str
    requires: str | None          # upstream stage, or None

    def sources(self, ctx) -> Sequence[str]
    def fingerprint(self, ctx, article, source) -> str
    def execute(self, ctx, batch: list[Work]) -> Iterator[Outcome]
```

The scheduler owns everything else: resolving the selection, asking the catalog
which articles are not fresh, batching them, calling `execute`, recording
outcomes and attempts. Stages never touch the catalog directly, so there is
exactly one place where "is this cached?" is decided.

### One unit of work per article

`download` tries sources in the configured `download_sources` order until one
succeeds, so an article can end up with several successful downloads — 39,533
of 612,685 carry two, and 15 carry three.

`extract` does **not** fan out over them. The analyses stage consumes a single
extraction, so extracting the others produces results nothing reads. It queues
at most one unit of work per article, picking the highest-priority source that
has not been ruled out, and only moves down the list when a source has failed
and run out of retries. A success from any source makes the article fresh.

A source that has since been dropped from `download_sources` — a legacy
migration can record one — sorts after the configured ones rather than
becoming unreachable.

### The stages, in order

```
download → supplements → extract → [reflist] → references → links → linkprobe → table_citations → [passages] → metadata → notices → triage → analyses → [prose] → [resolve] → roles → space → sync → [record] → [evidence] → [normalize] → upload → datasources → [modality]
```

`supplements` fetches and reads each article's supplementary files (PMC's Cloud Service by
PMCID, a stored Elsevier XML's objects, a stored Springer JATS, a stored publisher page), and
`extract` appends them after the extraction's text and tables, so every later stage reads the
article and its supplements as one ([#221](PR-221-Supplements)). An article without any keeps
its extraction fingerprint.

A table keeps the caption and footnote its reader gives it. An ACE table missing either takes the
one in the page's markup around it; a supplementary table whose caption is empty or a label alone
takes the caption paragraph printed just before its rows in the file's text ([#287](PR-287-Table-Captions)).

`record` and `evidence` run away from ns-pond and are imported
([#191](PR-191-Runs-And-Coverage)). Each holds one artifact per extractor family, and
each artifact names the run it came from (`artifacts.run_id`, a row of the `runs`
table: model, adapter, prompt, code commit, machine and job config). Their plans
never have work: what is missing or stale waits for an offload import. A record is
fresh while the parse's text and the parse keys it names are unchanged; evidence and
normalization while the record they read is the article's current one.
`ingest offload export`, `push`, `submit`, `status` and `pull` make a run: a bundle of requests
built with pondie-astra (the prompts the models were trained on), shipped to a machine in
`machines:`, run as Slurm jobs, and imported back ([#192](PR-192-Offload-Record-Stage),
[#193](PR-193-Offload-Evidence-Stage)). `ingest offload import` refuses a row whose text hash or parse keys are not the
parse's, whose record fails study_schema, or that read another record. `ingest runs
list` lists the runs, and `ingest report coverage` counts articles by stage, source,
run, model and status, and the uploaded studies changed since their upload.

`normalize` runs in ns-pond against a vLLM server serving task-design v4, or from answers
an offload run pulled into its answer store ([#258](PR-258-Normalize-Stage-V2)). It reads
the article's current evidence record (its record when evidence was skipped), asks the model
for each task's design (factors, condition kinds and atoms, the inventory task, its family
and confidence), and assembles each analysis's contrast identity from the record's structure
and that design. Contrast key v2 is (kind, measure, task or family, baseline type); the
manipulated axes are in the sidecar but not the key. Answers are stored by model and prompt,
so a rerun under new assembly code asks nothing again. Each group's medical conditions are
linked by pondie to MONDO, with ONVOC derived from the MONDO node, after each item is spelled
out with the paper's own abbreviations ([#261](PR-261-Condition-Fixes-And-Modality)). Each
acquisition's `Modality` entry is pondie's, written by `apply_normalized`.

Each stage requires the one before it, except that `triage` needs both the
tables `extract` keeps and the abstract `metadata` fetched. `triage` decides
which tables earn a model call, and `analyses` makes the call. `space` fills
in the coordinate space for the tables `analyses` left `OTHER`, reading it from
the table's caption and the article's Methods and Results
([#51](PR-51-Coordinate-Space)). Its payload has the same shape as `analyses`,
so `upload` and `sync` read `space` and never `analyses` directly.

With `prose_model` set, prose has the same two steps as tables
([#54](PR-54-Prose-Coordinates)). `passages`, its extraction, reads the
article's own download — its Methods and Results and figure legends, the whole
text when no section is recognised — whether or not an extraction succeeded,
and keeps the passages holding coordinates. `metadata` runs after both
extractions and before both models, and also reaches an article whose only
coordinates are in its passages. `prose`, the model call, reads each passage
with the article's title and abstract, and reads again when the metadata
changes. `resolve` merges its results with the tables' analyses, when there
are any, into the same payload plus a `prose` collection; `space` then reads
`resolve` instead of `analyses`. Where the prose adds nothing, `resolve` names
the analyses artifact it passed through and `space` keys its fingerprint on
that, so switching prose on leaves processed articles fresh.

`metadata` also decides each paper's corresponding authors and their emails, beside
its licences ([#144](PR-144-Corresponding-Authors)). It reads them from the held copies
-- JATS, Elsevier full text, a PDF's extracted text, the page ACE holds -- then PubMed's
affiliations, then OpenAlex. The first source that pairs a name with an email speaks.
A PDF's extraction is part of the metadata fingerprint for this.
It also decides the author list ([#148](PR-148-Structured-Authors)): OpenAlex's, with
each author's ORCID iD, OpenAlex id and affiliations tied to ROR institutions, else
PubMed's, with PubMed filling what OpenAlex leaves out. The corresponding authors are
marked on that list, and the parsed paper carries it whole.

`reflist` runs only when named (`--stage`). `references` runs by default, since the
parsed paper carries its list and a link can name an entry of it
([#58](PR-58-References-And-Citations), [#60](PR-60-Crossref-Reference-Lists),
[#167](PR-167-Neurostore-Handoff-And-Links)). It keeps, for each extraction, the
reference list and every in-text citation with offsets for the marker and its
sentence in that extraction's text:
- XML links are exact (`xref`, `ce:cross-ref`);
- publisher HTML links are placed by their context;
- where the download marks nothing, the text is matched against `reflist`'s Crossref
  list.

`reflist` fetches that list by DOI, and OpenAlex names its bare-DOI entries.

`table_citations` keeps, for each table of the extraction triage judges, the sentences of its
text that cite it, with offsets ([#299](PR-299-Table-Citations)). A citation is found from the
markup's links to the table (JATS `xref`, Elsevier `ce:cross-ref`, publisher HTML anchors),
placed as `references` places its citations, and from the table's label in the main text. It
runs by default with no network, and no stage reads it yet: its fingerprint chains on the
extraction's, so it moves no other stage's.

`links` and `linkprobe` find each paper's links and whether the data they name holds
NIfTI files ([#167](PR-167-Neurostore-Handoff-And-Links)). `links` uses no network: it
reads the source's markup, a URL pattern over the text, the supplementary material and
the reference list's dataset DOIs, and keeps each occurrence's offsets in the synced
text, so a link's section, `data_availability` among them, comes from the parsed paper.
`linkprobe` asks OSF for a project's file listing and OpenNeuro for a snapshot's
modalities, and records `has_nifti` with what it saw and when. An answer that could still
change (no NIfTI seen, or the project private or gone) is asked again after 90 days; a
NIfTI seen is kept. Sync writes the links into the parsed paper, and its fingerprint
takes the probe's answers, so an article goes back to neurostore only when one changed.

`upload` posts the parsed paper, the coordinate parse and the text to neurostore's
`study-schema-uploads` route. neurostore takes ownership of the base study, keeps the
text as one of its full texts and the licences as categories, and stores each link. A
`SCHEMA_VERSION` refusal stops the run rather than failing each paper, and an upload
neurostore followed through a merge counts as uploaded.

A paper uploaded before goes as a revision of the parse neurostore holds
([#243](PR-243-Carry-Claims)): each of that parse's analyses gets a verdict (accept, edit,
split, merge, or omit, with an add for each new analysis), and neurostore copies the claims
stored against it along the replacing verdicts. Each upload keeps the parse it sent as its
blob, and its summary keeps the text it read and the revisions since the paper's first
parse. A paper whose stored parse is not kept, and is not under `upload_revised_root`, is
held back rather than superseded. A 27B record stays fresh through revisions that carry
every analysis and keep or extend the text, so only papers with an omit or an add go back
to the model.

`datasources` reads the text of each paper sync wrote and did not retract, and records
the studies, consortia and repositories it names ([#190](PR-190-Data-Sources)). Each hit's
sentence says whether the paper's data came from the source, went to it, or only borrowed
its protocol or template, so a match is `used`, `deposited`, `borrowed`, `mentioned`,
`references_only` or `unsectioned`. It searches for the dictionary `ingest data-sources pull`
keeps in the catalog, made from the curated TSV alone: re3data's, SciCrunch's and JPND's
records add ids to the entries they join, and the rest are candidates for the TSV. Its
fingerprint carries the dictionary's digest. No stage reads it; `ingest data-sources export`
writes the matches for neurostore's `manage data-sources link-matches`.

`modality` reads each paper's acquisition modalities for its neurostore base study
([#229](PR-229-Base-Study-Modality)). It reads every article neurostore knows: one sync
wrote, or one held under a `neurostore` id, which includes papers with no coordinate tables.
A paper's modalities are what its normalized records' acquisitions state, as pondie's
`Modality` normalizer reads them, in study_schema's spelling
([#261](PR-261-Condition-Fixes-And-Modality); [#228](PR-228-Acquisition-Modality) wrote
ns-pond's own `acquisition_modality` before). Where the records
state none, they are read from the methods section of the extraction triage judges, or from
the whole text when no heading names one; a review gets no text reading. It runs only when
named. `ingest modality export` writes one row per base study, a record's reading over the
text's.

`download` and `extract` remain thin adapters over the four existing
extractors — the heterogeneity of pubget / elsevier / ace / pdf is the reason
the system exists, not an accident to be normalised away.

### Nothing loads the whole corpus

`plan` yields batches. `execute` consumes a batch. Results are recorded per
batch. A run over a fifty-article manifest touches fifty articles' worth of
memory, which is the fix for [finding 6](PR-11-Before).

## The command line

The old CLI had `run`, `search`, `download`, `extract`, `create-analyses`,
`upload-analyses`, `index-legacy-downloads`, and a `sync` that was `pass`. Some
took `--manifest`, some took a positional JSON file, and the `extract` command
hydrated its inputs differently from the orchestrator.

The new one has five verbs and one mental model:

```
ingest add      <ids | --query | --file>   register articles
ingest run      [--stage …] [--select …]   advance them
ingest status   [--stage …]                what state is everything in
ingest show     <id>                       everything known about one article
ingest migrate  <old-cache-root>           import pre-refactor caches
ingest refresh-text [--dry-run]            rebuild extraction text in place
```

`refresh-text` is for a change that touches only the text, such as pubget keeping
superscripts. It rebuilds each JATS extraction's text from its download and keeps
the extraction's fingerprint, so no stage re-runs. It replaces the corpus copy of a
text only where that copy is byte-identical to the old text
([#59](PR-59-Text-Refresh)).

### `add` — the interface for new studies

```bash
ingest add 37961286 PMC10634720 10.1016/j.neuroimage.2023.120    # ids, any kind
ingest add --file pmids.txt                                      # one per line
ingest add --manifest staging/manifests/fmri-pet-2010.jsonl      # existing JSONL
ingest add --query '(fmri OR PET) AND ...' --start-year 2010     # PubMed search
```

`add` resolves and registers; it downloads nothing. It prints what was new and
what was already known, so adding a manifest twice is visibly a no-op. A
`--search` run is kept and given an id; `ingest searches list` and
`ingest searches manifest <id> --found-by/--only-found-by <provider>` read it back.

#### Discovering work from Neurostore

The pipeline is otherwise one-way: `sync` writes `ns-pond`, and nothing reads
Neurostore looking for articles. `--from-neurostore` is the inbound path. It
reads the database the upload stage writes to, so the two cannot drift, and
takes group-level base studies that **are in a studyset** and have **no
`source='llm'` study**:

- *in a studyset*, because that is what marks a base study as one someone wants;
- *no llm study*, because that is exactly what this pipeline would add;
- *group level*, because meta-analyses are not papers to extract coordinates from.

It registers the `base_study_id` alongside the DOI, PMID and PMCID from the same
row. That matters: an article known only by its `base_study_id` is inert — no
download source can address it — so the bibliographic ids are what make it
actionable. Base studies with none of the three are skipped and counted.

Run against the staging database, the filter picks out:

```
base_studies, all levels          :    42,930
level = 'group'                   :    42,751
... and in a studyset             :    41,999
... and already has an llm study  :    27,126
... and has NO llm study  <-- work:    14,873
    of those, no doi/pmid/pmcid   :       218  (skipped)
    actionable                    :    14,655
```

The 27,126 with an llm study line up with the 27,411 rows in the legacy upload
cache, which is a useful check that the filter means what it says.

Discovery composes with migration rather than duplicating it. Migrating the
legacy caches first and then discovering 295 base studies:

```
$ ingest migrate <legacy>   ->  catalog articles: 0 -> 96,418
$ ingest add --from-neurostore --limit 300
  neurostore: 295 base studies with no llm study yet
  295 identifiers resolved to 65 new articles (230 already known)
```

230 of the 295 were already in the catalog from migrated downloads, so they
gained a `neurostore` alias on their existing article instead of becoming
duplicates, and they plan as `fresh` at download — the work already done is not
redone.

### `run` — advance the catalog

```bash
ingest run                                   # every stage, everything pending
ingest run --stage download --stage extract  # just these
ingest run --select new                      # only never-attempted articles
ingest run --select failed                   # retry transient failures
ingest run --select stale                    # fingerprint changed
ingest run --manifest x.jsonl                # restrict to a set
ingest run --refresh create_analyses         # ignore freshness for one stage
ingest run --dry-run                         # print the plan, touch nothing
```

Default `--select pending` means *new + stale + retryable-failed*: "do the work
that needs doing". This is the piecemeal interface — any stage, any subset, any
time, with the cache deciding what is actually recomputed.

`--dry-run` prints the plan instead of executing it, so the answer to "what will
this run do?" never requires reading the code:

```
$ ingest run --manifest vbm-1995.jsonl --dry-run
selection: 4,812 articles from vbm-1995.jsonl

  download          1,204 pending      3,608 fresh
  extract             887 pending      3,201 fresh      724 blocked (no download)
  create_analyses     887 pending      2,918 fresh    1,007 skipped (no tables)
  upload            1,113 pending      3,699 fresh
  sync              1,113 pending      3,699 fresh
```

### `status` and `show` — answering questions without a REPL

```
$ ingest status
catalog: 463,584 articles

stage                 ok      failed   permanent     skipped       ready
download         463,584       2,110      18,442           0           0
extract          226,523       1,004       5,118           0     231,053
…

ready = the upstream stage succeeded and this stage has no entry yet.
```

Columns count **articles**, not artifacts, so they stay comparable with the
catalog total; a stage that runs per source takes the best state any of its
sources reached. `ready` answers "how much work is queued at this stage right
now", which a run's plan does not — a plan cascades, so a downstream stage
reports `blocked` because its upstream has not run *in that pass*.

```

$ ingest show PMC10634720          # or 5Qk2mNpXyJKH, once uploaded
article lsfb2vznhrfz
  aliases   pmcid PMC10634720 · pmid 37961286 · doi 10.1101/2023.10.21.563317
            · neurostore 5Qk2mNpXyJKH
  download  pubget    ok    2026-04-29  blob 3f2a…  2 files
  extract   pubget    ok    2026-04-29  blob 91bc…  6 tables, 4 with coordinates
  analyses  —         ok    2026-04-29  blob c40d…  4 collections, 61 coordinates
  upload    —         ok    2026-04-29  base_study 5Qk2mNpXyJKH
```

## Choosing a deployment

Switching between staging and production used to mean editing six coupled
settings — ssh host, ssh user, container name, docker network, forward port,
password — with nothing checking the combination. `main` shipped a mismatched
pair as its defaults: `upload_ssh_host: neurostore.xyz` (staging) alongside
`store-store-pgsql17-1` and `nginx-proxy`, which is what an unprefixed `store`
compose project on the shared network looks like. That is why the shipped
config did not work anywhere.

It is now one line:

```yaml
neurostore_env: staging     # or dev, or production
```

| | ssh | container | port |
|---|---|---|---|
| `staging` | `jdkent@neurostore.xyz` | `neurostore-staging-store-store-pgsql17-1` | 6543 |
| `dev` | `jdkent@neurostore.xyz` | `neurostore-dev-store-store-pgsql17-1` | 6544 |
| `production` | `james@neurostore.org` | `store-store-pgsql17-1` | 6545 |

Docker names containers `<compose-project>-<service>-<index>`, so these are
deployment facts that cannot be derived from the hostname — hence a table
rather than a rule. The forward ports differ so two environments can be open at
once without colliding on localhost.

The profile sits above the field defaults and below everything an operator
sets, so a single value can still be overridden:

```yaml
neurostore_env: production
upload_local_forward_port: 7000     # this wins
```

Precedence, highest first: CLI flags > YAML > environment variables >
environment profile > field defaults.

`staging` and `dev` were read off `docker ps` on the live host. **`production`
is inferred** from `store/docker-compose.yml` and has not been verified against
the live host — confirm it before uploading there.

Every connection logs which deployment it reached, to the console as well as
the file:

```
[INFO] Connecting to the staging database: jdkent@neurostore.xyz
       -> neurostore-staging-store-store-pgsql17-1:5432
```

## Configuration

`Settings` loses the dead fields (`neurostore_*`, `verbose` which nothing read)
and the five cache flags, and gains nothing. Logging gains a real level so that
an 8.1 GB `pipeline.log` of `filelock` debug output cannot happen again.

## What is deliberately not changed

- The four extractors, and their differing storage layouts. Normalising them is
  a separate change with its own migration risk; the catalog records wherever
  the bytes already are.
- The `ns-pond` output layout, `stage1/analyses.json` and `pmids.tsv`. These are
  a contract with pondie.
- The upload SQL and its Neurostore schema assumptions.
