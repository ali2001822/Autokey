# IMPORT ENTITY RELATIONSHIPS

Every relation below is a foreign key inside the package. The package-level closure check is `IMPORT-FK-CLOSURE.json`: 14 checked relations, 0 dangling.

## Declared relations

| Child entity | Column | Parent entity | Parent column | Child rows | Dangling |
|---|---|---|---|---|---|
| `LESSONS` | `course_id` | `COURSES` | `course_id` | 34 | 0 |
| `LESSONS` | `category_id` | `EDUCATIONAL-CATEGORIES` | `category_id` | 34 | 0 |
| `QUIZZES` | `course_id` | `COURSES` | `course_id` | 5 | 0 |
| `QUIZ-QUESTIONS` | `quiz_id` | `QUIZZES` | `quiz_id` | 33 | 0 |
| `QUIZ-QUESTIONS` | `lesson_id` | `LESSONS` | `lesson_id` | 33 | 0 |
| `QUIZ-QUESTIONS` | `course_id` | `COURSES` | `course_id` | 33 | 0 |
| `COURSES` | `category_id` | `EDUCATIONAL-CATEGORIES` | `category_id` | 9 | 0 |
| `FAQ` | `category_id` | `EDUCATIONAL-CATEGORIES` | `category_id` | 8 | 0 |
| `TRANSPONDER-ALIASES` | `family_id` | `TRANSPONDER-FAMILIES` | `chip_id` | 5 | 0 |
| `TRANSPONDER-COMPATIBILITY` | `family_id` | `TRANSPONDER-FAMILIES` | `chip_id` | 5 | 0 |
| `VEHICLE-MODELS` | `manufacturer_id` | `VEHICLE-MANUFACTURERS` | `manufacturer_id` | 189 | 0 |
| `VEHICLE-SYSTEM-VARIANTS` | `record_id` | `VEHICLE-MODELS` | `record_id` | 189 | 0 |
| `VEHICLE-OEM-REFERENCES` | `record_id` | `VEHICLE-MODELS` | `record_id` | 23 | 0 |
| `KD-X4-MENU-TREE` | `parent_menu_id` | `KD-X4-MENU-TREE` | `menu_id` | 9 | 0 |

## Join rule the dev team must implement: transponder family keys

Two transponder entities do not carry the surrogate family key. `TRANSPONDER-ALIASES.family_id` and `TRANSPONDER-COMPATIBILITY.family_id` hold the industry chip-family code with an `ID` prefix (`ID46`, `ID4D`, `ID8A`, `ID44`, `ID48`), while `TRANSPONDER-FAMILIES` is keyed `TF-01`-`TF-28` with the bare chip code in `chip_id` (`46`, `4D`, `8A`, ...).

The package resolves them with the deterministic rule **`family_id = 'ID' || TRANSPONDER-FAMILIES.chip_id`**. This is a normalisation, not a guess: the chip code is the value the sources print. The dev team should either implement the rule or add an explicit mapping column. It must not be resolved by fuzzy matching on `hyde_name`.

Two aliases in the full library (`IDH128`, `IDXT`) have no family row at all; they are recorded as a knowledge gap, not as an exception in this package, and neither is in the candidate subset.

## Hierarchies without a declared foreign key

| Hierarchy | How it is linked | Note |
|---|---|---|
| `VEHICLE-MANUFACTURERS` → `VEHICLE-MODELS` | `manufacturer_id` | declared |
| `VEHICLE-MODELS` → `VEHICLE-GENERATIONS` | `record_id` (model record) | declared |
| `LESSONS.prerequisites` | comma-separated lesson IDs in one cell | a list inside a column, not a join table; the dev team must normalise it |
| `COURSES.prerequisites` | same pattern | same handling |
| `KD-X4-MENU-TREE` | `parent_menu_id` self-reference | root rows carry `null` |
| `TRANSPONDER-VEHICLE-CHIPS` → `TRANSPONDER-FAMILIES` | chip wording only | 173 of 214 pages lost the chip ID to OCR; the link stays unresolved by design |
| `MEDIA` → `LESSONS` | `linked_lesson` | declared for the 16 diagrams |
