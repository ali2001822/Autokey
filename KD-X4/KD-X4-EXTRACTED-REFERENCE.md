# KD X4 — Extracted Technical Reference

**This is not a usage guide.** It is a record of what was extracted from the
sources, with the evidence status of each claim. The structure of the real guide
is planned separately in `KD-X4-GUIDE-INDEX.md`, and that guide does not exist yet.

Generated 2026-12-10. Everything below is derived from source S012 (the owner's Mobile KD application data),
S013 (the Mobile KD APK) and S014 (KD Tools desktop software). Each claim carries its evidence status.

> **Scope warning.** This document describes what the device on the owner's bench demonstrably contains.
> It does not describe the whole KD X4 product line. A function found in another KeyDIY device is never
> attributed here to the X4.

## 1. What the device data proves

The OBD module directory contains **90 module definitions** covering **50 brands**.
Each module is a pair: a binary payload and a string table that carries a `VERSION` line naming the brand,
the system, the firmware version and a build date.

| Module family | Modules | Reading |
|---|---|---|
| KDX4 | 51 | main OBD programming modules |
| KDBOX_X4 | 16 | VW group, Nissan, Porsche, Dacia |
| KDX3 | 14 | VW 4 / 4.5 / Audi 4, older line |
| MATE1 | 9 | MQB, MLB, meter, Toyota BZ3 |
| UNSPECIFIED | 0 | public-named modules (Chery, GWM, Honda oversea) |

Evidence status: **manufacturer_documented** (the strings ship inside the vendor application).

## 2. Function coverage

Counts are the number of the 90 modules whose string tables reference each function.
Full data: `KD-X4-FUNCTIONS.xlsx`.

| Function | Modules | Evidence |
|---|---|---|
| Add key / spare key | 88 | string table |
| All keys lost | 73 | string table |
| PIN / security code | 81 | string table |
| Read registered key count | 69 | string table |
| EEPROM read / backup | 55 | string table |
| Delete / clear keys | 43 | string table |
| Emergency (simulated) key | 32 | string table |
| Odometer / mileage | 16 | string table |

Evidence status: **provisional_unverified**. These are inferences from the wording of the device's own
message tables, not from a published capability matrix. A module that mentions "all keys lost" in a
warning sentence is not proof that the module performs the procedure. Confirm on a vehicle before
quoting it to a customer.

## 3. Brand coverage

Latest module per brand. Full table with every version: `KD-X4-COMPATIBILITY.xlsx`.

| Brand | Family | Latest version | Build date | Modules | Capabilities flagged |
|---|---|---|---|---|---|
| AUDI 4 | MATE1 | 1.12.00 | 2025-10-13 | 3 | ADD AKL EEPROM ODO PIN |
| AUDI MQB | MATE1 | 1.05.00 | 2025-12-19 | 1 | ADD AKL EEPROM EMERG |
| BAIC | KDX4 | 4.1.2 | 2026-12-02 | 4 | ADD AKL DEL EEPROM KEYCOUNT PIN |
| BMW | KDX4 | 2.10.1 | 2026-04-02 | 2 | ADD DEL EEPROM EMERG ODO PIN |
| BMW BDC02 | KDX4 | 3.1.1 | 2026-12-07 | 3 | ADD AKL EEPROM EMERG ODO PIN |
| CHANA | KDX4 | 1.00.00 | 2026-05-11 | 1 | ADD AKL DEL KEYCOUNT PIN |
| CHERY OVERSEA | KDX3 | 1.00.00 | 2026-12-04 | 2 | ADD AKL DEL KEYCOUNT PIN |
| DACIA | KDBOX_X4 | 1.00.00 | 2025-09-12 | 1 | ADD EEPROM KEYCOUNT PIN |
| FCA | KDX4 | 1.16.00 | 2026-12-03 | 5 | ADD AKL DEL EEPROM EMERG KEYCOUNT PIN |
| FORD CN | KDX4 | 2.14.00 | 2026-12-04 | 1 | ADD AKL DEL EMERG PIN |
| FOUREAR MQB | MATE1 | 1.18.00 | 2025-11-25 | 1 | ADD EEPROM KEYCOUNT ODO PIN |
| GAC | KDX4 | 2.1.1 | 2026-12-07 | 3 | ADD AKL KEYCOUNT PIN |
| GEELY | KDX4 | 4.2.0 | 2026-12-07 | 5 | ADD AKL DEL EEPROM KEYCOUNT PIN |
| GREAT WALL MOTOR | MATE1 | 1.03.00 | 2023-11-22 | 1 | ADD AKL PIN |
| GWM X4 | KDX3 | 1.7 | 2026-05-06 | 3 | ADD AKL DEL EEPROM KEYCOUNT PIN |
| HaiMa | KDX4 | 1.12 | — | 1 | ADD AKL KEYCOUNT PIN |
| HONDA | KDX4 | 1.5.1 | 2026-11-27 | 1 | ADD AKL EEPROM KEYCOUNT PIN |
| HUMMER | KDX4 | 2.03 | 2026-12-07 | 1 | ADD AKL PIN |
| HYKIA | KDX4 | 5.0.0 | 2026-11-27 | 4 | ADD AKL DEL EEPROM KEYCOUNT PIN |
| Ideal | KDX4 | 1.10.00 | 2026-12-03 | 1 | ADD AKL KEYCOUNT PIN |
| ISUZU | KDX4 | 1.02 | — | 1 | ADD AKL DEL KEYCOUNT PIN |
| JAGUAR | KDX3 | 1.00 | 2026-02-04 | 1 | ADD AKL KEYCOUNT PIN |
| JMC | KDX4 | 1.03 | 2026-01-14 | 2 | ADD AKL DEL KEYCOUNT PIN |
| LANDROVER | KDX4 | 1.01 | 2026-03-23 | 1 | ADD AKL EMERG KEYCOUNT PIN |
| MAHINDRA | KDX4 | 1.01 | — | 1 | ADD AKL EMERG KEYCOUNT PIN |
| MAZDA | KDX4 | 2.08.00 | 2026-11-27 | 1 | ADD AKL DEL EMERG PIN |
| METER ALL | MATE1 | 1.48.00 | 2025-09-22 | 1 | ADD EEPROM KEYCOUNT ODO PIN |
| MG | KDX4 | 1.01.00 | 2026-12-03 | 2 | ADD AKL DEL KEYCOUNT PIN |
| MLB SYS | MATE1 | 1.04.03 | 2026-01-14 | 2 | ADD KEYCOUNT |
| MOTOR OUTSEA | KDX4 | 1.00 | 2026-05-11 | 1 | ADD AKL DEL KEYCOUNT PIN |
| MQB | MATE1 | 1.13.00 | 2025-12-17 | 1 | ADD AKL EEPROM EMERG |
| NETA | KDX4 | 2.03.00 | 2026-12-07 | 1 | ADD AKL DEL PIN |
| NISSAN | KDBOX_X4 | 1.53.00 | 2026-04-29 | 3 | ADD AKL DEL EEPROM EMERG KEYCOUNT PIN |
| OVERSEA FORD | KDX4 | 1.00 | 2026-03-25 | 1 | ADD AKL DEL EMERG KEYCOUNT PIN |
| OVERSEA HONDA | KDX3 | 1.00 | 2026-02-26 | 1 | ADD AKL EEPROM KEYCOUNT PIN |
| PORSCHE | KDBOX_X4 | 1.00.00 | 2026-12-03 | 2 | ADD AKL EEPROM KEYCOUNT PIN |
| SSANG | KDX4 | 1.00 | 2026-03-25 | 1 | ADD AKL KEYCOUNT PIN |
| SUZUKI | KDX4 | 1.08 | — | 2 | ADD AKL DEL EMERG KEYCOUNT PIN |
| TATA | KDX4 | 1.01 | — | 1 | ADD AKL DEL EMERG KEYCOUNT |
| Toyota | KDX4 | 1.00 | — | 1 | ADD AKL DEL EEPROM EMERG KEYCOUNT PIN |
| TOYOTA BZ3 | MATE1 | 1.01.00 | 2025-11-10 | 1 | ADD AKL EEPROM EMERG KEYCOUNT PIN |
| Toyota K | KDX4 | 2.1 | 2026-04-08 | 1 | ADD AKL DEL EMERG KEYCOUNT PIN |
| VOLKSWAGEN 4 | KDX3 | 1.17.01 | 2026-06-22 | 3 | ADD AKL EEPROM KEYCOUNT ODO PIN |
| VOLKSWAGEN 4.5 | KDX3 | 1.13.00 | 2025-11-25 | 2 | ADD EEPROM KEYCOUNT ODO PIN |
| VW 3.5 | KDBOX_X4 | 1.02.01 | 2025-03-18 | 3 | ADD AKL EEPROM KEYCOUNT PIN |
| VW AUDI | KDBOX_X4 | 2.00.00 | 2026-12-03 | 1 | ADD AKL EEPROM EMERG ODO PIN |
| VW MLB | KDBOX_X4 | 1.12.00 | 2026-11-03 | 3 | ADD AKL EMERG KEYCOUNT PIN |
| VW MQB | KDBOX_X4 | 1.07.00 | 2026-11-12 | 3 | ADD AKL EEPROM EMERG KEYCOUNT PIN |
| X6 OPEL | KDX4 | 1.04 | — | 1 | ADD AKL KEYCOUNT PIN |
| Xiaopeng | KDX4 | 1.5.0 | 2026-12-03 | 1 | ADD AKL KEYCOUNT |

## 4. Error and status messages

**3,569 distinct English message strings** were extracted from the module string tables.
Full list: `KD-X4-ERRORS.xlsx`.

| Category | Distinct messages |
|---|---|
| Other / general | 1,364 |
| Communication | 845 |
| Programming | 820 |
| Security / PIN | 422 |
| Network / server | 118 |

The fifteen most widely reported messages, with the number of modules that carry them:

| ID | Category | Message | Modules |
|---|---|---|---|
| ERR-0001 | NETWORK_SERVER | `Error in obtaining server key data!` | 32 |
| ERR-0002 | COMMUNICATION | `Communication interrupted, receiving data timeout (%02X%02X%02X%02X)` | 27 |
| ERR-0003 | SECURITY_PIN | `Security key calculation failed` | 23 |
| ERR-0004 | NETWORK_SERVER | `Communication with the server failed, please make sure the network is in good condition before ` | 21 |
| ERR-0005 | COMMUNICATION | `Communication failed!` | 16 |
| ERR-0006 | OTHER | `Operation failed` | 16 |
| ERR-0007 | COMMUNICATION | `Failed to start communication! Please check the following conditions\n1. Whether the ignition s` | 15 |
| ERR-0008 | NETWORK_SERVER | `Failed to communicate with the server, please make sure the network is in good condition before` | 14 |
| ERR-0009 | COMMUNICATION | `Communication failed!\nError code: %s` | 13 |
| ERR-0010 | COMMUNICATION | `Communication failed!\nID: %s` | 13 |
| ERR-0011 | SECURITY_PIN | `Security verification failed` | 13 |
| ERR-0012 | OTHER | `Dealer key generation failed!` | 12 |
| ERR-0013 | NETWORK_SERVER | `Error in obtaining server key data!\nID: %s` | 12 |
| ERR-0014 | PROGRAMMING | `Error al programar la clave(%02X%02X%02X%02X)` | 11 |
| ERR-0015 | PROGRAMMING | `Failed to program key(%02X%02X%02X%02X)` | 11 |

**What these tell a beginner.** Reading is interpretation, not a vendor statement:

- A large share of failures are not about the car at all. *Communication with the server failed* and
  *Error in obtaining server key data* mean the device needed the KeyDIY server and could not reach it.
  No amount of retrying at the car fixes a network problem.
- *Security key calculation failed* and *Security verification failed* mean the device reached the server
  but the calculation was rejected. That usually points at a wrong vehicle selection, a wrong PIN, or a
  module that does not match the model year.
- *Failed to start communication* is the local case: ignition state, cable, or wrong system selected.

## 5. What this document does not cover

Hardware specifications, box contents, accessory list, screen and menu names, pricing, subscription
status and official support statements are **not present in any source we hold**. See
`08-Quality-Reports/KNOWLEDGE-GAPS.md`. They are deliberately absent rather than filled with plausible
guesses.
