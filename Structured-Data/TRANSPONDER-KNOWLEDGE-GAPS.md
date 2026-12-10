# TRANSPONDER KNOWLEDGE GAPS - batch 02

What this batch could not establish, and why. Nothing here was filled with a
plausible value.

## G-T1. No official vehicle-to-chip list

S001 gives per-vehicle chip information for the models it covers (1995-2013, 41
brands, mostly US and EU). There is no master list that maps every vehicle to its
chip family, and no source in the library covers the Egyptian market directly.

**Effect:** TRANSPONDER-VEHICLE-CHIPS has 214 rows from S001. It is a record of what
one book states, not a coverage map.

## G-T2. Chip ID lost to OCR on 173 of 214 pages

S001 is a scanned book. The chip description survived on 214 pages, but the bracketed
chip ID survived on only 41. The description is recorded as printed and the ID column
is left blank rather than inferred from the description.

**Effect:** a page reading "Philips Crypto Transponder Chip" with no recovered ID is
not assigned to ID46 on the strength of the wording alone.

## G-T3. Manufacturer is not stated for most families

Only the families S011 names explicitly carry a manufacturer (Philips/NXP, Megamos,
Texas Instruments, Atmel, Xhorse). Families such as CN1-CN5, LKP02-LKP04, TRPWS21,
H 128-bit, PCF7937EA and PCF7935AS have no manufacturer stated in any source.

**Effect:** the manufacturer column is blank for those rows, not guessed.

## G-T4. ID13 is described two different ways

- S001 calls [13] a Common Read and Write Chip.
- S011 pairs Megamos 13 with ID13.

Both are recorded. The conflict is not resolved and no third source exists in the
library to settle it.

## G-T5. Two catalogue pages disagree on three products

- GS-TC-010: page 2 prints XT27A66, page 3 prints XT27A.
- GS-TC-025: page 2 prints TRPWS21 for TOYOTA H, page 3 prints TRPWS21 for TOYOTA.
- GS-TC-035: page 2 prints TRPWS21, page 3 prints H Chip.

Recorded per page in conflict_note. Not reconciled.

## G-T6. GS-TC-033 is missing from the catalogue

The sequence runs 032 then 034. The code is either withdrawn or never issued. No
source explains it.

## G-T7. Device-side chip support is unverified

The Mobile KD app carries chip tables for 46, 4D, 48 and 8A plus a 7935 payload
directory. That proves the tables exist in the app. It does not prove the KD-X4
writes or reads those chips successfully.

**Effect:** every row in TRANSPONDER-COMPATIBILITY carries
compatibility_status = provisional_unverified.

## G-T8. Chip payload files were not extracted

The per-type chip JSON files contain chip data payloads. They were deliberately not
extracted, in line with the data-protection rule. Only the catalogue metadata
(id, name, type, file reference, update time) was read.

## G-T9. No price or supplier data

No source in the library gives a price or a supplier for any chip. TRANSPONDER-PRODUCTS
therefore carries no price column.

## G-T10. S008, S009 and S010 remain unextracted

The three remaining PDFs are still queued. S008 (213 pages, six languages) is the most
useful for the glossary and is the next transponder-adjacent extraction.
