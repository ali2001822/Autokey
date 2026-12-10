# Radio Frequency Fundamentals

> Original educational content prepared from the project sources. Facts and figures link back to the source register.

## What this chapter covers

- What frequency is
- Units kHz, MHz, GHz
- Radio waves and digital signals
- ASK, FSK and PSK in principle
- Frequency, modulation and protocol
- LF, UHF, BLE, NFC and UWB
- Antennas and signal strength
- Measuring frequency and testing safely

---

## What frequency is

*Objective: Explain frequency and give a numeric example.*

## The definition

Frequency is the number of complete cycles a signal repeats per second. The unit hertz (Hz) means one cycle per second.

## An example

A signal at 433,920,000 hertz repeats 433,920,000 cycles every second. We usually write it as 433.92 MHz.

## Why it matters for a key

A remote and a vehicle must work on the same frequency. If a remote transmits elsewhere, the vehicle receives a signal it does not understand.

## A common mistake

Confusing frequency with channel. Frequency is a physical number; a channel is an administrative arrangement for using it.

> **Safety:** وصفي.

Sources: S002 - evidence status: general_reference

## Units kHz, MHz, GHz

*Objective: Convert between the three units confidently.*

## The ladder

- 1 kHz = 1,000 Hz
- 1 MHz = 1,000,000 Hz
- 1 GHz = 1,000,000,000 Hz

Each step is ×1000.

## Where each is used

- **kHz**: very low bands, such as some proximity systems.
- **MHz**: vehicle remotes, usually.
- **GHz**: systems such as BLE and UWB.

## A common mistake

Reading 315 MHz as 315 kHz. That is a factor of 1000, and you end up looking in the wrong band entirely.

> **Safety:** وصفي.

Sources: S002 - evidence status: general_reference

## Radio waves and digital signals

*Objective: Explain the difference between the carrier and the information.*

## The carrier

A radio wave is an electromagnetic wave travelling through space. When used for communication it is called a carrier, because it carries the information.

## The digital signal

Digital information is a string of bits: zero and one. To travel over radio it must become a change in the carrier. That change is modulation.

## A mental picture

The carrier is like a steady tone. The information is like a hand raising and lowering that tone in a rhythm. The receiver hears the tone and reads the rhythm.

## A practical consequence

A fault in the carrier (a broken antenna) and a fault in the information (wrong data) look the same: no response. Testing separates them.

> **Safety:** وصفي.

Sources: S002 - evidence status: general_reference

## ASK, FSK and PSK in principle

*Objective: Explain each method by what changes in it.*

## The three methods

**ASK**: the carrier's strength changes. A strong signal means one, a weak or absent one means zero. Simple, but sensitive to noise.

**FSK**: the carrier's frequency shifts between two values. Each value carries a bit. More resistant to noise than ASK.

**PSK**: the carrier's phase changes. The information sits in the phase shift, not the strength.

## What matters to a technician

You do not need to compute the modulation, but you do need to know that "no signal" and "a signal that is not understood" are different symptoms. The first is a transmit or receive problem; the second is usually data or protocol.

> **Safety:** وصفي.

Sources: S002 - evidence status: general_reference

## Frequency, modulation and protocol

*Objective: Place any problem at its correct level.*

## The levels

1. **Frequency**: where the signal sits in the spectrum. An error here means the two sides never meet.
2. **Modulation**: how the carrier carries the bits. An error here means a signal exists but is not read.
3. **Protocol**: the rules for ordering and meaning data. An error here means the signal is read but rejected.

## An analogy

Frequency is the language, modulation is the pronunciation, protocol is the rules of the conversation. Someone speaking another language never gets to pronunciation.

## In diagnosis

A new remote does not work: confirm frequency first, then that it transmits, then that the vehicle accepts the signal. That order saves time.

> **Safety:** وصفي.

Sources: S002,S008 - evidence status: general_reference

## LF, UHF, BLE, NFC and UWB

*Objective: Link each technology to its job and rough range.*

## The uses

- **LF**: a short field around the vehicle, used to wake the key and read the transponder. Range is centimetres to a few metres.
- **UHF**: remote commands at a longer distance.
- **BLE**: a link to a phone, for registration and diagnostics through an app.
- **NFC**: very close proximity, such as a card or a phone held against a surface.
- **UWB**: precise distance measurement, used to place the key inside or outside the vehicle.

## Why it matters

A technology with more range is not better. A vehicle wants a short LF field for security, because short range reduces the chance of picking up a signal from far away.

> **Safety:** وصفي.

Sources: S002,S008 - evidence status: general_reference

## Antennas and signal strength

*Objective: Tell a weak battery from a weak antenna.*

## The antenna

An antenna converts current into a wave and back. Its length and shape are tied to the frequency. A broken or crushed antenna changes the result.

## Factors that affect strength

- Distance and metal obstructions.
- The antenna's placement inside the key body.
- A weak battery.
- Interference from a nearby source.

## What a new battery will not fix

If the battery is new and the range is still very short, the problem is the antenna or the receiver, not the power. A new battery here hides the symptom without treating it.

## A safety note

Do not measure transmission with equipment not intended for it, and do not open a customer's key without their agreement.

> **Safety:** لا تفتح مفتاح عميل دون موافقته.

Sources: S002 - evidence status: general_reference

## Measuring frequency and testing safely

*Objective: Choose the right test and protect the equipment.*

## What you can do

- Confirm that a press produces a transmission, with equipment meant for it.
- Read the indicated frequency and compare it with the vehicle's.
- Check the battery voltage under a light load.
- Repeat the test away from interference.

## What not to do

- Connect a meter directly across an antenna terminal without regard to load.
- Transmit repeatedly for long periods; it drains the battery and may disturb nearby devices.
- Modify the key or the vehicle just to reach a result.

## The rule

Every test must be repeatable: the same reading in a different place means the reading is real.

> **Safety:** الفحص الآمن لا يغيّر حالة النظام.

Sources: S002 - evidence status: general_reference

---

## Notice

This chapter is educational and contains no protection-system bypass procedures and no secrets. Facts attributed to project sources are read as stated; what is not stated is not assumed.
