# Changes

One record per change that is worth explaining: what it replaced, what it
measured, and the questions that shaped it. These are frozen once merged — the
pages describing the system as it stands are [Design](Design),
[Data safety](Data-Safety) and [Migration](Migration), and each change edits
those rather than adding a second copy of them.

| change | what it did | pages |
|---|---|---|
| [#11 Catalog refactor](PR-11-Catalog-Refactor) | replaced the six stage caches with one article catalog keyed on stable identity | [before](PR-11-Before) · [benchmarks](PR-11-Benchmarks) · [profiling](PR-11-Profiling) |

## Adding one

GitHub wikis are flat — a file committed at `Foo/Bar.md` is served at
`/wiki/Bar`, so directories buy nothing and page names are a single global
namespace. That is why these carry a `PR-<n>-` prefix: without it the second
change to want a "Benchmarks" page would have nowhere to put it.

For a change worth recording:

1. Add `PR-<n>-<Short-Name>.md` as its record, plus any `PR-<n>-<Topic>.md`
   pages it needs.
2. Add a row above.
3. Edit the living pages so they describe the system *after* the change.
4. Add the group to [`_Sidebar.md`](https://github.com/neurostuff/ns-pond-ingestion-workflow/wiki/_Sidebar/_edit).

A change that only alters current behaviour needs no record — just edit the
living pages.
