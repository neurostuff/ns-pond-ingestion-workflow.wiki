# ns-pond-ingestion-workflow

Finds neuroimaging papers, downloads them from whichever source will serve
them, pulls the coordinate tables out, turns those into analyses, and writes
the result to Neurostore and to `ns-pond`.

## Architecture

**[Replacing the stage caches with one article catalog](Catalog-Refactor)** —
the current design, how it was measured, and the reasoning behind it.

- [What the pipeline did before](Current-Behavior)
- [Design](Design)
- [Benchmarks](Benchmarks)
- [Profiling](Profiling)
- [Data safety](Data-Safety)
- [Migration](Migration)

## Running it

See the [README](https://github.com/neurostuff/ns-pond-ingestion-workflow#readme)
for installation and the command line.
