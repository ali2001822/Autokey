# Autokey Knowledge Base

Built for the Autokey-Alqassad encyclopedia project. Consolidated 2026-12-10 (batch 10).

Bilingual (Arabic / English) structured knowledge extracted from the sources in `01-Sources/SOURCE-REGISTER.xlsx`. Nothing here is invented: every record carries a `source_ref` and an `evidence_status`, and anything the sources cannot support is listed in `08-Quality-Reports/FINAL-KNOWLEDGE-GAPS.md` instead of being filled.

## What is in here

| Folder | Contents |
|---|---|
| `01-Sources` | the 32-row source register with extraction state and evidence class |
| `02-Fundamentals` | background reference material |
| `03-KD-X4` | device tables, the Arabic/English KD-X4 guide, device knowledge gaps |
| `04-Structured-Data` | vehicles, transponder families, aliases, compatibility, conflicts |
| `05-Education` | courses, 60 lessons, quizzes, glossaries, FAQ |
| `06-Media`, `06-Remote-Encyclopedia` | 16 diagrams, remote and RF reference tables |
| `07-JSON-Exports` | one JSON export per workbook, plus the readiness classification |
| `08-Quality-Reports` | every QA, coverage, readiness and handover report, plus the scripts |
| `09-Restricted-Research` | held out of every package; never published |
| `IMPORT-CANDIDATE` | the draft import package for the dev team |

## Read this first

1. `PROGRESS.md` — what is done, what is not, with computed numbers.
2. `08-Quality-Reports/FINAL-HANDOVER-REPORT.md` — what you are receiving and what it does not claim.
3. `08-Quality-Reports/FINAL-KNOWLEDGE-GAPS.md` — the 61 gaps, recorded rather than filled.
4. `DATA-DICTIONARY.md` — every column and every status value.
5. `IMPORT-CANDIDATE/IMPORT-READINESS-REPORT.md` — what the dev team may load.

## Verifying the library yourself

```
python3 08-Quality-Reports/verify_all.py     # parity, foreign keys, sources, media, quizzes
python3 08-Quality-Reports/stats.py          # every number in PROGRESS.md, recomputed
```

`verify_all.py` prints `--- issues (0)` when the library is internally consistent. It checks internal consistency, not correctness: no human technical review is recorded anywhere in the library.

## Evidence status values used

`manufacturer_documented`, `independently_documented`, `owner_confirmed_practical`, `unverified`, `conflicting`, `outdated`.

Compatibility values used: `confirmed`, `conditional`, `provisional_unverified`, `incompatible`, `conflicting`.

## What this library is not

Not complete (batches 07, 08 and 09 are deferred by the owner). Not published (no record is approved). Not device-verified (no practical test was run). Not a price or supplier source (no such data exists in any read source).
