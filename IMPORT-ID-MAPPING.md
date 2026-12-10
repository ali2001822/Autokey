# IMPORT ID MAPPING

Package `import-candidate-1.1`, generated 2026-12-10T04:24:14.

Rule for the whole package: **identifiers are data, not placeholders.** Every ID in these files is the published key from the research library (`AC-01`, `TF-01`, `VC-0001`, `LES-055`, `MSG-0001`, `S027`). Nothing was renumbered, merged or regenerated. If the target database needs its own surrogate keys, keep the original value in a column named `original_id` so a row can always be traced back to the library.

## 1. Primary keys as shipped

| Entity | Primary key | Format | Preserved verbatim |
|---|---|---|---|
| `EDUCATIONAL-CATEGORIES` | `category_id` | `CAT-01` | yes |
| `COURSES` | `course_id` | `CRS-01` | yes |
| `LESSONS` | `lesson_id` | `LES-001` | yes |
| `QUIZZES` | `quiz_id` | `QZ-01` | yes |
| `QUIZ-QUESTIONS` | `question_id` | `QZ-01-01` | yes |
| `FAQ` | `faq_id` | `FAQ-01` | yes |
| `TECHNICAL-GLOSSARY` | `glossary_id` | `TG-01` | yes |
| `TRANSPONDER-GLOSSARY` | `term_id` | `TP-01` | yes |
| `RF-MODULATIONS` | `mod_id` | `RM-01` | yes |
| `RF-DATA-RATES` | `rate_id` | `RD-01` | yes |
| `REMOTE-TYPES` | `type_id` | `RT-01` | yes |
| `REMOTE-BATTERY-TYPES` | `battery_id` | `RB-01` | yes |
| `REMOTE-FREQUENCIES` | `freq_id` | `RF-01` | yes |
| `REMOTE-MANUFACTURERS` | `manufacturer_id` | `RM-01` | yes |
| `REMOTE-GLOSSARY` | `term_id` | `RG-01` | yes |
| `COMMUNICATION-TECHNOLOGIES` | `tech_id` | `CT-01` | yes |
| `KEYDIY-REMOTE-FAMILIES` | `family_id` | `KF-01` | yes |
| `REMOTE-DIAGNOSTICS` | `diag_id` | `RDG-01` | yes |
| `TRANSPONDER-FAMILIES` | `family_id` | `TF-01` | yes |
| `TRANSPONDER-ALIASES` | `alias_id` | `AL-001` | yes |
| `TRANSPONDER-COMPATIBILITY` | `compat_id` | `TC-01` | yes |
| `VEHICLE-MANUFACTURERS` | `manufacturer_id` | `VM-01` | yes |
| `VEHICLE-MODELS` | `record_id` | `VC-0001` | yes |
| `VEHICLE-GENERATIONS` | `generation_id` | `VG-001` | yes |
| `VEHICLE-SYSTEM-VARIANTS` | `variant_id` | `VSV-001` | yes |
| `VEHICLE-OEM-REFERENCES` | `oem_ref_id` | `OEM-001` | yes |
| `KD-X4-HARDWARE` | `spec_id` | `HW-01` | yes |
| `KD-X4-INTERFACES` | `interface_id` | `IF-01` | yes |
| `KD-X4-ACCESSORIES` | `accessory_id` | `AC-01` | yes |
| `KD-X4-SOFTWARE-ECOSYSTEM` | `sw_id` | `SW-01` | yes |
| `KD-X4-MENU-TREE` | `menu_id` | `MN-01` | yes |
| `KD-X4-DOCUMENTED-FUNCTIONS` | `function_id` | `FN-01` | yes |
| `KD-X4-VERSION-HISTORY` | `record_id` | `VH-01` | yes |
| `KD-X4-SAFE-DIAGNOSTICS` | `diag_id` | `SD-01` | yes |
| `KD-X4-PUBLIC-MESSAGE-GUIDE` | `message_guide_id` | `MSG-0001` | yes |
| `KD-X4-FAQ` | `faq_id` | `KFAQ-01` | yes |
| `KD-X4-SERVICES` | `service_id` | `SV-01` | yes |
| `SOURCES` | `source_id` | `S001` | yes |

## 2. Relations that need mapping at import time

These are the only places where the package does not carry a clean foreign key. Each has a deterministic rule; none requires judgement.

| Relation | What the data holds | Mapping rule | Do not |
|---|---|---|---|
| `TRANSPONDER-ALIASES.family_id` → `TRANSPONDER-FAMILIES` | `ID46`, `ID4D`, `ID8A`, ... | `family_id = 'ID' || TRANSPONDER-FAMILIES.chip_id` | do not match on `hyde_name` or on family wording |
| `TRANSPONDER-COMPATIBILITY.family_id` → `TRANSPONDER-FAMILIES` | same | same rule | same |
| `VEHICLE-GENERATIONS` → `VEHICLE-MODELS` | `brand` + `model` text, no key column | join on the exact printed `brand` and `model` strings (upper-cased, trimmed); the package already excludes generations with no matching model | do not fuzzy-match model names |
| `LESSONS.prerequisites` | comma-separated `LES-xxx` in one cell | split on comma, trim, insert into a join table | do not drop the column |
| `COURSES.prerequisites` | comma-separated `CRS-xx` in one cell | same | same |
| `KD-X4-MENU-TREE.parent_menu_id` | self-reference | load parents before children | do not null it out to avoid ordering |
| `MEDIA.linked_lesson` | `LES-xxx` | foreign key to the lesson table | do not skip media whose lesson is present |
| every `source_ref` / `source_references` / `source_pages` | one or more `S0xx` codes inside a text field | parse with the pattern `S[0-9]{3}` and insert into a record-to-source join table against `SOURCES` | do not store the codes as free text only |
| `VEHICLE-SYSTEM-VARIANTS.record_id`, `VEHICLE-OEM-REFERENCES.record_id` | `VC-xxxx` | foreign key to `VEHICLE-MODELS` | do not re-key vehicles |

## 3. What the package does not carry

- No record was renumbered to close a gap. Where an entity is a subset of the library, the missing IDs are missing on purpose and the full set stays in the library.
- No two records were merged because they looked similar. Duplicate-looking rows are a research question, not an import decision.
- No ID was invented for a row that had none. A row without a key never entered the package.

## 4. Counts after mapping

| Entity | Records |
|---|---|
| categories | 9 |
| courses | 9 |
| faq | 8 |
| lessons | 34 |
| media_files | 32 |
| questions | 33 |
| quizzes | 5 |
| sources | 25 |
| transponder_families | 26 |
| vehicle_manufacturers | 41 |
| vehicle_models | 189 |
