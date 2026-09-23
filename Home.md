# ns-pond-ingestion-workflow

Finds neuroimaging papers, downloads them from whichever source will serve
them, pulls the coordinate tables out, turns those into analyses, and writes
the result to Neurostore and to `ns-pond`.

## The system as it stands

| | |
|---|---|
| [Design](Design) | identity, fingerprints, stages, the command line, choosing a deployment |
| [Data safety](Data-Safety) | how migration avoids losing the corpus |
| [Migration](Migration) | command-by-command upgrade guide |

These describe the pipeline as it is now. Each change edits them.

## [Changes](Changes)

Records of changes worth explaining — what they replaced, what they measured,
and the reasoning. Frozen once merged.

- [#11 Catalog refactor](PR-11-Catalog-Refactor) — replaced the six stage
  caches with one article catalog
  ([before](PR-11-Before) · [benchmarks](PR-11-Benchmarks) ·
  [profiling](PR-11-Profiling))

## Running it

See the [README](https://github.com/neurostuff/ns-pond-ingestion-workflow#readme)
for installation and the command line.
