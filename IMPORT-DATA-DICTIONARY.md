# IMPORT DATA DICTIONARY

Package: `IMPORT-CANDIDATE` · schema_version `import-candidate-1.1` · generated 2026-12-10

This dictionary describes the candidate package only. It is a subset of the research library: 38 entities, 1160 records, 32 media files. The full library holds 51 tables and 5670 records.

Nothing in this package may be published. Every record is a draft awaiting technical review and owner verification.

## Conventions that apply to every entity

| Convention | Rule |
|---|---|
| Encoding | UTF-8, JSON array of objects, one file per entity |
| Primary key | the `primary_key` column of the entity, unique inside its file |
| Null policy | a missing fact is `null`, never `""`, `"N/A"`, `0` or a sentinel word, except where a documented sentinel column exists |
| `source_ref` | resolves to `S001`-`S032` in `01-Sources/SOURCE-REGISTER.xlsx` of the full library |
| `evidence_status` | `manufacturer_documented` · `independently_documented` · `owner_confirmed_practical` · `unverified` · `conflicting` · `outdated`. Never upgraded inside this package |
| `compatibility_status` | `confirmed` · `conditional` · `provisional_unverified` · `incompatible` · `conflicting` (compatibility entities only) |
| Language | Arabic fields are `*_ar`, English fields are `*_en`; a field present in one language only is recorded as such, not machine translated |
| Integrity | every file's SHA-256 is in `IMPORT-MANIFEST.json` |

## Entities

| # | Entity | Records | In library | Primary key | Required relations |
|---|---|---|---|---|---|
| 1 | `COMMUNICATION-TECHNOLOGIES` | 5 | 8 | `tech_id` | none |
| 2 | `COURSES` | 9 | 9 | `course_id` | `EDUCATIONAL-CATEGORIES` |
| 3 | `EDUCATIONAL-CATEGORIES` | 9 | 9 | `category_id` | none |
| 4 | `FAQ` | 8 | 8 | `faq_id` | `EDUCATIONAL-CATEGORIES` |
| 5 | `KD-X4-ACCESSORIES` | 9 | 9 | `accessory_id` | none |
| 6 | `KD-X4-DOCUMENTED-FUNCTIONS` | 14 | 14 | `function_id` | none |
| 7 | `KD-X4-FAQ` | 10 | 10 | `faq_id` | none |
| 8 | `KD-X4-HARDWARE` | 14 | 14 | `spec_id` | none |
| 9 | `KD-X4-INTERFACES` | 15 | 15 | `interface_id` | none |
| 10 | `KD-X4-MENU-TREE` | 9 | 10 | `menu_id` | `KD-X4-MENU-TREE` |
| 11 | `KD-X4-PUBLIC-MESSAGE-GUIDE` | 183 | 183 | `message_guide_id` | none |
| 12 | `KD-X4-SAFE-DIAGNOSTICS` | 7 | 7 | `diag_id` | none |
| 13 | `KD-X4-SERVICES` | 4 | 4 | `service_id` | none |
| 14 | `KD-X4-SOFTWARE-ECOSYSTEM` | 3 | 4 | `sw_id` | none |
| 15 | `KD-X4-VERSION-HISTORY` | 4 | 6 | `record_id` | none |
| 16 | `KEYDIY-REMOTE-FAMILIES` | 6 | 6 | `family_id` | none |
| 17 | `LESSONS` | 34 | 60 | `lesson_id` | `COURSES`, `EDUCATIONAL-CATEGORIES` |
| 18 | `QUIZ-QUESTIONS` | 33 | 46 | `question_id` | `QUIZZES`, `LESSONS` |
| 19 | `QUIZZES` | 5 | 9 | `quiz_id` | `COURSES` |
| 20 | `REMOTE-BATTERY-TYPES` | 12 | 12 | `battery_id` | none |
| 21 | `REMOTE-DIAGNOSTICS` | 5 | 7 | `diag_id` | none |
| 22 | `REMOTE-FREQUENCIES` | 4 | 7 | `freq_id` | none |
| 23 | `REMOTE-GLOSSARY` | 22 | 22 | `term_id` | none |
| 24 | `REMOTE-MANUFACTURERS` | 2 | 2 | `manufacturer_id` | none |
| 25 | `REMOTE-TYPES` | 3 | 7 | `type_id` | none |
| 26 | `RF-DATA-RATES` | 1 | 2 | `rate_id` | none |
| 27 | `RF-MODULATIONS` | 8 | 8 | `mod_id` | none |
| 28 | `SOURCES` | 25 | 32 | `source_id` | none |
| 29 | `TECHNICAL-GLOSSARY` | 30 | 30 | `glossary_id` | none |
| 30 | `TRANSPONDER-ALIASES` | 5 | 24 | `alias_id` | `TRANSPONDER-FAMILIES` |
| 31 | `TRANSPONDER-COMPATIBILITY` | 5 | 5 | `compat_id` | `TRANSPONDER-FAMILIES` |
| 32 | `TRANSPONDER-FAMILIES` | 26 | 28 | `family_id` | none |
| 33 | `TRANSPONDER-GLOSSARY` | 21 | 25 | `term_id` | none |
| 34 | `VEHICLE-GENERATIONS` | 193 | 209 | `generation_id` | `VEHICLE-MODELS` |
| 35 | `VEHICLE-MANUFACTURERS` | 41 | 41 | `manufacturer_id` | none |
| 36 | `VEHICLE-MODELS` | 189 | 214 | `record_id` | `VEHICLE-MANUFACTURERS` |
| 37 | `VEHICLE-OEM-REFERENCES` | 23 | 24 | `oem_ref_id` | `VEHICLE-MODELS` |
| 38 | `VEHICLE-SYSTEM-VARIANTS` | 189 | 210 | `variant_id` | `VEHICLE-MODELS` |

### COMMUNICATION-TECHNOLOGIES

`data/communication-technologies.json` · 5 of 8 library records · primary key `tech_id`

| Field | Class |
|---|---|
| `tech_id` | required |
| `name_ar` | required |
| `name_en` | required |
| `how_it_works_en` | optional |
| `how_it_works_ar` | optional |
| `evidence_status` | optional |
| `source_refs` | optional |

### COURSES

`data/courses.json` · 9 of 9 library records · primary key `course_id`

| Field | Class |
|---|---|
| `course_id` | required |
| `category_id` | required |
| `title_ar` | required |
| `title_en` | required |
| `level` | optional |
| `lesson_count` | optional |
| `prerequisites` | optional |
| `sort_order` | optional |

### EDUCATIONAL-CATEGORIES

`data/educational-categories.json` · 9 of 9 library records · primary key `category_id`

| Field | Class |
|---|---|
| `category_id` | required |
| `title_ar` | required |
| `title_en` | required |
| `description_ar` | optional |
| `description_en` | optional |
| `difficulty_floor` | optional |
| `sort_order` | optional |

### FAQ

`data/faq.json` · 8 of 8 library records · primary key `faq_id`

| Field | Class |
|---|---|
| `faq_id` | required |
| `question_ar` | required |
| `question_en` | required |
| `answer_ar` | optional |
| `answer_en` | optional |
| `category_id` | optional |
| `related_glossary_ids` | optional |
| `review_status` | optional |

### KD-X4-ACCESSORIES

`data/kd-x4-accessories.json` · 9 of 9 library records · primary key `accessory_id`

| Field | Class |
|---|---|
| `accessory_id` | required |
| `name_ar` | required |
| `name_en` | required |
| `quantity_in_box` | optional |
| `supplier_code` | optional |
| `included_in_box` | optional |
| `supports_device` | optional |
| `function_en` | optional |
| `evidence_status` | optional |
| `verification_status` | optional |
| `source_refs` | optional |

### KD-X4-DOCUMENTED-FUNCTIONS

`data/kd-x4-documented-functions.json` · 14 of 14 library records · primary key `function_id`

| Field | Class |
|---|---|
| `function_id` | required |
| `function_name_ar` | required |
| `function_name_en` | required |
| `category` | optional |
| `description_en` | optional |
| `description_ar` | optional |
| `applicable_device` | optional |
| `software_version` | optional |
| `accessory_requirements` | optional |
| `internet_requirements` | optional |
| `source_refs` | optional |
| `evidence_status` | optional |
| `claim_scope` | optional |
| `practical_verification_status` | optional |

### KD-X4-FAQ

`data/kd-x4-faq.json` · 10 of 10 library records · primary key `faq_id`

| Field | Class |
|---|---|
| `faq_id` | required |
| `question_ar` | required |
| `answer_ar` | required |
| `question_en` | optional |
| `answer_en` | optional |
| `source_refs` | optional |
| `evidence_status` | optional |
| `review_status` | optional |

### KD-X4-HARDWARE

`data/kd-x4-hardware.json` · 14 of 14 library records · primary key `spec_id`

| Field | Class |
|---|---|
| `spec_id` | required |
| `item` | required |
| `value_ar` | required |
| `value_en` | required |
| `note_en` | optional |
| `note_ar` | optional |
| `source_refs` | optional |

### KD-X4-INTERFACES

`data/kd-x4-interfaces.json` · 15 of 15 library records · primary key `interface_id`

| Field | Class |
|---|---|
| `interface_id` | required |
| `name` | required |
| `function_ar` | required |
| `function_en` | required |
| `device_model` | optional |
| `evidence_status` | optional |
| `source_refs` | optional |

### KD-X4-MENU-TREE

`data/kd-x4-menu-tree.json` · 9 of 10 library records · primary key `menu_id`

| Field | Class |
|---|---|
| `menu_id` | required |
| `title_ar` | required |
| `title_en` | required |
| `parent_menu_id` | optional |
| `description_en` | optional |
| `description_ar` | optional |
| `device_model` | optional |
| `software_version` | optional |
| `prerequisites` | optional |
| `internet_required` | optional |
| `accessory_required` | optional |
| `source_refs` | optional |
| `evidence_status` | optional |
| `verification_status` | optional |

### KD-X4-PUBLIC-MESSAGE-GUIDE

`data/kd-x4-public-message-guide.json` · 183 of 183 library records · primary key `message_guide_id`

| Field | Class |
|---|---|
| `message_guide_id` | required |
| `original_message` | required |
| `message_ar` | required |
| `category` | required |
| `original_language` | optional |
| `message_en` | optional |
| `message_type` | optional |
| `explanation_en` | optional |
| `explanation_ar` | optional |
| `documented_cause` | optional |
| `safe_diagnostic_checks_en` | optional |
| `safe_diagnostic_checks_ar` | optional |
| `modules_reporting` | optional |
| `source_refs` | optional |
| `translation_status` | optional |
| `review_status` | optional |
| `publication_eligibility` | optional |
| `error_table_ref` | optional |

### KD-X4-SAFE-DIAGNOSTICS

`data/kd-x4-safe-diagnostics.json` · 7 of 7 library records · primary key `diag_id`

| Field | Class |
|---|---|
| `diag_id` | required |
| `symptom_ar` | required |
| `safe_check_ar` | required |
| `symptom_en` | optional |
| `safe_check_en` | optional |
| `caution` | optional |
| `source_refs` | optional |
| `evidence_status` | optional |
| `verification_status` | optional |

### KD-X4-SERVICES

`data/kd-x4-services.json` · 4 of 4 library records · primary key `service_id`

| Field | Class |
|---|---|
| `service_id` | required |
| `name_ar` | required |
| `name_en` | required |
| `applies_to` | optional |
| `internet_requirement` | optional |
| `description_en` | optional |
| `description_ar` | optional |
| `source_refs` | optional |
| `evidence_status` | optional |
| `verification_status` | optional |

### KD-X4-SOFTWARE-ECOSYSTEM

`data/kd-x4-software-ecosystem.json` · 3 of 4 library records · primary key `sw_id`

| Field | Class |
|---|---|
| `sw_id` | required |
| `name` | required |
| `kind` | required |
| `platform` | optional |
| `connection` | optional |
| `internet_required` | optional |
| `documented_en` | optional |
| `documented_ar` | optional |
| `notes_en` | optional |
| `notes_ar` | optional |
| `source_refs` | optional |
| `evidence_status` | optional |

### KD-X4-VERSION-HISTORY

`data/kd-x4-version-history.json` · 4 of 6 library records · primary key `record_id`

| Field | Class |
|---|---|
| `record_id` | required |
| `product` | required |
| `version` | required |
| `platform` | optional |
| `release_date` | optional |
| `note_en` | optional |
| `note_ar` | optional |
| `source_refs` | optional |
| `evidence_status` | optional |
| `verification_status` | optional |

### KEYDIY-REMOTE-FAMILIES

`data/keydiy-remote-families.json` · 6 of 6 library records · primary key `family_id`

| Field | Class |
|---|---|
| `family_id` | required |
| `family_name` | required |
| `family_code` | optional |
| `description_en` | optional |
| `description_ar` | optional |
| `has_transponder` | optional |
| `frequency_stated` | optional |
| `typical_use` | optional |
| `notes` | optional |
| `source_refs` | optional |

### LESSONS

`data/lessons.json` · 34 of 60 library records · primary key `lesson_id`

| Field | Class |
|---|---|
| `lesson_id` | required |
| `course_id` | required |
| `title_ar` | required |
| `title_en` | required |
| `body_markdown_ar` | required |
| `body_markdown_en` | required |
| `category_id` | optional |
| `summary_ar` | optional |
| `summary_en` | optional |
| `difficulty_level` | optional |
| `prerequisites` | optional |
| `learning_objectives_ar` | optional |
| `learning_objectives_en` | optional |
| `estimated_minutes` | optional |
| `safety_notes` | optional |
| `related_glossary_ids` | optional |
| `source_references` | optional |
| `evidence_status` | optional |
| `translation_status` | optional |
| `review_status` | optional |
| `sort_order` | optional |

### QUIZ-QUESTIONS

`data/quiz-questions.json` · 33 of 46 library records · primary key `question_id`

| Field | Class |
|---|---|
| `question_id` | required |
| `quiz_id` | required |
| `lesson_id` | required |
| `question_ar` | required |
| `correct_answer` | required |
| `course_id` | optional |
| `type` | optional |
| `difficulty_level` | optional |
| `question_en` | optional |
| `options_ar` | optional |
| `options_en` | optional |
| `explanation_ar` | optional |
| `explanation_en` | optional |
| `source_references` | optional |
| `safety_related` | optional |
| `review_status` | optional |

### QUIZZES

`data/quizzes.json` · 5 of 9 library records · primary key `quiz_id`

| Field | Class |
|---|---|
| `quiz_id` | required |
| `course_id` | required |
| `title_ar` | required |
| `title_en` | required |
| `question_count` | optional |
| `passing_score` | optional |
| `sort_order` | optional |

### REMOTE-BATTERY-TYPES

`data/remote-battery-types.json` · 12 of 12 library records · primary key `battery_id`

| Field | Class |
|---|---|
| `battery_id` | required |
| `type` | required |
| `nominal_voltage_v` | optional |
| `capacity_mah` | optional |
| `diameter_mm` | optional |
| `height_mm` | optional |
| `common_use_en` | optional |
| `common_use_ar` | optional |
| `source_refs` | optional |

### REMOTE-DIAGNOSTICS

`data/remote-diagnostics.json` · 5 of 7 library records · primary key `diag_id`

| Field | Class |
|---|---|
| `diag_id` | required |
| `symptom_ar` | required |
| `symptom_en` | required |
| `safe_check_path_en` | optional |
| `safe_check_path_ar` | optional |
| `caution` | optional |
| `evidence_status` | optional |
| `source_refs` | optional |

### REMOTE-FREQUENCIES

`data/remote-frequencies.json` · 4 of 7 library records · primary key `freq_id`

| Field | Class |
|---|---|
| `freq_id` | required |
| `value` | required |
| `link` | optional |
| `meaning_en` | optional |
| `meaning_ar` | optional |
| `region` | optional |
| `range_note` | optional |
| `modulation_note` | optional |
| `evidence_status` | optional |
| `source_refs` | optional |

### REMOTE-GLOSSARY

`data/remote-glossary.json` · 22 of 22 library records · primary key `term_id`

| Field | Class |
|---|---|
| `term_id` | required |
| `term_ar` | required |
| `term_en` | required |
| `abbreviation` | optional |
| `definition_en` | optional |
| `definition_ar` | optional |
| `source_refs` | optional |

### REMOTE-MANUFACTURERS

`data/remote-manufacturers.json` · 2 of 2 library records · primary key `manufacturer_id`

| Field | Class |
|---|---|
| `manufacturer_id` | required |
| `manufacturer` | required |
| `brand` | optional |
| `product_lines` | optional |
| `official_site` | optional |
| `evidence_class` | optional |
| `verification_note` | optional |
| `source_refs` | optional |

### REMOTE-TYPES

`data/remote-types.json` · 3 of 7 library records · primary key `type_id`

| Field | Class |
|---|---|
| `type_id` | required |
| `type_name_ar` | required |
| `type_name_en` | required |
| `definition_en` | optional |
| `definition_ar` | optional |
| `has_transponder` | optional |
| `has_battery` | optional |
| `has_buttons` | optional |
| `typical_use` | optional |
| `distinguishing_features` | optional |
| `evidence_status` | optional |
| `source_refs` | optional |

### RF-DATA-RATES

`data/rf-data-rates.json` · 1 of 2 library records · primary key `rate_id`

| Field | Class |
|---|---|
| `rate_id` | required |
| `code` | required |
| `value` | required |
| `what_it_is_en` | optional |
| `what_it_is_ar` | optional |
| `applies_to` | optional |
| `evidence_status` | optional |
| `source_refs` | optional |

### RF-MODULATIONS

`data/rf-modulations.json` · 8 of 8 library records · primary key `mod_id`

| Field | Class |
|---|---|
| `mod_id` | required |
| `code` | required |
| `name` | required |
| `definition_en` | optional |
| `definition_ar` | optional |
| `modulation_family` | optional |
| `parent_modulation` | optional |
| `used_in_remote` | optional |
| `source_refs` | optional |

### SOURCES

`data/sources.json` · 25 of 32 library records · primary key `source_id`

| Field | Class |
|---|---|
| `source_id` | required |
| `title` | required |
| `type` | required |
| `evidence_class` | required |
| `format` | optional |
| `language` | optional |
| `pages_total` | optional |
| `pages_structured` | optional |
| `text_extraction_status` | optional |
| `index_status` | optional |
| `knowledge_extraction_status` | optional |
| `structured_records_produced` | optional |
| `coverage_brands` | optional |
| `time_coverage` | optional |
| `licence_status` | optional |
| `processed_status` | optional |
| `notes` | optional |
| `pages_in_educational_content` | optional |
| `url` | optional |

### TECHNICAL-GLOSSARY

`data/technical-glossary.json` · 30 of 30 library records · primary key `glossary_id`

| Field | Class |
|---|---|
| `glossary_id` | required |
| `term_ar` | required |
| `term_en` | required |
| `definition_en` | optional |
| `definition_ar` | optional |
| `difficulty_level` | optional |
| `source_references` | optional |
| `evidence_status` | optional |
| `review_status` | optional |

### TRANSPONDER-ALIASES

`data/transponder-aliases.json` · 5 of 24 library records · primary key `alias_id`

| Field | Class |
|---|---|
| `alias_id` | required |
| `family_id` | required |
| `alias_text` | required |
| `chip_id` | optional |
| `alias_kind` | optional |
| `stated_in` | optional |
| `source_ref` | optional |
| `evidence_status` | optional |
| `evidence_type` | optional |
| `record_note` | optional |

### TRANSPONDER-COMPATIBILITY

`data/transponder-compatibility.json` · 5 of 5 library records · primary key `compat_id`

| Field | Class |
|---|---|
| `compat_id` | required |
| `family_id` | required |
| `device_line` | optional |
| `app_asset` | optional |
| `app_family_token` | optional |
| `named_types` | optional |
| `named_types_sample` | optional |
| `basis` | optional |
| `claim_scope` | optional |
| `compatibility_status` | optional |
| `source_ref` | optional |
| `evidence_status` | optional |
| `evidence_type` | optional |
| `record_note` | optional |

### TRANSPONDER-FAMILIES

`data/transponder-families.json` · 26 of 28 library records · primary key `family_id`

| Field | Class |
|---|---|
| `family_id` | required |
| `chip_id` | required |
| `hyde_name` | optional |
| `hyde_evidence` | optional |
| `s011_name` | optional |
| `s011_product_codes` | optional |
| `manufacturer` | optional |
| `manufacturer_source` | optional |
| `chip_class` | optional |
| `in_s001` | optional |
| `in_s011` | optional |
| `brands_in_s001` | optional |
| `corroboration` | optional |
| `conflict_id` | optional |
| `conflict_class` | optional |
| `conflict_note` | optional |
| `position_s001` | optional |
| `position_s011` | optional |
| `source_ref` | optional |
| `evidence_status` | optional |
| `evidence_type` | optional |
| `record_note` | optional |

### TRANSPONDER-GLOSSARY

`data/transponder-glossary.json` · 21 of 25 library records · primary key `term_id`

| Field | Class |
|---|---|
| `term_id` | required |
| `term_ar` | required |
| `term_en` | required |
| `definition_en` | optional |
| `definition_ar` | optional |
| `source_ref` | optional |
| `claim_nature` | optional |
| `corroboration` | optional |
| `claim_scope` | optional |
| `evidence_status` | optional |
| `evidence_type` | optional |
| `record_note` | optional |

### VEHICLE-GENERATIONS

`data/vehicle-generations.json` · 193 of 209 library records · primary key `generation_id`

| Field | Class |
|---|---|
| `generation_id` | required |
| `brand` | required |
| `model` | required |
| `year_range` | optional |
| `year_start` | optional |
| `year_end` | optional |
| `source_pages` | optional |
| `source_ref` | optional |
| `generation_definition` | optional |
| `generation_note` | optional |
| `evidence_status` | optional |
| `evidence_type` | optional |
| `project_scope_status` | optional |
| `year_range_before_correction` | optional |
| `year_correction_basis` | optional |
| `model_before_correction` | optional |

### VEHICLE-MANUFACTURERS

`data/vehicle-manufacturers.json` · 41 of 41 library records · primary key `manufacturer_id`

| Field | Class |
|---|---|
| `manufacturer_id` | required |
| `brand` | required |
| `pages_in_source` | optional |
| `model_records` | optional |
| `distinct_models` | optional |
| `brand_verification_method` | optional |
| `first_page` | optional |
| `last_page` | optional |
| `source_ref` | optional |
| `evidence_status` | optional |
| `evidence_type` | optional |
| `record_note` | optional |

### VEHICLE-MODELS

`data/vehicle-models.json` · 189 of 214 library records · primary key `record_id`

| Field | Class |
|---|---|
| `record_id` | required |
| `brand` | required |
| `model` | required |
| `source_page` | optional |
| `brand_verification` | optional |
| `year_range` | optional |
| `year_ocr_suspect` | optional |
| `model_as_printed` | optional |
| `model_parse_method` | optional |
| `chip_id` | optional |
| `system_variant` | optional |
| `source_ref` | optional |
| `evidence_status` | optional |
| `evidence_type` | optional |
| `record_type` | optional |
| `year_range_before_correction` | optional |
| `year_correction_basis` | optional |
| `model_before_correction` | optional |
| `model_correction_basis` | optional |
| `exclusion_reason` | optional |
| `year_start` | optional |
| `year_end` | optional |
| `project_scope_status` | optional |

### VEHICLE-OEM-REFERENCES

`data/vehicle-oem-references.json` · 23 of 24 library records · primary key `oem_ref_id`

| Field | Class |
|---|---|
| `oem_ref_id` | required |
| `record_id` | required |
| `part_number_printed` | required |
| `brand` | optional |
| `model` | optional |
| `year_range` | optional |
| `source_page` | optional |
| `part_label` | optional |
| `source_ref` | optional |
| `evidence_status` | optional |
| `evidence_type` | optional |
| `record_note` | optional |

### VEHICLE-SYSTEM-VARIANTS

`data/vehicle-system-variants.json` · 189 of 210 library records · primary key `variant_id`

| Field | Class |
|---|---|
| `variant_id` | required |
| `record_id` | required |
| `system_variant` | required |
| `brand` | optional |
| `model` | optional |
| `year_range` | optional |
| `source_page` | optional |
| `source_ref` | optional |
| `variant_basis` | optional |
| `evidence_status` | optional |
| `evidence_type` | optional |
| `record_note` | optional |
