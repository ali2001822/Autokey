# DATA DICTIONARY

Every column in every table in this library, and how the tables relate.
Last updated: 2026-12-10 (batch 01.1).

Two vocabularies are used throughout and are never mixed.

**`evidence_status`** answers *how well is this supported*:
`manufacturer_documented`, `independently_documented`, `owner_confirmed_practical`,
`unverified`, `conflicting`, `outdated`.

**`compatibility_status`** answers *does it fit*, and appears only in compatibility
tables: `confirmed`, `conditional`, `provisional_unverified`, `incompatible`,
`conflicting`.

**`evidence_type`** answers *what kind of evidence is it*: `vendor_application_data`,
`device_string_table`, `published_documentation`, `owner_statement`.

---

## 01-Sources / SOURCE-REGISTER.xlsx

| Column | Type | Meaning |
|---|---|---|
| source_id | string | Stable ID, S001 to S015. Never reassigned. |
| title | string | Source title as published. |
| type | enum | book, manual, catalogue, reference, guide, device_data, app_package, desktop_app, conversation |
| format | string | Physical or digital form. |
| language | string | Language of the source content. |
| pages_total | int | Page count for paged sources. Blank for non-paged sources. Sum = 3,173. |
| text_extraction_status | enum | COMPLETE / PARTIAL / NONE / N/A. Is the text out of the file. |
| index_status | enum | INDEXED / NOT_INDEXED. Is the text searchable. |
| knowledge_extraction_status | enum | STRUCTURED_EXTRACTED / COMPLETE / PARTIAL / SCHEMA_ONLY / RECORDED_ONLY / NONE. Did records come out. |
| structured_records_produced | text | What was actually extracted, in words. |
| coverage_brands | string | Brands the source covers. |
| time_coverage | string | Model years the source covers. Separate from project scope. |
| licence_status | text | Redistribution status. Drives what may leave this library. |
| processed_status | enum | The batch-01 status word, kept for continuity: FULL_TEXT_INDEXED, FULLY_PARSED, PARTIALLY_PARSED, SCHEMA_ONLY, NOT_YET_EXTRACTED, RECORDED. |
| notes | text | Free notes, including what a source cannot prove. |

The three status columns are independent. A source with COMPLETE text and NONE
knowledge extraction is normal and is recorded that way.

---

## 03-KD-X4 / KD-X4-ERRORS.xlsx

3,569 rows, one per distinct message string found in the device application data.

| Column | Type | Meaning |
|---|---|---|
| message_id | string | ERR-0001 onward. Stable. |
| text_original | text | The string exactly as it appears in the vendor files. Never rewritten. |
| language | enum | EN / ES / PT / IT / FR / RO / ZH, detected from the text. |
| message_type | enum | ERROR / WARNING / SUCCESS / CONFIRMATION / INFO / STATUS / UNKNOWN. What the text does. |
| message_intent | enum | failure_report / result_report / user_prompt / caution / progress / instruction / statement. |
| subsystem_hint | enum or blank | communication / server / security_code / key_learning / eeprom_data / vehicle_condition / file_system. Filled only where the message names the subsystem. |
| text_en | text | Verified English rendering. |
| text_ar | text | Verified Arabic rendering, hand-translated. |
| translation_status | enum | translated_verified / original_is_english / translation_pending |
| modules_reporting | int | How many of the 90 modules contain this exact string. A count of appearances, not of field failures. |
| modules_list | string | Semicolon-separated module IDs containing the string. |
| has_placeholder | bool | The string contains a %s / %02X style slot. |
| previous_category | enum | The batch-01 category, kept so the reclassification can be audited. |
| source_ref | string | S012. |
| evidence_status | enum | manufacturer_documented. |
| evidence_type | enum | device_string_table. |

**What this table does not say.** It does not say which errors occur in the field,
how often, or why. `modules_reporting` is a property of the vendor string table.
No cause ranking is derivable from it.

---

## 03-KD-X4 / KD-X4-COMPATIBILITY.xlsx

90 rows, one per OBD module file in the device application data.

| Column | Type | Meaning |
|---|---|---|
| module_id | string | The rf module identifier, e.g. rf13217. Matches the config filename. |
| module_family | enum | KDX4 / KDBOX_X4 / KDX3 / MATE1. Token found in the module version string. |
| device_line | enum | KD-X4 / KD-BOX / KD-X3 / KD-MATE. Derived from module_family. |
| device_applicability | enum | likely_x4_by_naming (51) / other_device_line_by_naming (39). Naming evidence only. |
| applicability_basis | text | States what the classification rests on. |
| x4_support_status | enum | undetermined_no_device_log for all 90. Cannot be raised without a device-side log or a published X4 support list. |
| module_label | string | Label from the version string, e.g. VW MQB. |
| brand_token | string | First token of module_label. A token, not a resolved brand. |
| system_token | string | Remaining tokens, e.g. MQB. Blank when the string gives none. |
| record_kind | enum | brand_system_module / tool_function |
| version | string | Version parsed from the string. |
| build_date | date | ISO date parsed from the string. Blank when absent. |
| binary_bytes | int | Size of the module binary. |
| binary_md5 | string | MD5 of the module binary, so a record can be identified. The binary itself is not distributed. |
| string_entries | int | Number of string-table entries in the module. |
| has_akl / has_add / has_del / has_eeprom / has_pin / has_emerg / has_keycount / has_odo | Y/N | Which capability keywords appear in that module's own string table. Keyword presence, not proven function support. |
| raw_version | string | The full version string, unparsed. |
| source_ref | string | S012. |
| evidence_status | enum | manufacturer_documented. |
| evidence_type | enum | vendor_application_data. |

---

## 03-KD-X4 / KD-X4-SOFTWARE-VERSIONS.xlsx

One row per module: a version-focused view of the same 90 records as
KD-X4-COMPATIBILITY, same module_id. Columns: module_id, module_label,
module_family, device_line, device_applicability, version, build_date,
binary_bytes, binary_md5, string_entries, raw_version_string, source_ref,
evidence_status, evidence_type.

Two module files can share the same version string; they are distinct rf IDs and
are not duplicates.

---

## 03-KD-X4 / KD-X4-FUNCTIONS.xlsx

8 rows. Columns: function_id (FN-001 onward), name_en, name_ar, category,
description_en, description_ar, evidence_type, modules_supporting, source_ref,
evidence_status.

A function listed here means the wording for it exists in module string tables. It
does not mean the KD-X4 performs it. modules_supporting counts modules whose
strings mention the function.

---

## 07-JSON-Exports

Four files, each generated from the same rows as its Excel counterpart in the same
pass, so field sets and row counts are identical:

| JSON | Excel counterpart | Rows |
|---|---|---|
| kd-x4-errors.json | KD-X4-ERRORS.xlsx | 3,569 |
| kd-x4-modules.json | KD-X4-COMPATIBILITY.xlsx | 90 |
| kd-x4-software-versions.json | KD-X4-SOFTWARE-VERSIONS.xlsx | 90 |
| kd-x4-functions.json | KD-X4-FUNCTIONS.xlsx | 8 |

---

## Relationships

- KD-X4-ERRORS.modules_list holds rf IDs, foreign key into KD-X4-COMPATIBILITY.module_id.
- KD-X4-SOFTWARE-VERSIONS.module_id is the same key as KD-X4-COMPATIBILITY.module_id.
- Every record carries source_ref pointing at SOURCE-REGISTER.source_id.
- device_applicability is derived from module_family, which is derived from
  raw_version. Change one and the chain is rebuilt, not patched.

---

## Conventions

- One record per row. No merged cells. No multiple records in one cell.
- Dates ISO YYYY-MM-DD. Currencies ISO 4217. Countries ISO 3166-1 alpha-2.
- Arabic and English in separate columns.
- Missing information is left blank and explained in KNOWLEDGE-GAPS.md. It is
  never filled with a plausible value.

---

# Batch 02 tables (transponders)

## 04-Structured-Data / TRANSPONDER-FAMILIES.xlsx (28 rows)

| Column | Meaning |
|---|---|
| family_id | TF-01 onward. Stable. |
| chip_id | The family identifier as the sources print it (46, 4C, 48, 8A, 4D...). Grouped identifiers such as `4D` or `CN1-CN5` mean the source does not separate them. |
| hyde_name | The wording S001 uses for that family. Blank where S001 does not name it. |
| manufacturer | Only where a source states it. Blank otherwise, and explained in G-T3. |
| chip_class | crypto / crypto_aes / read_write / multi / blank. Taken from the source wording. |
| hyde_evidence | The S001 reference, or "not stated". |
| s011_name | The catalogue wording for the same family, where the catalogue has it. |
| s011_product_codes | Catalogue codes carrying that chip reference. |
| brands_in_s001 | Brands S001 associates with the family. |
| conflict_note | Set where sources disagree. |
| source_ref / evidence_status / evidence_type | As everywhere else. |

## TRANSPONDER-PRODUCTS.xlsx (44 rows)

| Column | Meaning |
|---|---|
| product_id | TP-001 onward. Stable. |
| catalogue_code | The printed code, e.g. GS-TC-002. |
| chip_reference_printed | The chip name exactly as the catalogue prints it for that code. |
| brand_coverage_printed | The brands printed above that code. |
| chip_reference_on_detail_page | What the detail page prints for the same code, where it differs or adds. |
| conflict_note | Where the two catalogue pages disagree. |
| pages | Which catalogue pages were read. |
| product_type | transponder chip (aftermarket). |
| source_ref | S011. |

## TRANSPONDER-ALIASES.xlsx (24 rows)

| Column | Meaning |
|---|---|
| alias_id | AL-001 onward. |
| family_id | Foreign key into TRANSPONDER-FAMILIES. |
| chip_id | The identifier repeated for convenience. |
| alias_text | The alternative name as printed. |
| alias_kind | What kind of name it is: part number, protocol family, profile code, market nickname, functional description. |
| stated_in | Source and page where the pairing is stated. |
| source_ref / evidence_status / evidence_type | As everywhere else. |

No alias in this table was produced by reasoning about similar numbers. Each one is
quoted from a source.

## TRANSPONDER-COMPATIBILITY.xlsx (5 rows)

| Column | Meaning |
|---|---|
| compat_id | TC-01 onward. |
| family_id | Chip family. |
| device_line | KD device (app data). |
| app_asset | The asset directory in S013. |
| app_family_token | The family token the app uses. |
| named_types | How many named types that table lists. |
| named_types_sample | First twelve names, for orientation. |
| basis | Exactly what the row rests on. |
| compatibility_status | provisional_unverified on every row. |

## TRANSPONDER-VEHICLE-CHIPS.xlsx (214 rows)

| Column | Meaning |
|---|---|
| record_id | VC-0001 onward. |
| source_page | Page in S001. |
| brand | Carried forward from the book's section headers. |
| model_line | The model and year line from the page header, as OCR read it. |
| chip_id_recovered | The chip ID where OCR preserved it. Blank on 173 rows. |
| chip_description_printed | The chip wording exactly as printed. |
| chip_type_printed | The physical package as printed. |
| clone_type_printed | The clone type as printed. |
| reusable_printed | The reusable field as printed. |
| note | Explains a blank chip ID. |

## 05-Education / TRANSPONDER-GLOSSARY.xlsx (25 rows)

term_id, term_en, term_ar, definition_en, definition_ar, source_ref,
evidence_status, evidence_type. Definitions state only what the sources say; where a
field is a source claim rather than a tested fact, the definition says so.

## Batch 02 JSON exports

| JSON | Rows |
|---|---|
| transponder-families.json | 28 |
| transponder-products.json | 44 |
| transponder-aliases.json | 24 |
| transponder-compatibility.json | 5 |
| transponder-vehicle-chips.json | 214 |
| transponder-glossary.json | 25 |

---

---

# إضافات Batch 03 وBatch 04

## 1. ملفات المركبات

### VEHICLE-MANUFACTURERS — 41 صفًا
| العمود | مثال من البيانات |
|---|---|
| `manufacturer_id` | VM-001 |
| `brand` | ACURA |
| `pages_in_source` | 14 |
| `model_records` | 5 |
| `distinct_models` | 5 |
| `brand_verification_method` | page_footer |
| `first_page` | 25 |
| `last_page` | 45 |
| `source_ref` | S001 |
| `evidence_status` | independently_documented |
| `evidence_type` | third_party_reference_book |
| `record_note` |  |

### VEHICLE-MODELS — 214 صفًا
| العمود | مثال من البيانات |
|---|---|
| `record_id` | VC-0001 |
| `source_page` | 26 |
| `brand` | ACURA |
| `brand_verification` | page_footer_ocr |
| `model` | CL |
| `year_range` | 1998-2003 |
| `year_ocr_suspect` | no |
| `model_as_printed` | 1998-2003 CL |
| `model_parse_method` | year_then_model |
| `chip_id` | 13 |
| `system_variant` | transponder_only |
| `source_ref` | S001 |
| `evidence_status` | independently_documented |
| `evidence_type` | third_party_reference_book |
| `record_type` | vehicle_record |
| `year_range_before_correction` |  |
| `year_correction_basis` |  |
| `model_before_correction` |  |
| `model_correction_basis` |  |
| `exclusion_reason` |  |
| `year_start` | 1998 |
| `year_end` | 2003 |
| `project_scope_status` | partially_in_scope |

عمود `record_type` يفصل سجل المركبة (`vehicle_record`) عن صفحة نوع مفتاح (`key_type_page`).
عمود `project_scope_status` يأخذ: `in_scope` (يبدأ 2000 أو بعدها)، `partially_in_scope` (بدأ قبل 2000 واستمر بعده)، `out_of_scope` (انتهى قبل 2000)، `unknown` (بلا نطاق)، `not_applicable` (ليس سجل مركبة).
أعمدة `*_before_correction` و`*_correction_basis` تحفظ القيمة قبل التصحيح وسبب التصحيح والصفحة التي قُرئت.

### VEHICLE-GENERATIONS — 209 صفًا
| العمود | مثال من البيانات |
|---|---|
| `generation_id` | VG-001 |
| `brand` | ACURA |
| `model` | CL |
| `year_range` | 1998-2003 |
| `year_start` | 1998 |
| `year_end` | 2003 |
| `source_pages` | 26 |
| `source_ref` | S001 |
| `generation_definition` | printed_model_year_range |
| `generation_note` | Printed model year range from the spec page. Not a manufactu |
| `evidence_status` | independently_documented |
| `evidence_type` | third_party_reference_book |
| `project_scope_status` | partially_in_scope |
| `year_range_before_correction` |  |
| `year_correction_basis` |  |
| `model_before_correction` |  |

`generation_definition = printed_model_year_range` في كل الصفوف: النطاق المطبوع ليس كود جيل مصنّع.

### VEHICLE-SYSTEM-VARIANTS — 210 صفًا
| العمود | مثال من البيانات |
|---|---|
| `variant_id` | VS-0001 |
| `record_id` | VC-0001 |
| `brand` | ACURA |
| `model` | CL |
| `year_range` | 1998-2003 |
| `system_variant` | transponder_only |
| `source_page` | 26 |
| `source_ref` | S001 |
| `variant_basis` | printed wording on the spec page (PROXIMITY / SMART KEY / RE |
| `evidence_status` | independently_documented |
| `evidence_type` | third_party_reference_book |
| `record_note` | Classification from printed page wording only. No capability |

### VEHICLE-OEM-REFERENCES — 24 صفًا
| العمود | مثال من البيانات |
|---|---|
| `oem_ref_id` | OR-0001 |
| `record_id` | VC-0001 |
| `brand` | ACURA |
| `model` | CL |
| `year_range` | 1998-2003 |
| `source_page` | 26 |
| `part_label` | Acura |
| `part_number_printed` | 35113-SY8-A01 |
| `source_ref` | S001 |
| `evidence_status` | independently_documented |
| `evidence_type` | third_party_reference_book |
| `record_note` | Dealer key part number as printed on the spec page. A refere |

### VEHICLE-CONFLICTS — 39 صفًا
| العمود | مثال من البيانات |
|---|---|
| `conflict_id` | VC-001 |
| `record_id` | VC-0019 |
| `brand` | CHEVROLET |
| `model` | CRUZE |
| `source_page` | 118 |
| `field` | year_range |
| `value_printed` | 2041-2013 |
| `conflict_class` | ocr_value_suspect |
| `detail` | Printed year range as read is outside the plausible range or |
| `position` | S001 p.118 header line |
| `status` | resolved_visual_read |
| `resolution_required` | none |
| `resolution_note` | page 118 re-read at 400 dpi: header reads 2011-2013 CRUZE; O |
| `resolution_basis` | visual_read_400dpi_page_header |

`status` يأخذ: `resolved_visual_read`، `closed_false_positive`، `resolved_reclassified`، `open`.

## 2. ملفات التعليم

### LESSONS — 48 صفًا، 21 حقلًا
| العمود | مثال من البيانات |
|---|---|
| `lesson_id` | LES-001 |
| `course_id` | CRS-01 |
| `category_id` | CAT-01 |
| `title_ar` | ما هو المفتاح الإلكتروني |
| `title_en` | What an electronic key is |
| `summary_ar` | مدخل عام يشرح لماذا أصبح للمفتاح جزء إلكتروني بجانب الجزء ال |
| `summary_en` | An introduction to why a vehicle key gained an electronic pa |
| `difficulty_level` | Beginner |
| `prerequisites` |  |
| `learning_objectives_ar` | أن تشرح وظيفة الجزء الميكانيكي والجزء الإلكتروني في المفتاح. |
| `learning_objectives_en` | Explain the mechanical and the electronic job of a key. |
| `body_markdown_ar` | ## الفكرة

المفتاح في المركبة الحديثة يقوم بعملين مختلفين تم |
| `body_markdown_en` | ## The idea

A key in a modern vehicle does two completely d |
| `estimated_minutes` | 8 |
| `safety_notes` | لا تتضمن هذه الدفعة أي إجراءات تجاوز. المعرفة هنا وصفية فقط. |
| `related_glossary_ids` | GL-001,GL-002 |
| `source_references` | S001,S008 |
| `evidence_status` | source_grounded |
| `translation_status` | complete |
| `review_status` | draft_for_review |
| `sort_order` | 1 |

`evidence_status`: `source_grounded` أو `general_reference` أو `mixed`.
`translation_status`: `complete` عندما كُتب النصان العربي والإنجليزي معًا.
`review_status`: `draft_for_review` حتى مراجعة بشرية.

### EDUCATIONAL-CATEGORIES / COURSES / TECHNICAL-GLOSSARY / QUIZZES / QUIZ-QUESTIONS / FAQ
كلها بنفس المبدأ: معرّف فريد، عنوان عربي وإنجليزي، وربط بالقسم أو الدرس، وحالة مراجعة.
`QUIZ-QUESTIONS.type` يأخذ `mcq` أو `true_false` أو `short_answer`، و`correct_answer` نصّي دائمًا، و`options_ar/en` مفصولة بـ `|`.

---

# Batch 05 — remote and RF tables (added 2026-12-10)

Twelve tables in `06-Remote-Encyclopedia/`, each with a matching JSON in
`07-JSON-Exports/`. All identifiers are stable and never reused.

## REMOTE-TYPES (7)
`type_id` RT-nn · `type_name_en` / `type_name_ar` · `definition_en` / `definition_ar` ·
`has_transponder`, `has_battery`, `has_buttons` (yes/no/varies) · `typical_use` ·
`distinguishing_features` · `evidence_status` · `source_refs`.

## REMOTE-MANUFACTURERS (2)
`manufacturer_id` RM-nn · `manufacturer` · `brand` · `product_lines` · `official_site` ·
`evidence_class` (`reseller_documentation`, `not_researched`) · `verification_note` ·
`source_refs`.

## KEYDIY-REMOTE-FAMILIES (6)
`family_id` KF-nn · `family_name` · `family_code` (B, NB, ZB, FGB, TB/TDB, MLB) ·
`description_en` / `description_ar` · `has_transponder` · `frequency_stated` ·
`typical_use` · `notes` · `source_refs`.

## REMOTE-PRODUCTS (74)
`product_id` RP-nnn · `model_code` (as published) · `series` (must match a family code) ·
`name_as_published` · `button_count` (integer, 0 when the name does not state it) ·
`button_layout` (3, 4, 3+1, 4+1) · `frequency_documented` (blank when the page states none) ·
`technology` · `source_refs`.

## REMOTE-FREQUENCIES (7)
`freq_id` RF-nn · `link` (LF/UHF) · `value` · `meaning_en` / `meaning_ar` · `region` ·
`range_note` · `modulation_note` · `evidence_status` · `source_refs`.

## RF-MODULATIONS (9)
`mod_id` MD-nn · `code` · `name` · `definition_en` / `definition_ar` ·
`used_in_remote` · `source_refs`.

## COMMUNICATION-TECHNOLOGIES (8)
`tech_id` TC-nn · `name_en` / `name_ar` · `how_it_works_en` / `how_it_works_ar` ·
`evidence_status` (`documented` or `general_reference`) · `source_refs`.

## REMOTE-BATTERY-TYPES (12)
`battery_id` BT-nn · `type` · `nominal_voltage_v` · `capacity_mah` (range as published) ·
`diameter_mm` · `height_mm` · `common_use_en` / `common_use_ar` · `source_refs`.

## REMOTE-PART-REFERENCES (111)
`reference_id` RR-nnn · `product_id` · `model_code` · `reference_type`
(`supplier_product_code` or `published_vehicle_type`) · `reference_value` ·
`applies_to` · `confidence` · `source_refs` · `note`.
Never an OEM part number: none was documented in the sources read.

## KEYDIY-DEVICES (4)
`device_id` KD-nn · `model` · `role_en` / `role_ar` · `capability_note_en` /
`capability_note_ar` · `evidence_status` · `source_refs`.

## REMOTE-DIAGNOSTICS (7)
`diag_id` DG-nn · `symptom_en` / `symptom_ar` · `safe_check_path_en` /
`safe_check_path_ar` · `caution` · `evidence_status` · `source_refs`.

## REMOTE-GLOSSARY (22)
`term_id` RG-nn · `abbreviation` · `term_en` / `term_ar` · `definition_en` /
`definition_ar` · `source_refs`.

## MEDIA-REGISTER (`06-Media/`)
`diagram_id` Dnn · `file_svg` · `file_png` · `linked_lesson` · `linked_section` ·
`title_en` · `usage_rights` · `derivation` · `source_refs` · `technical_status` ·
`review_status` · `created_in_batch`. Not paired with JSON: it registers files, not data.

## KD-X4 tables (Batch 06)

Each of these has a JSON twin in `07-JSON-Exports/` in the workbook's own column order.

- **KD-X4-HARDWARE** (14) `spec_id` · `item` · `value_en` / `value_ar` · `note_en` / `note_ar` ·
  `source_refs`. One row per documented figure, page-referenced to S027.
- **KD-X4-INTERFACES** (15) `interface_id` · `name` · `function_en` / `function_ar` ·
  `device_model` · `evidence_status` · `source_refs`. One row per documented port, button or
  indicator, with the function the manual states.
- **KD-X4-ACCESSORIES** (9) `accessory_id` · `name_en` / `name_ar` · `quantity_in_box` ·
  `supplier_code` · `included_in_box` · `supports_device` · `function_en` · `evidence_status` ·
  `verification_status` · `source_refs`. The package list as printed, not as shipped by a given
  distributor.
- **KD-X4-SOFTWARE-ECOSYSTEM** (4) `sw_id` · `name` · `kind` · `platform` · `connection` ·
  `internet_required` · `documented_en` / `documented_ar` · `notes_en` / `notes_ar` ·
  `source_refs` · `evidence_status`. Device firmware, phone application, PC software and the
  in-device database are separate rows and must never be merged.
- **KD-X4-MENU-TREE** (10) `menu_id` · `parent_menu_id` · `title_en` / `title_ar` ·
  `description_en` / `description_ar` · `device_model` · `software_version` · `prerequisites` ·
  `internet_required` · `accessory_required` · `source_refs` · `evidence_status` ·
  `verification_status`. Only items printed in a source that was read; `verification_status`
  separates documented from owner-verified.
- **KD-X4-DOCUMENTED-FUNCTIONS** (14) `function_id` · `function_name_en` / `_ar` · `category` ·
  `description_en` / `_ar` · `applicable_device` · `software_version` · `accessory_requirements` ·
  `internet_requirements` · `source_refs` · `evidence_status` · `claim_scope` ·
  `practical_verification_status`. Distinct from KD-X4-FUNCTIONS, which holds inferred categories.
- **KD-X4-VERSION-HISTORY** (6) `record_id` · `product` · `platform` · `version` · `release_date` ·
  `note_en` / `note_ar` · `source_refs` · `evidence_status` · `verification_status`. Distinct from
  KD-X4-SOFTWARE-VERSIONS, which holds the 90 application-derived version records.
- **KD-X4-SAFE-DIAGNOSTICS** (7) `diag_id` · `symptom_en` / `_ar` · `safe_check_en` / `_ar` ·
  `caution` · `source_refs` · `evidence_status` · `verification_status`. Safe checks only; no row
  describes a write, programming or firmware operation.
- **KD-X4-PUBLIC-MESSAGE-GUIDE** (183) `message_guide_id` · `original_message` ·
  `original_language` · `message_en` / `message_ar` · `category` · `message_type` ·
  `explanation_en` / `_ar` · `documented_cause` · `safe_diagnostic_checks_en` / `_ar` ·
  `modules_reporting` · `source_refs` · `translation_status` · `review_status` ·
  `publication_eligibility` · `error_table_ref`. `documented_cause` is `not_documented` on every
  row by design: the sources do not explain message causes. Security-sensitive strings are excluded
  before selection and are not represented here at all.
- **KD-X4-FAQ** (10) `faq_id` · `question_ar` / `question_en` · `answer_ar` / `answer_en` ·
  `source_refs` · `evidence_status` · `review_status`.
- **KD-X4-SERVICES** (4) `service_id` · `name_en` / `name_ar` · `applies_to` ·
  `internet_requirement` · `description_en` / `_ar` · `source_refs` · `evidence_status` ·
  `verification_status`.

---

## Batch 10 additions

Batch 10 added no new data table. It added a classification layer, an import package, two planning workbooks and the final reports.

### 08-Quality-Reports / READINESS-CLASSIFICATION.xlsx

One row per record in the library (5,670 rows). Not a data table: it is a view over every table and is excluded from record counts.

| Column | Type | Meaning |
|---|---|---|
| entity | string | the table the record belongs to |
| record_id | string | the record's primary key inside that table |
| primary_status | enum | `candidate_for_import_as_draft`, `research_only`, `excluded_from_publication`. Exactly one per record |
| research_only | yes/no | may be used for research, not for a public product |
| needs_source_verification | yes/no | rests on a search excerpt rather than a read document |
| needs_technical_review | yes/no | no human has signed off that the record is right |
| needs_translation_review | yes/no | Arabic written for this project, not yet read by a reviewer |
| needs_owner_verification | yes/no | only the owner's device can confirm it |
| candidate_for_import_as_draft | yes/no | mirror of `primary_status`, for filtering |
| excluded_from_publication | yes/no | mirror of `primary_status`, for filtering |
| reason | string | why this record received this class, in one sentence |

### IMPORT-CANDIDATE/ (the draft import package)

Not part of the research library. Each entity is one JSON array with its own SHA-256 in `IMPORT-MANIFEST.json`. Field documentation is in `IMPORT-CANDIDATE/IMPORT-DATA-DICTIONARY.md`, relations in `IMPORT-ENTITY-RELATIONSHIPS.md`, load order in `IMPORT-ORDER.md`, checks in `IMPORT-VALIDATION-RULES.md`.

The one new rule the dev team must implement is the transponder join: `TRANSPONDER-ALIASES.family_id` and `TRANSPONDER-COMPATIBILITY.family_id` hold `ID46`-style codes and resolve as `family_id = 'ID' || TRANSPONDER-FAMILIES.chip_id`.

### 08-Quality-Reports / EDUCATIONAL-BACKLOG.xlsx and FUTURE-KNOWLEDGE-BACKLOG.xlsx

Planning workbooks, not data tables. `EDUCATIONAL-BACKLOG` holds 48 lesson-level items computed from Arabic word counts and quiz coverage. `FUTURE-KNOWLEDGE-BACKLOG` holds the 61 recorded gaps, each with the source that would close it and the batch that would carry it.
