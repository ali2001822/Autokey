# KD-X4 — GUIDE INDEX

**Status of this file:** the index of the guide, not the guide. It records what exists today,
section by section, and what is still missing. Nothing here claims the guide is complete.

Guide file: `KD-X4-DRAFT-GUIDE-AR.md` / `KD-X4-DRAFT-GUIDE-EN.md`
**The guide is named DRAFT on purpose.** The COMPLETE name is reserved until the high-priority
gaps in `KD-X4-KNOWLEDGE-GAPS.md` are closed. Reason recorded in section 14 of the guide itself.

---

## 1. The fourteen sections of the guide, and their status

| # | Section | File | Status | Needs owner verification |
|---|---|---|---|---|
| 1 | Hardware and specifications | KD-X4-HARDWARE.xlsx | complete from the manufacturer manual (S027) | no |
| 2 | Ports, buttons and indicators | KD-X4-INTERFACES.xlsx | complete from the manufacturer manual (S027) | no |
| 3 | Accessories and box contents | KD-X4-ACCESSORIES.xlsx | complete from the manufacturer manual (S027) | no |
| 4 | Software ecosystem | KD-X4-SOFTWARE-ECOSYSTEM.xlsx | **partial**: two of four elements rest on search excerpts only | yes |
| 5 | Menu tree | KD-X4-MENU-TREE.xlsx | **incomplete**: 10 documented items, no real UI images | yes, essential |
| 6 | Documented functions | KD-X4-DOCUMENTED-FUNCTIONS.xlsx | documented, no practical verification | yes |
| 7 | Version history | KD-X4-VERSION-HISTORY.xlsx | **partial**: one documented version | yes |
| 8 | Safe diagnostics | KD-X4-SAFE-DIAGNOSTICS.xlsx | built on the manual and project safety rules | yes |
| 9 | Public message guide | KD-X4-PUBLIC-MESSAGE-GUIDE.xlsx | 183 of 3,569 published, no cause claimed | no |
| 10 | Services | KD-X4-SERVICES.xlsx | **partial** | yes |
| 11 | FAQ | KD-X4-FAQ.xlsx | draft for review | no |
| 12 | Learning path | 05-Education/ (CRS-09, LES-055…LES-060, QZ-09) | complete for this batch | no |
| 13 | Owner verification checklist | KD-X4-OWNER-VERIFICATION-CHECKLIST.md | ready to use | it is the checklist |
| 14 | Knowledge gaps | KD-X4-KNOWLEDGE-GAPS.md | 15 gaps, scoped and classified | no |

Reports for this batch: `BATCH-06-EXTRACTION-REPORT.md`, `BATCH-06-QA-REPORT.md`,
`BATCH-06-OFFICIAL-SOURCE-RESEARCH.md`, `BATCH-06-GUIDE-COVERAGE.md`,
`BATCH-06-PRACTICAL-VERIFICATION-GAPS.md`, `BATCH-05-REMAINING-CORRECTIONS.md`.

---

## 2. What changed in Batch 06

- The device now has a **manufacturer document read in full** (S027, 13 pages), which closes the
  "no official manual in the library" gap that the earlier plan recorded for sections 2, 3 and 8.
- Two new tables exist that the earlier plan did not have: `KD-X4-INTERFACES.xlsx` and
  `KD-X4-PUBLIC-MESSAGE-GUIDE.xlsx`.
- `KD-X4-VERSION-HISTORY.xlsx` is new and **does not replace** `KD-X4-SOFTWARE-VERSIONS.xlsx`:
  the older file holds the 90 module and software version records from the application data, while
  the new file holds ecosystem-wide release facts from documents. They answer different questions.
- `KD-X4-DOCUMENTED-FUNCTIONS.xlsx` is new and **does not replace** `KD-X4-FUNCTIONS.xlsx`:
  the older file holds the 8 function categories inferred from application module names, while the
  new file holds the 13 functions named in the manufacturer manual. An inferred category is not a
  documented function, and the two files must not be merged.

---

## 3. The earlier plan, kept for the record

This table was written before the manufacturer manual was obtained. It is kept as it was, with a
note on what changed, because discarding it would erase the evidence of what was known when.

| # | Section (earlier plan) | Status then | Status now | What changed |
|---|---|---|---|---|
| 1 | What the device is, and what it is not | PARTIAL (S012–S014) | written | S027 supplies the manufacturer's own description |
| 2 | Device hardware: ports, interfaces, indicators | MISSING | written | S027 documents 15 items |
| 3 | Package contents and accessories | MISSING | written | S027 documents 9 items |
| 4 | Menu tree and screen-by-screen operation | PARTIAL (S012 string tables) | still incomplete | string tables give labels, not screen order |
| 5 | OBD module catalogue | READY (S012) | unchanged | outside this batch |
| 6 | Which modules belong to which device line | READY (S012) | unchanged | outside this batch |
| 7 | Update procedure and version history | PARTIAL | partial | S027 names online upgrading; no steps, no changelog |
| 8 | Frequency measurement and chip identification | MISSING | written | S027 documents both functions |
| 9 | Supported transponder chips | PARTIAL (S001, S011) | partial | the manual lists chips; no device-side confirmation |
| 10 | Supported vehicles and systems | MISSING | still missing | no official vehicle list exists in any source (G-11) |
| 11 | Error messages: what each one means | PARTIAL (S012) | improved, still no causes | 183 published with `documented_cause = not_documented` |
| 12 | Safe operating procedure per job type | MISSING | partial | safe diagnostics exist; per-job procedures do not |
| 13 | Limitations and known constraints | READY | unchanged | plus the warranty limits now documented |
| 14 | Paid vs free services | MISSING | partial | 4 services recorded; no pricing source |

---

## 4. Rule for filling a section

A section is written only when its sources are in hand and read. When a source is a search excerpt
rather than a page that was opened, the section says so, and the row's evidence status says so.
When a section cannot be written, it stays marked as missing rather than filled with plausible text.
