# Remote Controls and RF Fundamentals

A teaching reference built on the sources registered in SOURCE-REGISTER, written for the workshop and the junior engineer. Plain language, with every claim traceable to a source ID.

## 1. A remote is not one type

A remote is a short-range radio transmitter that carries an identity and sends a command. Beside it, the same key body can hold a mechanical blade, a transponder and a proximity circuit. The types you meet:

1. Original dealer remote, carrying the maker part number.
2. Aftermarket remote, made by a third party and sold under its brand.
3. Universal remote, configured by a programming device for many vehicles.
4. Remote head key, blade and electronics in one body.
5. Flip key, with a spring-folding blade.
6. Smart remote, carrying proximity.
7. Proximity key, detected by the vehicle through a low frequency field.

The most useful distinction: **a remote transmits on the user's command, a smart key is detected without one**. That decides which fault you check first.

## 2. Two links inside one key

| Link | Frequency | Driven by | Approximate range | Job |
|---|---|---|---|---|
| Low frequency (LF) | around 125 kHz, 125-135 in one measurement study | the vehicle, through its antenna | about one metre | wakes the key and locates it |
| Ultra high frequency (UHF) | 315, 433.92 or 868 MHz | the user, by button | up to about 100 m on an active remote | carries the command and identity |

The LF link creates a local field, and the vehicle compares field strength across antennas to decide whether the key is inside or outside the cabin. The UHF link carries the command further.

## 3. Bands and regulatory limits

- Europe: 433.05 to 434.79 MHz is used for remote keyless entry, with an occupied bandwidth limit of 25 kHz.
- North America: 315 MHz is the common remote band.
- 868 MHz is used in Europe on some systems.
- 433.92 MHz is the commonly quoted centre of the 433 band.

These figures come from manufacturer and regulatory documentation, not from sales pages. A frequency printed on a product page is **the seller's statement**, not a measurement.

## 4. Modulation and codes are separate things

**Modulation** is how bits are placed on the carrier:

- ASK switches amplitude; OOK is the fully on and fully off case.
- FSK shifts frequency between two values and resists amplitude noise better; BFSK uses two frequencies.
- PSK shifts phase and appears in some links.
- On the LF link, BPLM and QPLM are pulse-length coding schemes used by some passive entry systems.

Remote payload rates are typically 4 to 20 kb/s.

**The code** is what those bits carry. A fixed code repeats itself on every press. A rolling code derives a new code from a counter, so a captured code is not reused.

The common error is calling FSK "encrypted". Modulation makes bits readable; the code makes them acceptable. Either failing gives the same symptom: no response.

## 5. Batteries: the number is the size

A CR coin cell is lithium manganese dioxide at 3.0 V nominal. In the four digit number the first two are diameter in millimetres and the last two thickness in tenths of a millimetre.

| Type | Diameter x height (mm) | Approximate capacity |
|---|---|---|
| CR2032 | 20.0 x 3.2 | 220-240 mAh |
| CR2025 | 20.0 x 2.5 | 165 |
| CR2016 | 20.0 x 1.6 | 90 |
| CR1632 | 16.0 x 3.2 | 130-140 |
| CR1620 | 16.0 x 2.0 | 75-80 |
| CR1616 | 16.0 x 1.6 | 55 |
| CR1220 | 12.5 x 2.0 | 35-40 |
| CR1216 | 12.5 x 1.6 | 25 |
| CR2450 | 24.5 x 5.0 | 610-620 |
| CR2430 | 24.5 x 3.0 | 270-290 |

CR2025 and CR2032 share a diameter and differ in height, so interchanging them is mechanically possible and electrically wrong: the thinner cell shifts in the holder and loses contact intermittently.

## 6. The keyless entry and start sequence

1. The vehicle drives its LF antennas.
2. The key picks up the field and answers.
3. The vehicle compares field strength to place the key inside or outside the cabin.
4. The key answers on UHF and the unit validates the identity.
5. Outside and close allows entry; inside allows starting after a further check.

Each step depends on the one before it, so the symptom names the first step that failed. An emergency start route on some vehicles is a diagnostic clue that the proximity path failed, not the chip.

## 7. A safe check order for a remote fault

1. Measure the cell **under load**, not open circuit.
2. Check contact, orientation and thickness.
3. Clean the contacts and inspect the spring or metal tab.
4. Test a known-good reference remote on the same vehicle in the same place.
5. If the vehicle responds, the fault is in the remote; if not, it is on the vehicle side.
6. If doubt remains, read LF antenna or body unit faults with a diagnostic device.

Replacement is not a check step. Whoever starts with replacement pays more and learns less.

## 8. KEYDIY families as documented by distributors

- **B**: universal remotes without an integrated transponder.
- **NB**: universal remotes with an integrated super transponder.
- **ZB**: smart remotes for keyless entry and push start vehicles.
- **FGB**: remote boards supplied with a shell.
- **MLB**: MLB-style smart key boards, with 434 MHz stated on some product pages.
- **TB / TDB**: a line the distributor describes as ergonomic and versatile, with limited documentation.

Stated frequencies: 433 and 868 MHz for the B and NB lines, 434 MHz on MLB and FGB57. Button counts come from the published model names, for example NB11-3 is three buttons and NB08-4 is 3+1.

**Method warning:** a model code is not a vehicle fitment. Fitment comes from the device database and is checked per model. Product pages do not publish battery types, so the battery column is left empty rather than guessed.

## 9. Limits of this batch

- 74 products documented from distributor pages, with no published battery type.
- Everything on frequency and modulation comes from manufacturer documents and academic measurement, not from bench measurement here.
- KEYDIY data comes from distributor documentation, not a manufacturer datasheet.
- No bypass or decryption procedure exists in this batch, and none will be added.

## References

S001, S002, S004, S011, S016, S017, S018, S019, S020, S021, S022, S023, S024, S025, S026. Full source detail in `01-Sources/SOURCE-REGISTER.xlsx`.
