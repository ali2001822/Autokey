# IMPORT ORDER

Load order is dependency order, not importance order. Every step assumes the previous steps committed.

| Step | Entities | Why here |
|---|---|---|
| 1 | EDUCATIONAL-CATEGORIES, REMOTE-MANUFACTURERS, VEHICLE-MANUFACTURERS, TRANSPONDER-FAMILIES, REMOTE-TYPES, REMOTE-BATTERY-TYPES | no dependencies; load first |
| 2 | COURSES | needs EDUCATIONAL-CATEGORIES |
| 3 | LESSONS | needs COURSES and EDUCATIONAL-CATEGORIES |
| 4 | QUIZZES | needs COURSES |
| 5 | QUIZ-QUESTIONS | needs QUIZZES, LESSONS, COURSES |
| 6 | FAQ | needs EDUCATIONAL-CATEGORIES |
| 7 | TECHNICAL-GLOSSARY, TRANSPONDER-GLOSSARY, REMOTE-GLOSSARY, RF-MODULATIONS, RF-DATA-RATES, COMMUNICATION-TECHNOLOGIES | standalone reference vocabulary |
| 8 | VEHICLE-MODELS | needs VEHICLE-MANUFACTURERS |
| 9 | VEHICLE-GENERATIONS | needs VEHICLE-MODELS |
| 10 | VEHICLE-SYSTEM-VARIANTS, VEHICLE-OEM-REFERENCES | need VEHICLE-MODELS |
| 11 | TRANSPONDER-ALIASES, TRANSPONDER-COMPATIBILITY | need TRANSPONDER-FAMILIES through the chip-code rule |
| 12 | REMOTE-FREQUENCIES, KEYDIY-REMOTE-FAMILIES, REMOTE-DIAGNOSTICS | need REMOTE-TYPES / REMOTE-MANUFACTURERS where declared |
| 13 | KD-X4-HARDWARE, KD-X4-INTERFACES, KD-X4-ACCESSORIES, KD-X4-SOFTWARE-ECOSYSTEM, KD-X4-VERSION-HISTORY, KD-X4-SAFE-DIAGNOSTICS, KD-X4-SERVICES | standalone device reference |
| 14 | KD-X4-MENU-TREE | self-referencing; load parents before children or load in one transaction |
| 15 | KD-X4-DOCUMENTED-FUNCTIONS, KD-X4-PUBLIC-MESSAGE-GUIDE, KD-X4-FAQ | last of the device tables |
| 16 | MEDIA | last; references lessons |

## Rules for the loader

1. Load inside one transaction per step. A failed step must not leave half a hierarchy committed.
2. Validate the foreign keys of a step before committing it, using `IMPORT-VALIDATION-RULES.md`.
3. Do not renumber identifiers. `AC-01`, `TF-01`, `LES-055`, `MSG-0001` and the rest are the published keys; a renumber breaks every cross-reference in the library.
4. Load `MEDIA` only after the lesson table is complete, because every media row points at a lesson.
5. A row that fails a validation rule is rejected and logged with its entity and primary key. It is not silently repaired.

## Not to be loaded at all

`09-Restricted-Research/` is not part of any package. `REMOTE-PRODUCTS` and `KEYDIY-DEVICES` have no candidate records and are not in the package. See `IMPORT-EXCLUSIONS-REPORT.md`.
