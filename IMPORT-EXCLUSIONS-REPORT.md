# IMPORT EXCLUSIONS REPORT

What is deliberately not in this package, and why. Nothing here was dropped because it was hard.

## 1. Entities excluded entirely

| Entity | Library records | Reason |
|---|---|---|
| `REMOTE-PRODUCTS` | 74 | every field comes from reseller catalogue pages; no manufacturer document exists for any of the 74 models, so no record reached the candidate class |
| `KEYDIY-DEVICES` | 4 | reseller-sourced only, same reason |
| `REMOTE-PART-REFERENCES` | 111 | its `product_id` pointed at the excluded product entity; keeping it would have created a foreign key into a table that is not loaded |

Dropping the product entity removed its dependants with it. That is a documented consequence, not an oversight: if the owner later supplies manufacturer documents for the remote range, the entity and its references come back together.

## 2. Restricted material

`09-Restricted-Research/` holds the operational vehicle-code table (CR-01) and the files around it. It is excluded from the package, from both ZIPs, and from every count in this report. It is not published anywhere and will not be.

## 3. Records pruned for package consistency

- VEHICLE-MODELS: 25 row(s) removed, project_scope_status not in_scope (key_type_page rows and out-of-scope rows stay in the research library)
- QUIZ-QUESTIONS: 13 row(s) removed, parent not in the package
- TRANSPONDER-ALIASES: 1 row(s) removed, family not in the package
- VEHICLE-SYSTEM-VARIANTS: 21 row(s) removed, vehicle model not in the package
- VEHICLE-OEM-REFERENCES: 1 row(s) removed, vehicle model not in the package
- VEHICLE-GENERATIONS: 16 row(s) removed, no packaged model with the same brand and model text
- QUIZZES: QZ-02 removed, 0 packaged questions (kept in the research library)
- QUIZZES: QZ-05 removed, 0 packaged questions (kept in the research library)
- QUIZZES: QZ-06 removed, 0 packaged questions (kept in the research library)
- QUIZZES: QZ-07 removed, 0 packaged questions (kept in the research library)

Why each of these was removed:

| Filter | Removed | Rule | What stays in the library |
|---|---|---|---|
| `VEHICLE-MODELS` scope | 25 of 214 | only `project_scope_status = in_scope` enters the package: 4 rows classified as key-type pages (`not_applicable`), 1 `out_of_scope`, 19 `partially_in_scope`, 1 `unknown` | all 25, pending the owner's review |
| vehicle dependants | 21 variants, 16 generations, 1 OEM reference | a dependant cannot enter without its packaged model | the removed rows, with their models |
| `QUIZZES` with no packaged questions | 4 (QZ-02, QZ-05, QZ-06, QZ-07) | a quiz with zero questions is not a quiz in a database; the package excludes it instead of loading an empty shell | the 4 quizzes, complete with their 12 questions |
| `QUIZ-QUESTIONS` whose lesson is not packaged | 13 | a question cannot hang off a lesson that is not loaded | the 13 questions |
| `TRANSPONDER-ALIASES` | 1 | its family is not a candidate | the row |

`QUIZZES.question_count` was recomputed from the questions actually in the package, not carried over from the library. QZ-03 keeps two questions and now records `question_count = 2`; the library still records 3, because the library holds 3.

## 4. Library records that stayed in research

| Class | Records | Meaning |
|---|---|---|
| `candidate_for_import_as_draft` | 1352 | in the package |
| `research_only` | 183 | real, sourced, but not for a public product |
| `excluded_from_publication` | 4135 | must not reach an end user in any form |
| total classified | 5670 | |

## 5. Deferred by the owner

| Batch | Subject | Status |
|---|---|---|
| 07 | Smart Key systems | DEFERRED_BY_OWNER |
| 08 | Other devices | DEFERRED_BY_OWNER |
| 09 | Prices and suppliers | DEFERRED_BY_OWNER |

Their existing content stays in the library untouched and is not part of the package. No new external research was started for them.
