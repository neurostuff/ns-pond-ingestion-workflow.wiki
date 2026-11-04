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
- **Can't read this PDF vs can't run at all.** A PDF that PDFium cannot open, or
  that MinerU stops on, goes to Docling. A missing command, no GPU with 7000 MiB
  free, or two runs in a row that read nothing raises `ModelUnavailable`. That
  stops the stage and leaves the batch pending. Handing every PDF to Docling
  instead would quietly bring back the garbled tables.
- **MinerU is its own program.** Its torch and vLLM builds conflict with Docling's,
  so it runs from its own environment through `mineru-kit parse`
  (`mineru_command`). The `mineru` CLI instead needs its document-library server
  and sends telemetry; `mineru-kit` does neither. One run loads the models once,
  about a minute, so each free GPU gets one run over its share of the 500-article
  batch.
- **A bad PDF stops the run.** `mineru-kit` 4.0.12 stops at the first PDF it cannot
  read and leaves the rest unread. So PDFium opens each file first, and a stopped
  run is started again on the PDFs it had not reached, without the one it stopped
  on.
- **Header rows.** MinerU writes every cell as `<td>`, and the serialiser takes a
  table's header from `<th>`. The leading rows with no digit are marked `<th>`,
  which is the serialiser's own rule for a CSV. A lone cell under the first row
  labels the rows below it (`Social > non-social`), so it is not marked.
- **pdf extractor 2 → 3.** Every pdf extraction now reads as stale. `--select
  pending` ignores staleness, so nothing re-runs unless asked.

## Environment on beast

`/home/james/mineru-venv` (Python 3.10, MinerU 4.0.12) has vLLM 0.28.0+cu129 and
torch cu129 installed in place of the defaults: pip's `mineru[full]` builds target
CUDA 13, which driver 570 cannot run. Its models are in `/home/james/mineru-home`.
`mineru_command` points at its `mineru-kit`, and the run exports
`MINERU_HOME`, `MINERU_MODEL_SOURCE=local` and `MINERU_MODEL_VLM_ENGINE=vllm`.
vLLM needs the `ninja` beside `mineru-kit` on PATH, and the extractor adds that
directory itself.
