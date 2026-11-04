# #189 MinerU PDF extractor

*Opened 2026-11-03. Frozen once merged. The system as it stands is described in
[Design](Design) and [Data safety](Data-Safety).*

Some publisher PDFs have a text layer that maps math symbols to digits: the minus is
read as `2` and `=` as `5`, so `x = -22` comes out as `x5222` (#106). Docling reads that
layer for both the text and the table cells. Since #108, extract sets such a PDF
aside as holding nothing. On beast that was 1,513 PDFs. This change reads every PDF
with MinerU first. MinerU reads each page from its image, so the layer does not
reach it. Docling reads only the PDFs MinerU cannot.

## Measured, 2026-11-03 on beast

Each reference is an ACE coordinate triplet, with its sign, from the same article. A
triplet counts as found when its x, y and z are three consecutive numbers in one table
row. Run dir: `staging/mineru-vs-docling-20261103/` (README, `src/score.py`).

**25 PDFs set aside as symbols-as-digits** (all Wiley; 643 triplets, 546 negative):

| engine | found | negative found | time |
|---|---|---|---|
| Docling, production settings | 96 (15%) | 0 | 85 s |
| Docling, full-page RapidOCR | 81 (13%) | 0 | 24 min (CPU OCR) |
| MinerU `--tier advanced` | 630 (98%) | 533 | 10 min, one RTX 3070 |
| MinerU `--tier advanced --ocr-mode ocr` | 630 | 533 | 12 min |
| Docling VLM pipeline (granite-docling-258M), 2026-11-04 | 465 (72%) | 395 | 67 min |

**25 PDFs extract kept** (15 open-access, 10 Wiley; 530 triplets, 470 negative):
Docling 432, Docling VLM pipeline 459, MinerU 529. MinerU found fewer than either
Docling in no article.

- **MinerU's misses are not its errors.** On the set-aside PDFs, all 13 were ACE
  combining x, y and z across side-by-side column groups. On the kept PDFs, the one
  miss was a triplet that is in no table.
- **Docling's misses on the kept PDFs were garbled tables.** In 4 articles the
  minus came out as `"`, `)` or `2`, or was dropped, although their text passed the
  detector. The set-aside count understates how many tables are garbled.
- **Full-page OCR does not fix Docling's tables.** It fixed the prose, but table
  cells still read `250 22 28` for `-50 22 28`.
- **Docling's own VLM pipeline is the like-for-like test, and it still loses.** It
  reads page images, as MinerU does, and fixes most signs. But it found fewer than
  MinerU in 31 of 50 articles and more in none. It failed on one PDF outright, dropped
  a table's body or a whole column in others, and misread cells elsewhere: a lost
  sign, a Brodmann area merged into x, rows run together. It took 159 s an article
  against MinerU's 25 s.
- **The prose needs `--ocr-mode ocr`.** In its default mode MinerU still takes
  prose from the text layer (`P 5 0.38`); with `--ocr-mode ocr` that dropped to
  zero. The tables are the same either way, so the pipeline uses `ocr`.
- **No lost tables.** Counting every coordinate-like row beyond what ACE covers,
  MinerU had 1,161 and Docling 1,156. The rows only Docling had were its garbled
  readings and rows it merged across lines.

## Choices

- **An ordered list, not a switch.** `pdf_engines` defaults to `[mineru, docling]`,
  ordered the way `download_sources` is. A PDF one engine cannot read goes to the
  next. Each text records the engine that made it, and why, as `text_source`.
- **Can't read this PDF vs can't run at all.** A PDF MinerU raises on, or whose
  worker goes over its limits, goes to Docling. MinerU not installed, no GPU with
  7000 MiB free, or a batch of two or more that MinerU read none of raises
  `ModelUnavailable`. That stops the stage and leaves the batch pending. Handing
  every PDF to Docling instead would quietly bring back the garbled tables.
- **MinerU's Python API, in #188's bounded workers.** Each worker holds one
  `MinerUParser(tier="advanced", parse_mode="ocr")`, pinned to one GPU, and parses
  PDF after PDF; the model loads on the first (about a minute). A truncated PDF
  raised `PdfiumError` in 2 ms and the same parser read the next one, so one bad
  PDF fails alone. A worker and its vLLM engine held 7.8 GB, so MinerU has its own
  memory limit, `mineru_extract_memory_mb` (16384), beside Docling's 8192. The first
  version ran `mineru-kit parse` from a separate venv, on the belief that MinerU's
  torch and vLLM conflicted with Docling's; they do not (both torch 2.13.0+cu129),
  and the CLI's stop-at-the-first-bad-PDF needed a restart loop the API does not.
- **A killed worker takes its process group.** vLLM starts its engine as a child of
  the worker. Killed alone, the worker left that engine orphaned, holding 5.4 GB of
  its GPU, so each bounded child now runs in its own process group and is killed
  with it.
- **Header rows.** MinerU writes every cell as `<td>`, and the serialiser takes a
  table's header from `<th>`. The leading rows with no digit are marked `<th>`,
  which is the serialiser's own rule for a CSV. A lone cell under the first row
  labels the rows below it (`Social > non-social`), so it is not marked.
- **pdf extractor 2 → 3.** Every pdf extraction now reads as stale. `--select
  pending` ignores staleness, so nothing re-runs unless asked.

## Environment on beast

pip's default `mineru[full]` pulls vLLM and torch built for CUDA 13, which driver
570 cannot run, so the cu129 builds are named (README). `/data/alejandro/iw-mineru-api/.venv`
is this branch installed that way: Python 3.14, MinerU 4.0.12, vLLM 0.28.0+cu129,
torch 2.13.0+cu129, docling 2.143.0. MinerU's models are in `/home/james/mineru-home`,
and the run exports `MINERU_HOME`, `MINERU_MODEL_SOURCE=local` and
`MINERU_MODEL_VLM_ENGINE=vllm`. vLLM needs the `ninja` beside the venv's Python on
PATH, and each worker adds that directory itself.

End to end on 8 set-aside PDFs and a truncated copy, over 4 GPUs: 143 s, every
article read by MinerU, with the same table triplets as the CLI gave on the three
compared; the truncated PDF failed in both engines with both reasons; every GPU
freed afterwards.
