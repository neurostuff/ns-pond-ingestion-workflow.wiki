# #167 Neurostore handoff, and paper links

*Opened 2026-10-27. Frozen once merged. The system as it stands is described in
[Design](Design).*

Two things in one change. The upload to neurostore was made to carry everything the
parsed paper says. And two new stages find each paper's links and check whether the OSF
projects and OpenNeuro datasets among them hold NIfTI files. It ships with
[study_schema#55](https://github.com/neurostuff/study_schema/pull/55) (links, the
`data_availability` section, snake_case licence ids),
[neurostore-spec#117](https://github.com/neurostuff/neurostore-spec/pull/117) and
[#118](https://github.com/neurostuff/neurostore-spec/pull/118) (the upload contract), and
[neurostore#1895](https://github.com/neurostuff/neurostore/pull/1895) (the ingester and the
tables). ns-pond and neurostore deploy together: each refuses the other's schema version.

## The handoff

The handoff is one admin endpoint, `POST /api/study-schema-uploads/`. The upload stage
(`services/neurostore_ingest.py`) sends what sync wrote, after checking it against
study_schema's models, `layouts.check_paper` and the JSON Schema. neurostore's ingester
checks it again and writes the base study, the pipeline Study, its analyses and points,
the authors, the identifiers and the retraction state in one transaction.

Before this change, reading both sides showed six gaps:
- the text was never sent;
- an upload whose base study had been merged into another was recorded as refused
  although it committed;
- a schema-version mismatch was recorded as every paper's permanent refusal;
- licences were dropped;
- the spec's preprint-server enum refused servers it did not list;
- neurostore's `fulltexts.source` CHECK refused any source it did not list.

What was decided:

1. **The text travels with the upload.** The body has an optional `text`, read as bytes.
   neurostore keeps it as one of the base study's full texts, keyed `(base_study_id,
   sha256)`, in the same transaction, and refuses with 422 `TEXT_MISMATCH` a text whose
   sha256 is not the parsed paper's `text_sha256`.
2. **neurostore owns a base study the pipeline uploads.** An upload sets the base study's
   `user_id` to NULL and `public` to true, whoever held it. Users' own Studies under it keep
   theirs. The summary's `took_ownership_from` names the former owner.
3. **Licences are stored as categories only.** `base_studies.license` (the paper's, which
   governs the abstract) and `fulltexts.license` (the copy the text was read from) hold
   study_schema's `LicenseId`. Where a licence was stated, and whether it was assumed,
   stays in ns-pond.
4. **One spelling of a licence id.** `LicenseId`'s values became its member names (`cc_by`,
   `all_rights_reserved`, was `cc-by`, `all-rights-reserved`), so code, documents, the API
   and the database share one form with nothing translated. `stated_as` keeps the
   source's own wording. The catalog's stored ids are respelled once by
   `scripts/rewrite_license_ids.py` ([Migration](Migration)), and neurostore's by a data
   migration.
5. **An upload that follows a merge is an upload.** When the ingester follows
   `superseded_by` from the base study the header names, the summary says `merged_from`,
   and ns-pond records the upload and learns the new base study as the alias. A summary of
   another base study without `merged_from` is still refused.
6. **Schema-version skew stops the run.** A 422 `SCHEMA_VERSION` raises
   `NeurostoreConfigError`, a StopRun that records nothing, so fixing neurostore lets the
   same papers through.
7. **No withdraw upload kind.** ns-pond takes analyses back only for no extraction text
   and no analyses (`TAKE_BACK_REASONS`). Neither changes the paper's status, and
   retractions already reach `is_retracted` through `bibliography.corrections`. neurostore
   keeps what it holds; the upload stage logs each take-back of an article it had
   uploaded, so a person can look.
8. **Any text source, any preprint server.** ns-pond sends its own source name (`wiley`
   stays `wiley`); neurostore ranks an unknown source after `pdf`. A preprint server is any
   non-empty string.
9. **Stored, not served.** Licences, links, link domains and `has_nifti` reach Postgres
   through the upload, and nothing new is exposed for reading yet.

## Paper links

The goal: find papers that share NIfTI data on OSF or OpenNeuro and have no NeuroVault
link, so their authors can be asked to put the data on NeuroVault. NeuroVault is an
ordinary link domain: nothing matches papers against NeuroVault's collections.

### `links`

`links` requires `extract` and uses no network. It reads every http(s) link from:
- the source's markup: JATS `ext-link@xlink:href`, Elsevier `ce:inter-ref`, publisher
  HTML `a@href` where the anchor prints the link (an anchor of words, "PubMed", is the
  publisher's, not the paper's);
- a URL pattern over the text, for PDFs and unmarked links;
- the supplementary material JATS links to;
- the reference list `references` reads, where a dataset DOI (`10.18112/openneuro.ds…`,
  `10.17605/OSF.IO/…`) counts as a link and another DOI does not.

Each link keeps every occurrence: its offsets in the synced text, how it was found, and
the reference entry it came from. `references` now runs by default, before `links`, so an
occurrence can name its entry by the id sync writes. A "Data availability" heading
became a `data_availability` section, and an occurrence's section is the
`ParsedPaper.sections` span holding it, so `paper_parse.links_in_section(paper,
SectionKind.data_availability)` gives that statement's links. The section and a context
flag from the words around a link (NIfTI, `.nii`, statistical maps) stay in ns-pond.

### `linkprobe`

`linkprobe` requires `links` and asks only about OSF projects and OpenNeuro datasets.
No LLM.
- **OSF:** the API lists a project's files (providers, folders, components, pages, at most
  60 requests), so a `.nii` or `.nii.gz` settles it.
- **OpenNeuro:** it also hosts EEG, MEG and iEEG, so a dataset is not imaging by
  definition. The snapshot's summary names its modalities, and BIDS stores MRI and PET as
  NIfTI, so `mri` or `pet` among them is `has_nifti`. One request per dataset.

It records `has_nifti` with what it saw and when. A private or missing project leaves it
unset, with the reason. A repository that is down is retried after `retry_after`, and
only its links are asked again.

**Re-checks** (decided 2026-10-29). An answer that could still change, no NIfTI seen or
the project private or gone, is asked again 90 days after it was checked
(`RECHECK_AFTER`), because authors often share their data after the paper is out. A NIfTI
seen, and what a tagged OpenNeuro snapshot holds, are kept for good. Sync's fingerprint
takes a digest of the answers (`summary["answers"]`), not the probe's blob, so a re-check
that changes nothing neither re-syncs nor re-uploads.

### In neurostore

Sync writes `links: [{url, has_nifti, occurrences}]` into the parsed paper, and upload
sends it. With no `links` artifact the field is absent ("not looked"); once `links` has
read the text it is written, `[]` when the paper gives none. neurostore keeps one
`base_study_links` row per link (url, host, registrable domain, `has_nifti`, source); the
occurrences stay in ns-pond. A `link_domains` table gives a domain its repository and
kind by join, so recategorising needs no re-run. The outreach list is one query: base
studies with an OSF or OpenNeuro link whose `has_nifti` is true, and no NeuroVault link.

## Testing against neurostore

The upload cassettes were replaced by a mock neurostore (`tests/neurostore.py`, an httpx
`MockTransport`), because no neurostore took the new contract yet, so nothing could be
recorded. The contract is neurostore's own OpenAPI spec, pinned as the test submodule
`ingestion_workflow/tests/neurostore-spec`, and study_schema's JSON Schemas. Every
upload's body, parses and text hash are checked against them, and every answer a test
scripts (a merge, a refusal, a proxy's 502) is checked against the route's response
schemas. A breach fails the test even when the caller catches the error.

## Open questions

- Should neurostore hide an abstract or text whose licence does not allow
  redistribution? That decides when licences are exposed in the API.
- Provider metadata as a link source: Crossref `relation` (`is-supplemented-by`), DataCite.
- Should uploads send a `run_id`? The ingester stores one and refuses a reused one with a
  different document; ns-pond sends none.
- Excluding authors already on NeuroVault, not only papers: matching author names to
  NeuroVault owners is fuzzy.
- Read routes for links and licences, and the `GET /base-studies` filters, once wanted.
