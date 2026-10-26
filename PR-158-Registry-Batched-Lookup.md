# #158 Registry batched lookup

*Opened 2026-10-26. Frozen once merged. The system as it stands is described in
[Design](Design) and [Data safety](Data-Safety).*

After [#154](PR-154-Crossref-Batched-Lookup), most of a search's time went to the
catalog's own registration checks. They ask doi.org for each DOI they compare, one at
a time: a PMID's PubMed DOI that another article holds, and both DOIs of a second
journal DOI. doi.org has no batch endpoint. In the 2006–2009 Q2 search (2026-10-26),
these checks took 50 of the 83 minutes, during which the only active connection was
to doi.org.

## Why a Crossref list item can stand for doi.org's record

For a Crossref DOI, doi.org's CSL record comes from Crossref's own metadata. It keeps
Crossref's field names (`title`, `author`, `issued`, `ISSN`, `container-title`,
`issue`, `volume`, `page`) and type names (`journal-article`, `book-chapter`,
`posted-content`), so the parser that reads a CSL record reads a list-query item too.

Measured on 1,900 real DOIs (1,500 from the catalog, 400 it has refused):

| | |
|---|---|
| Records from both sources | 1,870; 16 only from doi.org (left out of the list query); 0 only from Crossref |
| Records that differ | 20, all of them **alias DOIs**: doi.org follows `10.1016/0165-3806(96)00035-1` to `10.1016/s0165-3806(96)80004-6`, whose ISSN list or journal name can differ. The list query keeps the alias's own record |
| `same_paper` decisions | 1,419 catalog DOI–PMID pairs and all 20 alias DOIs (with the PMIDs PubMed gives each): identical |

An alias's own record carries the paper's title, authors and year, so the comparison
reaches the same answer from either record. When the two records share a DOI, the
comparison also relaxes its subtitle check, which only helps the alias case.

## Choices

- **Fill the cache; don't change the comparison.** `Evidence.ask_registry` puts
  list-query records where `work()` already looks, so `same_paper`, `same_dois` and
  the invariants behave as before, as in #154.
- **doi.org stays the fallback.** A DOI the list query leaves out (another agency's,
  or an alias that list queries don't return) and every DOI of a failed batch are
  asked one at a time, as before.
- **Fetch before deciding.** Registration's two checks and the Crossref lookup's
  PubMed pass collect their DOIs, fetch them in one call, and then decide one by one.
  The invariant checks used by `ingest repair` are left as they were, since they
  aren't on a search's path.

## Result

400 real DOIs: 56.9 s one at a time, 5.1 s batched, with the same 398 records found.

## Re-running

Take DOIs from the catalog and the refusals table; fetch each through doi.org
(`DoiRegistry._work`) and in batches (`CrossrefClient.works(dois, REGISTERED_FIELDS)`);
parse both with `registered()` and compare field by field. Then, for each DOI with a
PMID, compare `same_work` on the two records against PubMed's summary. Use the
tests' placeholder email.
