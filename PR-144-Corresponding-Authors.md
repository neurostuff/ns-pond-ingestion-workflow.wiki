# #144 Corresponding authors

*Opened 2026-10-23. Frozen once merged. The system as it stands is described in
[Design](Design).*

Each paper's corresponding authors, and the email it prints for each, go into
the parsed paper's `Bibliography.corresponding_authors`
([study_schema#52](https://github.com/neurostuff/study_schema/pull/52)).
Neurostore keeps the emails encrypted and serves none of them
([neurostore#1874](https://github.com/neurostuff/neurostore/pull/1874)).
`services/corresponding_authors` holds one extractor per source, and the
`metadata` stage decides the paper's list beside its licences.

## Where an email can come from

Measured on copies from beast on 2026-10-22/23:

| Source | Name | Email | Measured |
|---|---|---|---|
| Held JATS (`<corresp>` notes) | yes | yes | 252 of 260 copies paired; 25 of 25 hand-checked pairs right |
| Held PDF text (`notes`) | yes | yes | 77 of 100 held-out texts paired |
| Held ACE page (one reader per layout) | yes | mostly | 88 of 117 held-out pages give an email |
| PubMed affiliations | yes | yes | 33% of 200 fMRI records, falling after 2018; 70% of Elsevier papers |
| OpenAlex `is_corresponding` | yes | no | 58% of records; more than one for 15% of those |
| Elsevier full text, Scopus | yes | no | 0 of 200 copies and 0 of 67 records carry one |
| ORCID public API | — | 15% of iDs | the person's address now, not the paper's: not used |

The Elsevier and Scopus APIs strip the email. For an Elsevier paper it comes
from PubMed, where Elsevier deposits it ("Electronic address: ..."), or from the
ScienceDirect page ACE holds. Those pages add about 18% over PubMed alone.

## How a name and an address are paired

- **By structure where the markup says**:
  - JATS: an author's `xref` to a note, their own `<email>`, initials such as
    "(L.X.)";
  - ScienceDirect's JSON `e-address` beside the `cross-ref`;
  - Springer's `#corresponding-author-list`;
  - Atypon's `property=author`;
  - OUP's author cards and Taylor & Francis's author entries.
- **By the text of a note** otherwise (`notes.py`, shared by PDFs and pages): each
  email belongs to the name that opens the stretch since the cue or the email
  before it.
- **Never by guess**: an address whose name cannot be read is kept without one.
  An address that spells exactly one other listed author goes to that author.
  Taylor & Francis prints Hanlon's address in Canterberry's entry, and
  Atypon repeats one address on two authors.
- **Which source speaks**: the first that pairs a name with an email, in order:
  held copies in download order, then PubMed, then OpenAlex. Otherwise the
  first that names anyone.

Only what downloads and extractions already hold is read. Nothing is downloaded
to find an email.

## Found, not fixed

- PsycNet pages print no correspondence note. An LWW *Pain* note ("*Corresponding
  author. Tel ...") names no one.
- The current ScienceDirect layout holds the address on 11 of 80 pages.
- Held pubget copies stored as `<pmid>.xml`, not `article.xml`, are not read.
  The licences do the same.
- OpenAlex records cached before this change kept no authorships, so they name
  no one until fetched again.
