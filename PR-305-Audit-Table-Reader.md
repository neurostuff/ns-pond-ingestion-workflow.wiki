# #305 One table reader for the audit

The table audit (the Qwen4 auditor that re-reads coordinate tables nu-v23 parsed) had a parser of its own:
`flags.parse`, ported from the auditor bake-off, plus separate cell splitters in the gate, the prompt's module
routing and the null-only check. nspond_tables already reads the same serialised tables for the rest of the
pipeline. #305 makes the audit read every table once, through nspond_tables, and drops the second parser.

## Why

In the CogSynth loss check, 79 tables whose locations were lost had never been chosen by the audit. About 10 of
them are real coordinate tables, holding some 770 locations nu-v23 had read. The audit's parser saw no x/y/z
columns in them. Their headers take forms nspond_tables already reads:

- an unmarked `x | y | z` row (no header markup);
- axis cells spanning two columns;
- a spanned "Talairach Coordinates" that names no axes;
- `Coordinates` over `(X, Y, Z)`.

## What #305 reads

- **`table_audit/table.py`** reads a serialised table once, with nspond_tables' `grid.parse`, `read.header_cells`,
  `coordinate_blocks`, `axis_blocks` and `block_points`. The selector's flags and shapes, the gate's rows and x/y/z
  columns, `coordinate_table`, `null_only` and the prompt's module routing all read from it.
- **Tables nu could not read are audited** (`unreadable answer`), whatever `coordinate_table` says, within the
  readers' length limits: one over `MAX_TABLE_CHARS` still needs `audit_fallback_model`.
- **A table the audit read before stays read.** A change in selection keeps its accepted fixes: its reply is reused
  while its request is unchanged, and judged again by the current gate.
- **The gate** holds a re-read point to the brain's range, not to the x/y/z columns found.
- `GATE_VERSION` and `PROMPT_VERSION` are bumped.

`read.header_cells` is public from neurostuff/coordinate-table-identifier#10; until that merges, ns-pond pins
nspond-tables to its commit.

## Effect

A dry run over the 93,803 audited articles of the production catalog: read-only, no model requests, each table's
request built with #305's reader and compared with the one stored.

| tables | |
|---|---|
| reply reused | 75,387 |
| asked again: prompt changed | 36,592 |
| asked: newly chosen | 6,605 |
| asked: newly chosen, empty table | 491 |

The prompt changes are module routing, now that unmarked header rows are read:

| module | tables |
|---|---|
| +MULTISTAT (statistic columns seen) | 21,772 |
| -NUM (spanned rows no longer counted as ragged) | 5,082 |
| +GROUP | 4,243 |
| +SIDEBYSIDE | 3,952 |
| -NOTCOORD | 3,782 |

Reused replies judged again by the current gate: 60 accepted → rejected, 41 rejected → accepted, 9 no verdict →
another verdict.

## Not changed

- **The selector's score.** `selector.score`'s weights were fitted on the bake-off parser's flags, and the flags
  now come from nspond_tables. The score is used only when `audit_min_score` is set, and no production audit
  config sets it; refit the weights before setting it.
- **The audit fingerprint** does not include the nspond-tables revision. A newer nspond-tables leaves existing
  audits fresh; a reader change that should re-audit bumps `GATE_VERSION` or `PROMPT_VERSION`, as #305 does.
