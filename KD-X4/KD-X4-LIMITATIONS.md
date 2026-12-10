# KD X4 — Limitations Established From Evidence

Generated 2026-12-10.

## L1 — There is no vehicle master list on the device

The Mobile KD APK contains no make/model catalogue. Remote numbers (`rf*.bin`) are resolved server-side.
Consequence: the device cannot tell you which cars a given remote fits while offline.

Evidence: S013 APK asset tree contains chip payloads, procedure text and OBD assets only.
Status: **manufacturer_documented** (by absence, verified by full asset listing).

## L2 — The rf-to-model mapping is not recoverable locally

4,663 `rf*.bin` files are present in S012. They are encrypted blobs with no readable strings.
Status: **conflicting** only in the sense that earlier hope of a local mapping was disproved; the absence
itself is established.

## L3 — Module presence does not imply full function coverage

A brand having a module does not mean every procedure works on every model year of that brand.
The module carries its own message set; the vehicle-level decision is made by the device at run time.

## L4 — Absence of a module name is not proof of no support

Six brands in the owner's market list have no standalone module: BYD, Chevrolet, Mitsubishi, Peugeot,
Renault, Lada. BYD is demonstrably handled by separate all-keys-lost binaries inside the APK.
Status: **unverified** for the other five.

## L5 — The desktop application's local database was not opened

`core.db3`, `user.db3` and `obd_log.db3` are SQLCipher-encrypted. They were not decrypted, and the
`user.db3` file holds an account token that must not be handled outside the owner's machine.
Status: **deliberate exclusion**, recorded here so no future reader assumes the catalogue was read.

## L6 — Version dates in the module strings are build dates, not release dates

Dates such as 2026-12-07 appear inside the `VERSION` string. They are the most reliable dating evidence
we hold, but they are the vendor's build stamp, not a published release note.
