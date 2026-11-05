# #195 Record upload

Phase 5 of [Offloaded stages](Proposal-Offloaded-Stages): the `record_upload` stage sends each article's schema-extraction record to Neurostore, together with the runs that made it. It is built against neurostore#1910 (ADR 0018) and neurostore-spec#121. This PR uploads nothing.

## What is sent, and when

A record is sent when both of these hold:
- one source's chain (`record` → `evidence` → `normalize`) is fresh at every stage, where a `skipped` stage counts as done and the record itself must be `ok`;
- the article's current parse (sync's `parse_id`) has been uploaded by `upload`, because Neurostore attaches a record to a stored parse (`UNKNOWN_PARSE` otherwise).

Only one source is sent per article. A chain with output at every stage beats one with a skipped stage, and among equals the first source by name wins. Sources are never mixed. The record sent is the last one in the chain with output: the normalization's, or the evidence record when normalization was skipped.

    {"record": ..., "parse_id": ..., "base_study_id": ...,
     "run_id": "ns-pond-<sha256 of the record, 32 hex>",
     "pipeline": {"name": "ns-pond", "version": "<record>+<evidence>+<normalize versions>",
                  "runs": [<each run with output, as the catalog first kept it>]}}

A record whose parse isn't on Neurostore yet waits for `upload`. It is never sent together with the parse (`parse_and_record`), which was decided 2026-11-04 in place of the proposal's choice.

Each run is sent without `config`, `bundle_id` or `imported_at`, because Neurostore refuses fields it doesn't list. Run ids follow from what made the run (#191), and a rerun is sent with the fields it was first kept with. So a rerun lands in the record's existing Neurostore config, and a refit or a new adapter gets a new one.

`run_id` is a hash of the record:
- Sending the same record again is a replay, and Neurostore changes nothing.
- A newer record from the same runs replaces the old one in the same config.

Decided 2026-11-04 in place of the proposal's hash of the upload fingerprint. The normalize fingerprint covers what normalization read, not what it wrote, so a re-import with different output would reuse the `run_id` and be refused as `RUN_ID_REUSED`.

The stage's fingerprint covers the API URL, the `parse_id`, each chain artifact's stage and run, and the last artifact's fingerprint.

## Answers

They are handled as for a parse upload (`neurostore_ingest`):
- Retries, the health check and StopRun work the same way.
- A refusal is recorded at once. `RUN_CONFLICT` and `UNKNOWN_PARSE` are refusals.
- Each article and source has its own artifact, `upload/neurostore_record_<source>.json`, kept beside the parse's.
- A dry run writes the body under the ingester's dry-run root and records nothing.

## Not done here

- **Phase 4's normalize artifact.** The stage sends the normalization's payload as the record, which is phase 4's decision (the whole normalized record). Today's imported normalizations are per-study derived tables, so the tests stand in for phase 4's artifact. The PR stays a draft until phase 4 lands.
- **The staging test.** It runs once staging is running #1910 and phase 4 has landed. First about 200 papers, each checked to come back exactly as sent, then every complete chain, to measure query performance. Nothing goes to production.

## Tests

`tests/pipeline/test_record_upload.py` uses the real paper 26klegjq7mhi and its 27B record and ev1 evidence, against the contract-checked Neurostore stand-in. It covers:
- the body and its three runs;
- the run_id rules;
- waiting for the parse;
- an incomplete chain;
- a skipped normalization;
- a `RUN_CONFLICT`;
- a dry run.

220 tests pass on beast, including these and the ingest, mock and sync-then-upload suites.
