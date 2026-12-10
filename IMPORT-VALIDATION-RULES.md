# IMPORT VALIDATION RULES

Each rule is checkable against the package without the research library. A loader should refuse the record, not repair it.

| ID | Rule | Scope | Failure handling |
|---|---|---|---|
| VR-01 | primary key present, non-empty, unique inside its entity | every entity | reject row |
| VR-02 | every declared foreign key resolves inside the package | see IMPORT-FK-CLOSURE.json | reject row |
| VR-03 | `source_ref` matches `S0[0-3][0-9]` and exists in the library register | every entity that has the column | reject row |
| VR-04 | `evidence_status` is one of the six documented values | every entity that has the column | reject row |
| VR-05 | `compatibility_status` is one of the five documented values | compatibility entities | reject row |
| VR-06 | no record carries a publication, approval or completeness marker | every entity | reject row and report |
| VR-07 | Arabic text is present wherever the entity declares an `*_ar` field | education and glossary entities | load with `translation_status = draft` |
| VR-08 | `MEDIA` file exists and its SHA-256 matches the manifest | MEDIA | refuse the whole media step |
| VR-09 | `KD-X4-PUBLIC-MESSAGE-GUIDE` rows must not contain any instruction that unlocks, bypasses or clones a vehicle system | that entity | reject row and escalate |
| VR-10 | `KD-X4-DOCUMENTED-FUNCTIONS` rows must not claim a device behaviour that no source documents | that entity | reject row |
| VR-11 | `TRANSPONDER-*` chip keys resolve through `family_id = 'ID' || chip_id` | aliases, compatibility | reject row |
| VR-12 | `LESSONS.prerequisites` and `COURSES.prerequisites` split into IDs that all exist | education | reject row |
| VR-13 | dates and years are integers inside the project scope or explicitly flagged outside it | vehicle entities | load with the flag kept |
| VR-14 | no price, availability or supplier claim anywhere in the package | every entity | reject row |

## What the loader must not do

- must not translate anything
- must not merge duplicate-looking rows
- must not fill a null from another row
- must not promote `evidence_status`
- must not publish anything
