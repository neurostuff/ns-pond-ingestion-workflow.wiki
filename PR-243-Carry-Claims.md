# #243 Carry claims across a new parse

On 2026-11-24 about 76k articles were re-extracted with nu-v23 (they had been read with v21). 67,358 of them were already on production Neurostore, most with 27B extraction records.

Neurostore keys analyses by content: name, space, and points with their statistics. A plain new parse therefore moves every analysis whose key changed to a hidden history study, and the record's claims go with it. ns-pond's record fingerprint also went stale whenever a key it named changed, so the 27B would have rerun on whole papers.

This PR uploads the new parse as a **revision** of the stored one, with a verdict for each stored analysis. Neurostore's `_carry_claims` then copies the claims along. The 27B reruns only where analyses were omitted or added.

## Matching (`services/parse_revision.py`)

Analyses are matched within a table (or the text), on coordinates to 0.01 mm. Statistics are left out of the match: the key hashes each point's statistic kind and value (study_schema `keys._point`), so a T read again as Z is a new key on the same analysis.

| verdict | when |
|---|---|
| accept | the same key. A changed role is still an accept; `relabel` is a reviewer's correction, which Neurostore keeps against later parses |
| edit | the same coordinates under a name equal after `loose_name` (case, spacing and punctuation dropped, contrast signs kept) |
| edit | the same coordinates, unique on both sides, with the same role and no reversed `<`/`>`: a rename. v23 prefixes the table's section: "Go/No-go task — Controls > ADHD" |
| edit | among analyses with the same coordinates, the one whose name ends with the other's |
| edit | an equal name, with at least half the coordinates kept |
| split / merge | the coordinates partition exactly |
| omit + add | anything else |

The rename rule's two guards came from the hand-check samples:
- "LOAD > HC" was read as "LOAD < HC" on the same 5 points.
- Prose sets read as a result once and as an ROI the next time.

## Measured on production

Each paper's v21 parse, as uploaded (from the pre-sync corpus backup), against the v23 parse sync wrote; 64,642 papers in all. Run dir `beast:/data2/james/carry-claims-20261124`.

| class | papers | share | 27B |
|---|---:|---:|---|
| parse unchanged | 637 | 1.0% | — |
| every key the same | 18,110 | 28.0% | no |
| every analysis carried | 20,167 | 31.2% | no |
| an omit or an add | 25,728 | 39.8% | yes |

Before the rename rule, 59% of papers needed the 27B. Of the first 11,421 omits, 8,217 had their exact coordinates in a new analysis of the same table under another name.

What still sends papers back:
- adds in new tables, mostly supplements: 58,371;
- regrouped points of omitted analyses: 17,943;
- null results with no points: 14,231.

Of the texts that changed, 98.8% start with the old text and add a supplement at the end. Offsets into them still hold, so a record and its evidence stay valid across such a change. study_schema's `check_revision` refuses a revision whose text differs from the original's; Neurostore does not check this.

Hand-checked, random samples:
- renames: 22 of 22 the same analysis;
- section-prefix edits: 5 of 5;
- other edits: 12 of 12;
- splits: 6 of 6;
- merges: 6 of 6;
- leftover omits: 6 of 6 correctly unmatched;
- adds: 6 of 6 genuine.

Three real papers went through Neurostore v0.25.2's `ingest_upload` in a throwaway stack, each as v21 parse, then its 27B record, then the revision:
- 212 claims carried for a paper with renames and splits;
- the omitted analyses' claims left on history as `not_carried`.

## Upload, records, record_upload

- **Upload.** Each upload keeps the parse it sent as its blob. Its summary keeps:
  - the text's sha256 and length;
  - `revisions`, one step per revision: the key map, the adds, `carries_all`, and whether the text is `same`, `extended` or `changed`.

  Uploads made before this PR kept no parse, so they read it from `upload_revised_root`. A paper whose parse is found in neither is held back rather than superseded.
- **Records.** A record stays fresh when every step since the parse it read carries every analysis and keeps or extends the text.
- **Evidence** reads the record's own text.
- **record_upload** sends against the parse the record read. A record already sent is not sent again: Neurostore carried its claims when it took the revision. Record payloads keep their old keys; Neurostore translates them.

## Not done here

- Uploading. The re-upload steps for the 64,394 papers are in the session notes (`carry-claims-reupload-20261124.md`) and wait for James.
- The 240 migrated direct-database uploads, which have no stored parse_id.
- A backfill of kept parses for papers uploaded before this PR.
