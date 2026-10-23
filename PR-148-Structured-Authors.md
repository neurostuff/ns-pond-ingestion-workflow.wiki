# #148 Structured authors

*Opened 2026-10-23. Frozen once merged. The system as it stands is described in
[Design](Design).*

Each paper's authors go into the parsed paper as structured `Author`s
([study_schema#53](https://github.com/neurostuff/study_schema/pull/53)): ORCID iD, OpenAlex
author id, the affiliations the paper gives each (the text, and the ROR institutions it
names), whether they are a corresponding author of the paper, and their emails.
Neurostore keeps them as authors, universities, and each paper's authors and affiliations
([neurostore#1881](https://github.com/neurostuff/neurostore/pull/1881)). An author meets a
university only through a paper, since authors move.

## Why OpenAlex's list

Measured on 198 fMRI papers from PubMed, 1,069 authors (2026-10-23):

| What OpenAlex gives an author | Share |
|---|---|
| an OpenAlex author id | 95% |
| an ORCID iD | 78% |
| an institution with a ROR id | 97% |
| raw affiliation text | 99% |

OpenAlex ties each raw affiliation text to the institutions it names, so the paper's own
wording and the registry's id come together. The list is OpenAlex's; PubMed's ORCID iDs and
affiliations fill an author it leaves without (same place, same surname); without OpenAlex
the list is PubMed's. Neurostore makes an author one person across papers by ORCID iD, else
OpenAlex id; an author with neither is a person of one paper, since names alone would join
different people. The OpenAlex id is the weaker id: its disambiguation can join two people
or split one.

## OpenAlex's names and ids

On 340 held copies (pubget 80, PMC 40, Elsevier 80, ACE 80, PDF 60), OpenAlex's display
name differed from the printed one for 14.5% of authors: mostly glyphs (U+2010 hyphens),
initials and name order, rarely another person (8UBr7kBm55rk prints "Nan Lang" and
OpenAlex names that slot Ning Zhang, an author listed later). So:

- an author's name is the one the paper printed (`raw_author_name`);
- an OpenAlex id and ORCID iD are kept only when OpenAlex's name for the person shares the
  printed surname: 4 of 2,343 ids dropped, each a misattribution or a changed surname;
- an authorship OpenAlex repeats (same printed name and id, or straight after with an id
  missing) is merged into the first.

## Placing the corresponding author

Who corresponds comes from another source than the list (held copy, PubMed, OpenAlex), so
it is placed on the list by name, else by address. Names are compared folded (glyphs,
trailing initials, double surnames, either order); an address is placed by surname, given
name, or initials and surname. On the sample, 351 of 359 entries are placed by name and 6 by
address; 2 addresses (`wuyh@`, `castef01@`) stay unplaced and are kept as the paper's
`correspondence_emails`. A named author who cannot be placed leaves the others unknown, not
false.

## ORCID addresses

A corresponding author no source gave an address takes the verified public addresses on
their ORCID record (cache `orcid-emails`, one file per iD). On the sample 98 of 354
corresponding authors had an iD and no address; ORCID gave one for 15, taking the share
with an address from 69% to 74%. An ORCID address is the researcher's current one, which may
not be the paper's.

## Decisions

- Universities are ROR organizations; an affiliation keeps its text, and one the registry
  does not hold has no university.
- `corresponding` is a boolean on the author's entry for a paper; which source said so is
  not kept.
- Affiliation text never holds an email address (PubMed puts the corresponding author's
  there): addresses are kept only encrypted.
- The PubMed and OpenAlex provider caches moved to new directories (`pubmed-authors`,
  `openalex-authorships`), so every record is fetched once more with the new fields; no
  code reads the old records.

## Found, not fixed

- Held copies' own affiliation markup (JATS `<aff>`, Elsevier `ce:affiliation`) is not read:
  OpenAlex's text is the paper's, and covers 99% of authors.
- An affiliation OpenAlex ties to no institution has no university; nothing asks ROR's
  affiliation-matching API yet.
