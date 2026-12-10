## 2026-12-10 — batch 10.1 (owner review corrections)

Delivered as `Autokey-Knowledge-Base-Final-v1.1.zip` and `Autokey-Import-Candidate-v1.1.zip`.

### Fixed in the import package
- `QUIZZES.question_count` recomputed from the packaged questions; the four quizzes with no packaged question (QZ-02, QZ-05, QZ-06, QZ-07) are excluded from the package only and stay in the library with their 12 questions. QZ-03 now records 2.
- `VEHICLE-MODELS` limited to the 189 `in_scope` records; the 4 key-type pages, 1 out-of-scope, 19 partially-in-scope and 1 unknown record stay in the library for review.
- Vehicle dependants re-checked after the filter: 21 system variants, 16 generations, 1 OEM reference removed with their models.
- New `SOURCES` entity inside the package (25 register rows) so every source reference resolves inside the package; `source_reference_check.unresolved = 0`.
- New `IMPORT-ID-MAPPING.md`: all IDs preserved verbatim, plus the eight relations that need mapping at import time with a deterministic rule each.
- Manifest regenerated as `import-candidate-1.1` with `derived_counts`, `foreign_key_closure` (14 relations, 0 dangling) and new SHA-256 for every data and media file.
- The source-reference scan now reads only source columns; car model names such as S200 and S350 no longer register as source IDs.

### Added
- `08-Quality-Reports/BATCH-10.1-CORRECTIONS-REPORT.md`, and the sixth import document `IMPORT-ID-MAPPING.md` (seven in total).

### Unchanged on purpose
- Nothing was deleted from the research library. No knowledge added, no batch 07/08/09 work, no lesson expansion, no database connection, no import.

---

## 2026-12-10 — batch 10 (final consolidation)

### Added
- `07-JSON-Exports/readiness-classification.json` and `08-Quality-Reports/READINESS-CLASSIFICATION.xlsx`: all 5,670 records classified as candidate / research-only / excluded, with five need-flags.
- `IMPORT-CANDIDATE/`: 37 entities, 1,227 records, 32 media files, manifest with SHA-256 per file, `IMPORT-FK-CLOSURE.json`, `IMPORT-FK-PRUNED.json`, and six import documents (data dictionary, relationships, order, validation rules, readiness, exclusions).
- `08-Quality-Reports/`: `BATCH-10-FINAL-QA-REPORT.md`, `FINAL-KNOWLEDGE-INVENTORY.md`, `FINAL-SOURCE-COVERAGE-REPORT.md`, `FINAL-CONTENT-READINESS-REPORT.md`, `FINAL-KNOWLEDGE-GAPS.md`, `FINAL-HANDOVER-REPORT.md`, `EDUCATIONAL-BACKLOG.xlsx`, `FUTURE-KNOWLEDGE-BACKLOG.xlsx`.
- `08-Quality-Reports/stats.py` shipped inside the library so every number in `PROGRESS.md` can be recomputed.

### Changed
- `PROGRESS.md` rebuilt from computed numbers for batch 10; the batch-05 figures are superseded.
- `README.md` rewritten for the final structure.
- `verify_all.py` now excludes the report workbooks and the restricted folder from the data scan; it previously counted the classification sheet as a data table and raised one false duplicate-ID issue.

### Fixed
- `SOURCE-REGISTER.xlsx`: `TOTAL` row removed and five `=SUM(...)` formula cells cleared, leaving 32 data rows S001-S032; `source-register.json` re-exported.
- Lesson LES-059 (Arabic and English) no longer states that messages were published; the wording is now "documented in this library". No publication claim exists anywhere in the library.
- Package foreign keys closed: 13 quiz questions whose lessons are not candidates and 1 transponder alias whose family is not a candidate were pruned and logged.
- `REMOTE-PRODUCTS` and `KEYDIY-DEVICES` removed from the package entity list; both are reseller-sourced only and had no candidate records.

### Not done, on purpose
- Batches 07 (Smart Key), 08 (other devices) and 09 (prices) are `DEFERRED_BY_OWNER`. Nothing was started, nothing was deleted.
- No database was connected, no import was run, nothing was published.

---

# CHANGELOG

## 2026-12-10 — batch 01.1 (corrections)

Everything below responds to the batch-01 QA feedback.

### Changed
- `SOURCE-REGISTER.xlsx` rebuilt. Three independent status columns replace the single
  processed word: `text_extraction_status`, `index_status`,
  `knowledge_extraction_status`. Page total is now a formula.
- `KD-X4-COMPATIBILITY.xlsx` rebuilt with `module_family`, `device_line`,
  `device_applicability`, `applicability_basis`, `x4_support_status`,
  `module_label`, `brand_token`, `system_token`, `record_kind`.
- `KD-X4-ERRORS.xlsx` rebuilt. Old `category` replaced by `message_type` (7 values)
  plus `message_intent` and `subsystem_hint`. `language` added. `text_en` and
  `text_ar` added with `translation_status`. Old category kept as
  `previous_category` so the change can be audited.
- `KD-X4-SOFTWARE-VERSIONS.xlsx` rebuilt with device-line columns and evidence fields.
- `KD-X4-FUNCTIONS.xlsx` — `evidence_status` corrected from `provisional_unverified`
  to `manufacturer_documented` on all 8 rows.
- `DATA-DICTIONARY.md` rewritten to cover every column, including the new ones.

### Renamed
- `03-KD-X4/KD-X4-COMPLETE-GUIDE.md` → `03-KD-X4/KD-X4-EXTRACTED-REFERENCE.md`.
  It is an extraction record, not a usage guide. Content unchanged; title and
  framing corrected.

### Added
- `03-KD-X4/KD-X4-GUIDE-INDEX.md` — planned structure of the real device guide,
  section by section, with source availability per section.
- `07-JSON-Exports/kd-x4-functions.json`
- `07-JSON-Exports/kd-x4-software-versions.json`
- `08-Quality-Reports/BATCH-01.1-CORRECTIONS-REPORT.md`

### Corrected numbers
| Item | Batch 01 | Batch 01.1 |
|---|---|---|
| Library pages | 2,873 | 3,173 |
| Pages with text extracted | not separated | 2,896 |
| Pages converted to structured records | not separated | 3 |
| Sources fully parsed (claim) | 6 | text COMPLETE 8, knowledge COMPLETE 1 |
| KDX3 modules | 8 | 14 |
| Modules treated as X4-supported | 90 | 51 likely by naming, 90 undetermined |
| Message categories | 5 domain buckets, OTHER 1,364 | 7 types, OTHER 0, UNKNOWN 179 |
| JSON files | 2 (report claimed 4) | 4, all present, full field parity |

### Retracted
- The claim that network or internet problems are the biggest cause of device
  failure. It was inferred from string frequency. Withdrawn, not restated.

### Unchanged
- Data-protection posture: no credentials, no decryption, no bypass procedures, no
  redistribution of vendor binaries.
- Project scope statement corrected to 2000+ (see corrections report item 9).

## 2026-12-10 — batch 02 (transponders)

### Added
- `04-Structured-Data/TRANSPONDER-FAMILIES.xlsx` — 28 chip families
- `04-Structured-Data/TRANSPONDER-PRODUCTS.xlsx` — 44 catalogue products from S011
- `04-Structured-Data/TRANSPONDER-ALIASES.xlsx` — 24 source-stated aliases
- `04-Structured-Data/TRANSPONDER-COMPATIBILITY.xlsx` — 5 device-side chip rows
- `04-Structured-Data/TRANSPONDER-VEHICLE-CHIPS.xlsx` — 214 per-vehicle chip records
  from S001. Added beyond the requested file list because S001 carries this data and
  nothing else records which chip a model uses.
- `04-Structured-Data/TRANSPONDER-KNOWLEDGE-GAPS.md` — 10 gaps
- `05-Education/TRANSPONDER-GLOSSARY.xlsx` — 25 bilingual terms
- `02-Fundamentals/TRANSPONDER-FUNDAMENTALS.md` — 9 teaching sections
- `08-Quality-Reports/BATCH-02-EXTRACTION-REPORT.md`
- `08-Quality-Reports/BATCH-02-QA-REPORT.md`
- `07-JSON-Exports/transponder-*.json` — 6 files, field parity with Excel

### Changed
- `SOURCE-REGISTER.xlsx` gained a `pages_structured` column. S001 = 214, S011 = 3,
  all others 0. Total 217.
- S001 and S011 `structured_records_produced` updated to describe the batch-02 output.

### Notes
- S011 has no text layer. Its pages were read visually at 300 dpi because OCR
  mis-aligned product codes against chip names.
- Per-type chip payload JSON files in S013 were not opened. Only catalogue metadata
  was read.

## Batch 02.1 — تصحيح بيانات Batch 02
- evidence_status أُعيد اشتقاقه لكل سجل حسب طبيعة المصدر: S001 مستقل، S011 كتالوج مورد unverified، S013 بيانات تطبيق بحدود ادعاء ضيق.
- العائلات بلا مصنّع: 8 (تصحيح من 9)، بمعرّفاتها.
- صفوف المركبات بلا علامة: 0 (تصحيح من 4). إضافة brand_as_read / brand_normalized / brand_check / brand_note / brand_header_page. 11 علامة صُحّحت كتابتها.
- إضافة model_printed / model_source: 0 صف بلا موديل.
- الأكواد المشتقة: 0. إضافة code_origin / derivation_note / verification_status لكل منتج (44 مطبوعًا).
- التعارضات: 4 مسجّلة ومصنَّفة (1 تقني حقيقي، 2 اختلاف تسمية/وصف، 1 تناقض داخل المصدر)، مع موضع كل ادعاء.
- معرّفات الشرائح: قراءة بصرية لـ173 صفحة عند 300dpi. 214/214 حقل مطبوع، 205 معرّف صالح، 9 خلايا متعددة القيم مسجّلة حرفيًا.
- لم يبدأ: النسخة الإنجليزية من الأساسيات، S008-S010، Batch 03.

## Batch 02.2 — تصحيحات ما بعد مراجعة 02.1
- الجلوساري: evidence_status لكل مصطلح حسب مصدره (S001 مستقل، S011 unverified، S012 بيانات تطبيق بحدود ضيق، S001+S011 مصدران). إضافة claim_nature وclaim_scope.
- توحيد المخطط: إعادة hyde_evidence وconflict_note إلى Excel، حذف conflict_detail المكرر، وتوليد كل JSON من المصنف.
- سكربت verify_parity.py ثنائي الاتجاه داخل 08-Quality-Reports. 9 أزواج كلها PASS.
- الأساسيات: نسخة عربية 2 + نسخة إنجليزية، 6 تصحيحات موثقة في جدول داخل الفصل.
- S008: 11 مصطلحًا بست لغات + خريطة رؤوس EH1/EH2. S010: 55 صف أكواد تنشيط/اقتران (غير مكتمل، موثق). S009 لم يعالج.
- Batch 03 لم يبدأ: نسبة العلامة بالتوريث غير موثوقة، والطريقة المعتمدة قراءة تبويب الهامش لكل صفحة.

## Batch 03 — أساس موسوعة المركبات

- أُضيفت ستة ملفات بيانات للمركبات: MANUFACTURERS, MODELS, GENERATIONS, SYSTEM-VARIANTS, OEM-REFERENCES, CONFLICTS، بصيغتي Excel وJSON.
- صُححت علامة 11 سجل شريحة كانت موروثة من ترويسة القسم، مع حفظ القيمة القديمة.
- أُضيف `verify_parity.py` ويغطي الآن 19 زوجًا و4,941 سجلًا، ويكتشف الملفات الناقصة في الاتجاهين.
- أُنشئ `kd-x4-compatibility.json` و`KD-X4-MODULES.xlsx` لسد فجوتين في الاقتران.
- نُقل جدول CR-01 إلى `09-Restricted-Research/` مع README يمنع توسعه أو نشره.
- صُحح عدد صفوف CR-01 في تقرير 02.2: 41 صفًا في نفس الصفحة و14 موروثًا، لا 19.
- أُعيدت كتابة `PROGRESS.md` بمنهجية احتساب صريحة لكل رقم.

## Batch 04 — الأساس التعليمي

- أُضيفت سبعة ملفات تعليمية في `05-Education`: الأقسام، المسارات، الدروس، المصطلحات، الاختبارات، أسئلة الاختبارات، الأسئلة الشائعة، بصيغتي Excel وJSON.
- 48 درسًا بثلاثة مستويات، لكل درس 21 حقلًا ونص عربي وإنجليزي وأهداف تعلم ومصادر وحالة دليل.
- 16 ملف Markdown في `02-Fundamentals`: سبعة موضوعات بعربي وإنجليزي، والمفتاح الذكي والإيموبليزر في ملفين منفصلين.
- `CURRICULUM.md` و`KNOWLEDGE-GAPS.md` جديدان.
- تصحيحات Batch 03 المتبقية دُمجت: 6 نطاقات مقلوبة، 39 تعارضًا مغلقًا، 4 صفحات أنواع مفاتيح أُعيد تصنيفها، حقل انطباق نطاق المشروع.
- سكربت التحقق أُعيدت كتابته: فحص كل سجل، الأنواع، التفرد، العلاقات المرجعية، ومنع المجلد المقيد من الحزم.
- سجل المصادر: عمود `pages_in_educational_content` وS009 بحالة `NOT_AVAILABLE`.

## 2026-12-10 — batch 05 (remotes and RF encyclopedia)

### Added
- `06-Remote-Encyclopedia/` — 12 workbooks with matching JSON in `07-JSON-Exports/`:
  REMOTE-TYPES (7), REMOTE-MANUFACTURERS (2), REMOTE-PRODUCTS (74),
  REMOTE-FREQUENCIES (7), RF-MODULATIONS (9), COMMUNICATION-TECHNOLOGIES (8),
  REMOTE-BATTERY-TYPES (12), REMOTE-PART-REFERENCES (111),
  KEYDIY-REMOTE-FAMILIES (6), KEYDIY-DEVICES (4), REMOTE-DIAGNOSTICS (7),
  REMOTE-GLOSSARY (22).
- `SOURCE-REGISTER.xlsx` — 11 new sources S016–S026 and a new `url` column holding
  the address actually read for each.
- `06-Media/` — 10 original diagrams as SVG and PNG, plus `MEDIA-REGISTER.xlsx`
  (diagram id, linked lesson, usage rights, derivation, source refs, technical status).
- `02-Fundamentals/REMOTE-FUNDAMENTALS-AR.md` and `-EN.md`.
- `06-Remote-Encyclopedia/REMOTE-KNOWLEDGE-GAPS.md`.
- Education: category CAT-08, course CRS-08, lessons LES-049–LES-054, 12 questions.
- Reports: `BATCH-05-EXTRACTION-REPORT.md`, `BATCH-05-QA-REPORT.md`,
  `BATCH-05-SOURCE-RESEARCH-REPORT.md`, `BATCH-04-REMAINING-CORRECTIONS.md`.

### Changed
- `verify_parity.py` — `06-Remote-Encyclopedia` added to the scanned folders, and a new
  `check_remote()` asserts no duplicate product ids, every series resolves to a family,
  every product carries a model code and source refs, button counts are numeric, and
  every row in the type/frequency/battery/diagnostic/glossary tables cites a source.
- `REMOTE-GLOSSARY` gained a `source_refs` column rather than being exempted from the check.
- Lesson depth: the six new lessons average 319 Arabic words against the 78-word average
  of the earlier 48. The older lessons are unchanged and are not claimed as expanded.

### Fixed
- `SOURCE-REGISTER.xlsx` TOTAL row had been overwritten by a new source row; rebuilt with
  formulas over all 26 rows.
- New JSON exports were written with upper-case names, which the parity checker (lower-case
  slugs) could not match. Renamed to the lower-case convention.
- Diagram renderer drew a crossed arrowhead instead of an arrow; fixed and all ten
  diagrams regenerated.
- Overlapping labels found by eye in D05 and D07, and a crowded layout in D08; relaid out.

## Batch 06 — KD-X4 comprehensive guide — 10 December 2026

### Added
- Eleven new tables in `03-KD-X4/` with JSON exports: HARDWARE (14), INTERFACES (15),
  ACCESSORIES (9), SOFTWARE-ECOSYSTEM (4), MENU-TREE (10), DOCUMENTED-FUNCTIONS (14),
  VERSION-HISTORY (6), SAFE-DIAGNOSTICS (7), PUBLIC-MESSAGE-GUIDE (183), FAQ (10), SERVICES (4).
- `KD-X4-DRAFT-GUIDE-AR.md` and `KD-X4-DRAFT-GUIDE-EN.md`, named DRAFT on purpose; section 14 of
  each file states why COMPLETE is not used yet.
- `KD-X4-OWNER-VERIFICATION-CHECKLIST.md`: 10 safe verification items, 10 photographs, and an
  explicit list of what is never requested.
- `KD-X4-KNOWLEDGE-GAPS.md`: 15 classified gaps.
- Six diagrams D11-D16, rendered and inspected before registration.
- Course CRS-09, category CAT-09, lessons LES-055 to LES-060, quiz QZ-09 with 12 questions.
- Six batch reports in `08-Quality-Reports/`.
- Sources S027-S032; the register now holds 32 sources and carries an `evidence_class` column.

### Changed
- `KD-X4-GUIDE-INDEX.md` rewritten: the fourteen guide sections with their real status, plus the
  earlier plan kept as a record with a note on what changed.
- `SOURCE-REGISTER.xlsx` gains `evidence_class`; S027-S032 notes and classes written correctly after
  an initial misplacement into the notes column was found and fixed.

### Fixed
- Column-order mismatch in the JSON exports of KD-X4-ACCESSORIES and KD-X4-INTERFACES; all eleven
  new exports regenerated from their workbook header order.
- D14 box overflowed the canvas and D16 overflowed its height; both re-laid out.
- QZ-09 answers all sat in the first option; options rotated, answers now spread over four positions.
- Four CRS-09 lessons were shorter than the others (478-495 words); each gained a section of likely
  customer questions and now runs 574-892 words.
