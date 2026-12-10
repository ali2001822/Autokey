# KD-X4 Guide (Draft)

> **Document status: DRAFT-GUIDE, not COMPLETE-GUIDE.**  
> No practical test was run on a real device while this guide was written, and the device UI was never opened for screenshots.  
> Sections built on the official manufacturer document are complete. Sections that need practical verification by the owner are marked as such.

**Prepared:** 10 December 2026 · **Device:** KEYDIY KD-X4 · **Primary source language:** English (manufacturer manual)

---
## 1. The fourteen sections

| # | Section | File | Status | Needs owner verification |
|---|---|---|---|---|
| 1 | Hardware and specifications | KD-X4-HARDWARE.xlsx | complete from the manufacturer manual | no |
| 2 | Ports and buttons | KD-X4-INTERFACES.xlsx | complete from the manufacturer manual | no |
| 3 | Accessories and box contents | KD-X4-ACCESSORIES.xlsx | complete from the manufacturer manual | no |
| 4 | Software ecosystem | KD-X4-SOFTWARE-ECOSYSTEM.xlsx | partial (search excerpts only) | yes |
| 5 | Menu tree | KD-X4-MENU-TREE.xlsx | **incomplete**: no real UI images | yes, essential |
| 6 | Documented functions | KD-X4-DOCUMENTED-FUNCTIONS.xlsx | documented, not practically verified | yes |
| 7 | Version history | KD-X4-VERSION-HISTORY.xlsx | partial: one documented version | yes |
| 8 | Safe diagnostics | KD-X4-SAFE-DIAGNOSTICS.xlsx | built on the manual only | yes |
| 9 | Public message guide | KD-X4-PUBLIC-MESSAGE-GUIDE.xlsx | 183 of 3,569, no cause claimed | no |
| 10 | Services | KD-X4-SERVICES.xlsx | partial | yes |
| 11 | FAQ | KD-X4-FAQ.xlsx | draft for review | no |
| 12 | Learning path | 05-Education/ | new units at the Batch 05 depth | no |
| 13 | Owner checklist | KD-X4-OWNER-VERIFICATION-CHECKLIST.md | ready to use | it is the checklist |
| 14 | Knowledge gaps | KD-X4-KNOWLEDGE-GAPS.md | scoped and classified | no |

---
## 2. What the KD-X4 is, and what the source does not say

The KD-X4 is a key and remote programming device made by **SHENZHEN YICHE TECHNOLOGY CO., LTD**. Its official manual shows a handheld device with a 1.8-inch colour screen, a 3.7 V 3500 mAh internal battery, Bluetooth to the phone application and USB 2.0 Type B to a PC.

**What the manual states:** physical specifications, box contents, what each port and button does, the list of thirteen functions, and the warranty limits.

**What the manual does not state:** the order of the on-device menus, the name of each screen step by step, or any photographed procedure. The menu section of this guide therefore contains no guesswork. It contains only what is written in a source that was actually read, and everything else is recorded as a gap for the owner.

**What was not tested:** the device was not connected to any phone, vehicle or PC while this guide was written; no update was attempted; no programming operation was performed. Every statement here describes what the sources say, not what was executed.

---
## 3. Documented specifications
| Item | Value |
|---|---|
| official product name | KD-X4 |
| manufacturer | SHENZHEN YICHE TECHNOLOGY CO., LTD |
| device category | professional locksmith key and remote programming device |
| battery capacity | 3.7 V 3500 mAh |
| input power | 12 V / 24 V / 5 V 1 A |
| size | 200 x 120 x 40 mm |
| display | 1.8 inch colour screen |
| connectivity | BLE and USB 2.0 (Type B) |
| working temperature | -30 to 50 C |
| storage temperature | -40 to 60 C |
| warranty | one year from the activation date |
| weight |  |
| release date |  |
| hardware variants |  |

---
## 4. The fifteen interfaces and buttons
| # | Item | Documented function |
|---|---|---|
| IF-01 | power on/off button | hold for 2 seconds to switch on or off |
| IF-02 | chip recognition button | short press enters chip detection; long press opens the function switching menu |
| IF-03 | remote copy button | long press enters normal copy; long press again opens the switching menu with normal copy, special copy and remote data comparison |
| IF-04 | frequency detection button | long press enters detection within 1 GHz; the switching menu adds 2.4 GHz and battery voltage or leakage detection |
| IF-05 | key induction coil and immo chip placement hole | identifies and copies immobiliser chips and supports wireless generation of KD remotes |
| IF-06 | frequency detection area | place the key here and press a remote button to read the transmit frequency |
| IF-07 | power indicator light | flashes when on, steady yellow while charging, steady green when full |
| IF-08 | display screen | shows device information and key information |
| IF-09 | USB interface | charging and wired connection to a phone or PC |
| IF-10 | programmer interface | reads Volkswagen MQB or Audi dashboard and BCM data, and reads and writes EEPROM data on various eight-pin chips |
| IF-11 | wired programming interface | KD wired remote generation, unlocking with original keys, remote battery voltage and leakage detection |
| IF-12 | collecting antenna | collects ignition data, tests ignition coils and supports chip simulation |
| IF-13 | external acquisition antenna interface | the same collecting functions through an external antenna |
| IF-14 | Toyota adapter cable interface | Toyota and Lexus smart key all-keys-lost cable interface |
| IF-15 | OBD main cable interface | connects the external OBD cable to the car and the Mobile KD app for programming functions |

---
## 5. Box contents
| # | Item | Quantity |
|---|---|---|
| AC-01 | KD-X4 device | 1 unit |
| AC-02 | USB cable | 1 piece |
| AC-03 | OBD main cable | 1 piece |
| AC-04 | Toyota adapter cable | 1 piece |
| AC-05 | programmer adapter board | 1 piece |
| AC-06 | programmer wiring cable | 1 piece |
| AC-07 | remote control burning cable | 1 piece |
| AC-08 | key unlocking cable | 1 piece |
| AC-09 | external acquisition antenna | 1 piece |

**Note:** the box list is documented in the manual, but what a specific distributor ships can differ. Do not treat this list as proof of what is in your own box.

---
## 6. The thirteen documented functions

### FN-01 · remote generation

the manual states support for 5600+ remote control programs

- **Source:** S027 · **Practical verification:** not_tested

### FN-02 · remote copying

the manual states remote copying for 50+ car models

- **Source:** S027 · **Practical verification:** not_tested

### FN-03 · key simulation

remote control simulation and smart key simulation

- **Source:** S027 · **Practical verification:** not_tested

### FN-04 · frequency detection

315M, 433M, 467M, 868M, 902M and 2.4G

- **Internet:** key in the detection area
- **Source:** S027 · **Practical verification:** not_tested

### FN-05 · immobiliser chip recognition and copy

MLB, 5C, 46, 47, 48, MOB48, 4D, 4C, 8A, 6A, 4A, BE, 8C, 13, 11, 12, 7935xx, 49, 33/40-44, AUDI5, ID and IC cards

- **Source:** S027 · **Practical verification:** not_tested

### FN-06 · specialised chip generation

Toyota G, NB multifunctional, 33/40-44, 48, 4D/4C, Toyota 8A/H and 46

- **Source:** S027 · **Practical verification:** not_tested

### FN-07 · chip data acquisition

device antenna, external antenna and built-in enhancer; the manual names 46, BYD all keys lost, 48 and OBD 48

- **Source:** S027 · **Practical verification:** not_tested

### FN-08 · key unlocking

the manual states unlocking with 36 different brand keys

- **Accessory requirement:** unlocking cable
- **Source:** S027 · **Practical verification:** not_tested

### FN-09 · battery voltage detection

3 V remote key battery voltage detection

- **Accessory requirement:** wired programming interface
- **Source:** S027 · **Practical verification:** not_tested

### FN-10 · key leakage detection

3 V remote control key leakage detection

- **Accessory requirement:** wired programming interface
- **Source:** S027 · **Practical verification:** not_tested

### FN-11 · second-hand remote programming without unlocking

Toyota and Lexus 8A-AA, BA and 4A used key programming without unlocking

- **Source:** S027 · **Practical verification:** not_tested

### FN-12 · immobiliser programming

the manual states immobiliser programming for 51 brands, with more models continuously updated

- **Accessory requirement:** OBD main cable
- **Source:** S027 · **Practical verification:** not_tested

### FN-13 · programmer function

Volkswagen and Audi MQB programmer to read immobiliser data

- **Accessory requirement:** programmer adapter board and wiring cable
- **Source:** S027 · **Practical verification:** not_tested

### FN-14 · online upgrading

listed as a device function in the manual

- **Internet:** internet
- **Source:** S027 · **Practical verification:** not_tested

---
## 7. Menu tree: documented versus gap
| # | Item | Parent | Status |
|---|---|---|---|
| MN-01 | idle screen | root | documented |
| MN-02 | chip detection | MN-01 | documented |
| MN-03 | function switching menu (chip button) | MN-02 | documented |
| MN-04 | ignition coil detection | MN-03 | needs_owner_verification |
| MN-05 | system settings | MN-03 | needs_owner_verification |
| MN-06 | normal copy | MN-01 | documented |
| MN-07 | copy switching menu | MN-06 | documented |
| MN-08 | frequency detection within 1 GHz | MN-01 | documented |
| MN-09 | frequency detection switching menu | MN-08 | documented |
| MN-10 | screens below the top level | root | needs_owner_verification |

**Rule applied:** menu order is never inferred from message tables or from module names. Nothing appears here that is not written in a source that was read.

---
## 8. Software ecosystem: four separate things
| # | Name | Kind | Platform | Needs internet |
|---|---|---|---|---|
| SW-01 | KD-X4 device firmware | device_firmware | the device itself | for online upgrading only |
| SW-02 | KD TOOLS | pc_software | Windows | not documented |
| SW-03 | Mobile KD | mobile_app | Android and iOS | not documented |
| SW-04 | account and in-app purchases | service_account | Mobile KD | yes for account features |

**Important:** these are four different things and must not be conflated. Support for a device inside an application does not prove support on the device itself, or the reverse. Any document written for the KD-X2, KD-X3 or KD MAX does not transfer to the X4 by default.

---
## 9. Public message guide

Of 3,569 strings in the application message table, 1,126 were classified as publishable candidates and 183 were published in this batch across the priority categories.

**Three governing rules:**
1. **No invented cause.** `documented_cause` is `not_documented` on every row, because the sources read do not explain why any message appears. The explanation describes what the message says, not why it happened.
2. **Security-sensitive messages are excluded entirely:** security keys, passwords, tokens, activation, key account, immobiliser data. 348 strings were excluded on that basis.
3. **A string existing in the application is not proof that the error occurred.** It is a string in a table, and it may or may not appear on the X4 specifically.

---
## 10. Safe diagnostics

### SD-01 · device does not switch on

**Safe check:** hold the power button for 2 seconds and watch the indicator

**Caution:** if the indicator does not flash, charge before anything else

### SD-02 · charging state unclear

**Safe check:** steady yellow means charging, steady green means full

**Caution:** use only a charger matching 12V/24V/5V 1A

### SD-03 · remote battery health

**Safe check:** battery voltage detection for a 3 V remote key

**Caution:** a cell measured under load tells more than an open circuit reading

### SD-04 · suspected key battery drain

**Safe check:** leakage detection for a 3 V remote key

**Caution:** needs the wired programming interface

### SD-05 · no frequency reading

**Safe check:** place the key in the detection area and press a remote button

**Caution:** confirm the button transmits with a known-good remote of the same type

### SD-06 · phone or PC does not see the device

**Safe check:** try the USB cable first, then BLE

**Caution:** USB is used for charging and for wired connection

### SD-07 · vehicle communication over OBD

**Safe check:** connect the OBD main cable and open the Mobile KD programming function

**Caution:** the manual states this route while the app listing does not name KD-X4, so confirm the app shows the device

---
## 11. Services

- **online upgrading** (SV-01): documented as a device function — internet: internet
- **server-side key data** (SV-02): implied by an app message about obtaining server key data; no official service description was read — internet: internet
- **account and in-app purchase** (SV-03): the store listing shows in-app purchases — internet: internet
- **offline functions** (SV-04): the manual describes standalone operation and does not list which functions need internet — internet: none

---
## 12. Learning path

New units were added to `05-Education/` at the same depth as the Batch 05 lessons: one beginner unit, one intermediate unit and one advanced unit, each with a short test. Suggested order: sections 3-5 (the device as hardware), then 6 (functions), then 8 (software), then 10 (safe diagnostics), then 9 (messages) as a reference rather than a read-through.

---
## 13. Owner checklist

See `KD-X4-OWNER-VERIFICATION-CHECKLIST.md`. It contains only what can be verified safely on your own device, with the list of photos needed. It never asks for a password, account data, access code or vehicle security data, and never asks for a write, programming, module-modification or firmware-update operation.

---
## 14. Why DRAFT and not COMPLETE

Three concrete reasons:
1. **The menu tree has no real UI images.** Ten items are documented in text and the rest of the tree is unknown. An essential section is incomplete.
2. **No function has been practically verified.** The manual lists thirteen functions and none was tested. "Written in the manual" and "works on my device" are different claims in a guide meant for real work.
3. **The software ecosystem rests on search excerpts, not fully read pages,** apart from the manufacturer manual itself. Three of six sources were not opened.

This file is therefore a DRAFT-GUIDE. When the gaps in `KD-X4-KNOWLEDGE-GAPS.md` close, the COMPLETE-GUIDE name becomes justified.

---
## 15. Sources
| ID | Source | Type | Used for |
|---|---|---|---|
| S027 | KEYDIY KD-X4 official user manual (English, 13 pages) | manufacturer_manual | Primary source for hardware, package list, interfaces, the 13 functions and the warranty terms. |
| S028 | KEYDIY official download portal (dlen.keydiy.com) | manufacturer_web | Used only for the KD TOOLS device list and operating systems. |
| S029 | KEYDIY Chinese download portal (dlcn.keydiy.com) | manufacturer_web | Corroborates the operating system range. |
| S030 | Mobile KD app listing, Google Play, developer KEYDIY co., Ltd | app_store_listing | The listing does not name KD-X4 while the manual says to connect the Mobile KD app. Both recorded, unresolved. |
| S031 | KEYDIY EU store KD-X4 product page | distributor_product_page | Used only as corroboration of figures already taken from the manual. |
| S032 | KEYDIY Shop download page | distributor_web | The only version number seen anywhere in this batch. |
