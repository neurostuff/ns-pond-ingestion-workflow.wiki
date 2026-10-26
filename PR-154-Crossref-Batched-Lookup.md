# #154 Crossref batched lookup

*Opened 2026-10-26. Frozen once merged. The system as it stands is described in
[Design](Design) and [Data safety](Data-Safety).*

The Crossref id lookup (#149) runs inside every `ingest add`, after registration and
before the search is recorded. It asked about each DOI one request at a time: one
for its record and one reverse query per spelling for the works that name it, plus
an esummary per PMID. It wrote nothing until the whole pass had finished. On beast
the pass for the 1990–2005 Q2 search (63,969 new articles) ran for more than 12
hours, and a 5.4-hour pass over search 4's 170,261 articles was stopped and kept
nothing (#153). This change asks Crossref about many DOIs per query, saves every
500 articles, and logs progress.

## Crossref's limits, measured 2026-10-26

| | |
|---|---|
| Single records | 10 a second, 3 at once (`x-rate-limit-limit: 10`, `x-concurrency-limit: 3`, polite pool) |
| List queries (`/works?filter=`) | 3 a second |
| Request line | about 8,000 bytes. `doi:` took 183 values of about 40 characters (7,968 bytes) and refused 184 (8,011 bytes, 431); `relation.object:` took 143 and refused 144. Past it: 414 or 431 |
| Repeated filters | ORed: `relation.object:A,relation.object:B` returns the union (4 + 1 = 5 works, checked on `10.7554/eLife.86439` and `10.1523/JNEUROSCI.0665-22.2023`) |
| `doi:` values | validated: one prefix under 4 digits (`10.137/...`) fails the whole query, 400 `doi-not-valid`. `relation.object:` is not validated |
| `select` on list routes | `DOI,type,relation,update-to,alternative-id` are allowed; `subtype` is not (400 `select-not-available`) |

A batched `doi:` query took 1.4–2.5 s for 50–100 DOIs.

## Choices

- **Size, not count.** The licence lookup batched 50 DOIs, assuming that was
  "well under any server's limit". At 160 characters, which some publishers mint,
  50 DOIs pass 8,000 bytes. `packed()` fills a 6,000-byte budget, leaving room for
  `relation.type` filters, the other parameters and the headers. Typical DOIs
  then go about 100–130 to a query.
- **Fill the caches; don't rewrite the filing.** `Evidence.ask_crossref` reads a
  chunk's records and reverse relations into the caches that `record()` and
  `related()` already read. So `_file_crossref` and the collision checks behave
  exactly as before, and the 34 lookup tests file the same ids on fresh
  recordings. Moving the decisions themselves to batches would have meant a second
  copy of the filing rules.
- **Single requests for what a batch can't answer.** A `posted-content` work
  (whose `subtype` decides preprint or not), a DOI a filter can't hold, a DOI the
  filter didn't return, and every article of a batch whose query failed are asked
  through the existing single path. This is the pattern `get_metadata` already
  used for licences. A DOI whose own record can't be read is skipped by the batch
  and fails for its article alone, so the batch's other articles keep the batched
  answers.
- **500 articles a chunk.** A chunk is saved before the next is asked: registered,
  re-kinded, and its lookups recorded in `attempts`, which `was_looked_up` reads
  to skip the article next time. At 500, a stop costs at most one chunk (seconds
  now) and each save is one modest transaction. Only the Crossref service sets
  `chunk_size`; the other providers keep one chunk and behave as before.

## Result

60 articles sampled from search 4, main and this branch against the same live
APIs (main's run shared the polite pool with production's own pass):

| | main (efbc106) | #154 |
|---|---|---|
| Time | 79.8 s | 2.6 s |
| Requests | 164: 46 esummary, 59 single records, 59 relation queries | 6: 1 esummary, 1 `doi:` list, 1 relation query, 3 singles |
| Filings | | identical |

## Re-running the measurements

The limit probe sends growing `doi:` and `relation.object:` filters built from real
catalog DOIs and bisects to the largest size accepted. The benchmark registers the
same articles in a scratch catalog with evidence, runs `CrossrefIDLookupService` on
each checkout, counts requests by host and kind, and compares the filed ids. Both
use the tests' placeholder email. Run them when production isn't in its own
Crossref pass, because they share the polite pool.
