# #192 Offloaded record stage

*Opened 2026-11-04. Frozen once merged. Phase 2 of [Offloaded stages](Proposal-Offloaded-Stages),
stacked on [#191](PR-191-Runs-And-Coverage). The system as it stands is in [Design](Design).*

#191 recorded runs made away from ns-pond and imported the sets already collected. This change
makes the run itself: ns-pond writes the requests, ships them to a cluster, submits the jobs,
watches them, and imports what they write. Nothing on the cluster reads the catalog.

## The bundle

One run of one stage on one machine. A directory, the same on both sides:

| file | holds |
|---|---|
| `bundle.json` | the run (its `runs` row: the kept run it repeats, or a new one under its `minted_id`; many bundles can make one run), the run spec, the machine, the shards |
| `inputs/<shard>.jsonl` | per article: `article_id`, `text_sha256`, the parse keys listed, the request as sent (message, chat-template arguments, `max_tokens`), its input tokens |
| `skipped.jsonl` | articles whose request is over the spec's `max_input_tokens`, imported as skipped |
| `results/<shard>.jsonl` | per article, written by the job: the answer (a compact record), finish reason, error, tokens, wall time |
| `state.json` | ns-pond's side only: when it was pushed, each shard's Slurm job, each shard's import |

The run spec (`configs/offload/ns-27b-e.json`) is the model and how it is run: model and
base revision, adapter as `repo@commit` with its sha256, prompt and schema versions, the vLLM
settings, shard size, the input cap and the job time limit.

## The prompt is pondie's

The requests must be the bytes the 27B was trained on. They are built with **pondie-astra**
([neurostuff/pondie#32](https://github.com/neurostuff/pondie/pull/32)): the astra-distill
prompt, compact format and frozen extraction-record schema, moved out of pondie's experiment
scripts into a standard-library package. ns-pond pins it with `#subdirectory=`, because
pinning pondie itself clashes (another study-schema pin; spacy, nltk, linkml).

- Old and new code build byte-identical bodies for the 1,992 papers of the 10-28 shards
  s001–s004. 1,843 of them also equal what that run sent; the other 149 papers' parse or text
  changed since.
- `from_compact` with the packaged schema restores the collected set's records exactly: 455/497
  of s001 (the other 42 were re-run by later shards), all of s090 and s120.
- In ns-pond, a test exports a real paper (26klegjq7mhi) and checks the request equals the body
  its 10-31 run sent, and its NuExtract3 token count (15,089) equals the shard's.

Export reads the parse's own text (`parsed_paper.json` `text_path`, universal newlines) and
leaves out an article whose text no longer hashes to the parse's `text_sha256`, which import
would refuse. Training preferred the pubget text; the parse names one text, and the import
check needs that one.

## On the machine

`machines:` in the settings, one entry each: SSH alias, `work` and `scratch`, partition and
account, the serve and train pythons and their dependency groups, `hf_home`, the job
environment (the machine's compiler and vLLM traps), `max_queued`, SU per node-hour and an SU
cap. Every command goes over the alias with BatchMode: it reuses a connection you opened (MFA)
and never prompts, and stops when the connection is closed.

- `push` copies the bundle, the job's two scripts, and the adapter from the Hub at its commit,
  checked against the spec's sha256, once per commit (`<work>/adapters/<repo>/<commit>`). The
  token is `HF_TOKEN`, read from the environment only like every secret; the cluster never holds one.
- `submit` writes one Slurm script per shard and submits as many as the queue has room for
  under `max_queued`. A shard is submitted once; `--again` resubmits it, and the job resumes
  from its answered rows. It prints an estimate (input tokens over the last measured rate of
  the version on that machine, else each shard's time limit) and refuses one over the cap
  without `--yes`.
- The job (`cluster/job.py`, standard library) merges the adapter into scratch once per commit,
  after checking its sha256, under a lock so shards starting together do not race; serves it
  with vLLM; and sends each request. It and `cluster/merge.py` are pondie's `eval_record.py` and
  `merge_adapter.py`, with the same serving flags, taking paths instead of a model-family lookup.
- `pull` fetches each shard whose job completed and imports it whole through #191's importer.
  An answer cut at the length limit or not JSON is skipped; a request that failed is failed
  and waits for `submit --again`. A shard missing rows, or whose job ended otherwise, is left.
- `setup` checks the serve and train environments against the `infer-<machine>` and
  `merge-<machine>` groups in `pyproject.toml` (read from the file: an editable install keeps
  the groups it was installed with), the base model, the directories and the partition.

## Smoke test, Vista gh-dev, 2026-11-04

Against the catalog copy, 18 papers: `setup` passed every check (serve and train environments
match `infer-vista` and `merge-vista`, base model, directories, partition); `export` took 20 due
articles (61,440 already fresh) into one shard of 18 and 2 skipped as over 46k tokens; `push`
copied the bundle and the adapter at its commit in 67 s. `submit` found a bug: TACC's submit filter
prints a banner on stdout before sbatch's job id, so the id was not read and the shard would have
been submitted twice; it is now read from the last line, and the cluster tests replay the banner.

Job 1122428 ran on gh-dev in 16 min 36 s: merging the adapter into the base took 3 min (load,
merge, save; the MTP tensors copied, the vision tower left out), vLLM came up at 880 s, and the
18 requests took 107 s (71,127 output tokens). `pull` imported 14 ok, 4 refused (failing the
extraction-record schema) and the 2 skipped. The 18 were the papers due on the copy, which are
the backfill's refusals, so the shard is a sample of the hard cases:

| paper's backfill result | papers | now |
|---|---|---|
| text hash differed from the parse | 10 | ok, made from the parse's text |
| named parse keys the parse lacks | 1 | ok |
| failed the schema | 4 | failed the schema again, at the same analyses |
| no record | 3 | ok |

The 4 schema failures are the model's (details of a conjunction, a decoding, an "other"
analysis, a missing `measure`), as in the 1,101 the backfill refused. The copy's `runs` table
was given its `fit` column by hand before the pull; the smoke bundle predates run ids by
identity, so its run is `ns-27b-e-20261104-2048`.

## Not done here

- The record stage in-process against a local endpoint: its plan still has no work.
- Building the environments on a machine. The groups pin what Vista and LS6 hold, and `setup`
  checks against them.
