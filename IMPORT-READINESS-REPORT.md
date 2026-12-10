# IMPORT READINESS REPORT

Date: 10 December 2026

## Verdict

The package is **ready to load as draft data into a development database**. It is **not** ready for publication, and no record in it is approved by the owner.

| Measure | Value |
|---|---|
| entities | 38 |
| records | 1160 |
| media files | 32 |
| dangling foreign keys | 0 |
| records carrying a publication claim | 0 |
| records with a source reference | all |
| records needing technical review | all |
| records needing owner verification | all of the device and vehicle entities |

## Coverage against the library

| Entity | Candidate records | Library records | Share |
|---|---|---|---|
| `VEHICLE-GENERATIONS` | 193 | 209 | 92% |
| `VEHICLE-MODELS` | 189 | 214 | 88% |
| `VEHICLE-SYSTEM-VARIANTS` | 189 | 210 | 90% |
| `KD-X4-PUBLIC-MESSAGE-GUIDE` | 183 | 183 | 100% |
| `VEHICLE-MANUFACTURERS` | 41 | 41 | 100% |
| `LESSONS` | 34 | 60 | 57% |
| `QUIZ-QUESTIONS` | 33 | 46 | 72% |
| `TECHNICAL-GLOSSARY` | 30 | 30 | 100% |
| `TRANSPONDER-FAMILIES` | 26 | 28 | 93% |
| `SOURCES` | 25 | 32 | 78% |
| `VEHICLE-OEM-REFERENCES` | 23 | 24 | 96% |
| `REMOTE-GLOSSARY` | 22 | 22 | 100% |
| `TRANSPONDER-GLOSSARY` | 21 | 25 | 84% |
| `KD-X4-INTERFACES` | 15 | 15 | 100% |
| `KD-X4-HARDWARE` | 14 | 14 | 100% |
| `KD-X4-DOCUMENTED-FUNCTIONS` | 14 | 14 | 100% |
| `REMOTE-BATTERY-TYPES` | 12 | 12 | 100% |
| `KD-X4-FAQ` | 10 | 10 | 100% |
| `EDUCATIONAL-CATEGORIES` | 9 | 9 | 100% |
| `COURSES` | 9 | 9 | 100% |
| `KD-X4-ACCESSORIES` | 9 | 9 | 100% |
| `KD-X4-MENU-TREE` | 9 | 10 | 90% |
| `FAQ` | 8 | 8 | 100% |
| `RF-MODULATIONS` | 8 | 8 | 100% |
| `KD-X4-SAFE-DIAGNOSTICS` | 7 | 7 | 100% |
| `KEYDIY-REMOTE-FAMILIES` | 6 | 6 | 100% |
| `QUIZZES` | 5 | 9 | 56% |
| `COMMUNICATION-TECHNOLOGIES` | 5 | 8 | 62% |
| `REMOTE-DIAGNOSTICS` | 5 | 7 | 71% |
| `TRANSPONDER-ALIASES` | 5 | 24 | 21% |
| `TRANSPONDER-COMPATIBILITY` | 5 | 5 | 100% |
| `REMOTE-FREQUENCIES` | 4 | 7 | 57% |
| `KD-X4-VERSION-HISTORY` | 4 | 6 | 67% |
| `KD-X4-SERVICES` | 4 | 4 | 100% |
| `REMOTE-TYPES` | 3 | 7 | 43% |
| `KD-X4-SOFTWARE-ECOSYSTEM` | 3 | 4 | 75% |
| `REMOTE-MANUFACTURERS` | 2 | 2 | 100% |
| `RF-DATA-RATES` | 1 | 2 | 50% |

## What this package does not establish

1. That any record is correct. Every row is a draft from a named source, and the technical review has not happened.
2. That any compatibility claim is true on a real vehicle. Every transponder compatibility row is `provisional_unverified`.
3. That any device function works. `KD-X4-DOCUMENTED-FUNCTIONS` records what the manual documents, not what the device does.
4. That the Arabic is final. Every Arabic body is `draft_for_review`.
5. That the library is complete. Batches 07, 08 and 09 are deferred by the owner and their subjects are thin or absent here.
