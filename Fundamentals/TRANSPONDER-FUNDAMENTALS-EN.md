# Transponder Fundamentals

> Original educational content prepared from the project sources. Facts and figures link back to the source register.

## What this chapter covers

- How a transponder works
- Chip types and families
- Active and passive chips
- Data exchange and authentication
- Families, products and identifiers
- Cloning, and when it is not possible
- Recognising and safely testing a chip

---

## How a transponder works

*Objective: Explain where the chip gets power and how it answers.*

## The principle

A transponder holds a small coil and a chip. When a reader emits a field, the coil captures energy, the chip powers itself, and it answers with its identifier.

## The consequence

There is no battery in the chip. That is why a transponder still works when the remote's battery is flat, and why it stops working if the coil is broken.

## A note from the source

The specification book lists the chip identifier and type for each vehicle. That describes what the page says; it is not a confirmation about a procedure or a device.

## A common mistake

Believing the chip "transmits" like a remote. The difference explains why a technician measures the reader field rather than a transmission from the key.

> **Safety:** وصفي.

Sources: S001 - evidence status: source_grounded

## Chip types and families

*Objective: Find a chip type on a specification page and say what the type does not mean.*

## How the source groups them

A page usually states: the chip identifier, a description, and the clone type. These are three different facts.

- **Identifier**: a number or code that marks the family.
- **Description**: such as "small glass chip".
- **Clone type**: what the source states about copying.

## What the type does not mean

The same identifier in two vehicles does not mean every procedure fits both. The type describes the chip, not the vehicle and not the device.

## In practice

When you find one identifier across two vehicles, record the observation, but do not turn it into a promise to a customer.

> **Safety:** لا تحوّل التصنيف إلى وعد توافق.

Sources: S001 - evidence status: source_grounded

## Active and passive chips

*Objective: Classify a chip as active or passive from its description.*

## The difference

**Passive**: takes its energy from the reader's field. No battery. Common examples: small glass chips.

**Active**: carries its own power source, so it transmits further. Examples: transmit systems built into some keys.

## What it means for testing

A passive chip can only be tested in the presence of a reader field. An active one may be tested by observing its transmission.

## A note

The source may not use the words active or passive explicitly. Use what the page states, and do not complete it from general knowledge without recording that you did.

> **Safety:** الفحص لا يغيّر حالة النظام.

Sources: S001,S002 - evidence status: mixed

## Data exchange and authentication

*Objective: Explain the difference between reading an identifier and accepting an identity.*

## Two levels

**Reading**: the reader obtains a value from the chip.

**Authentication**: the unit verifies that this value is acceptable, sometimes through an exchange that never exposes the secret.

## Why the difference matters

A chip carrying the same identifier may be read successfully and still rejected, because authentication depends on more than one value.

## The limit of this lesson

This lesson is descriptive. It contains no protection secrets, no bypass methods, and it neither extracts cryptographic keys nor modifies security-system memory.

## In practice

If the identifier is read and rejected, the problem sits at the authentication level, not at reading. That directs the test instead of guessing.

> **Safety:** لا أسرار ولا تجاوز. وصفي بالكامل.

Sources: S001 - evidence status: general_reference

## Families, products and identifiers

*Objective: Separate the three layers when searching.*

## The layers

1. **Family**: a technical grouping of chips that share a principle.
2. **Product**: a commercial name that appears in a supplier catalogue.
3. **Identifier**: the value printed on the vehicle's page.

## The evidence rule

A supplier catalogue is not a chip manufacturer's document. A product appearing in a catalogue does not mean a particular device performs a function on a particular vehicle.

## In practice

When searching, start from the printed identifier, then look up the family, then the product. The reverse order mixes marketing with technical fact.

> **Safety:** لا تستنتج توافق جهاز من كتالوج مورد.

Sources: S001,S011 - evidence status: source_grounded

## Cloning, and when it is not possible

*Objective: Read the clone type from the page and name the prohibited cases.*

## What the page states

Each chip has a stated clone type, sometimes with explicit limits such as "proximity functions cannot be cloned" or "cannot be cloned at this time".

## How to handle it

- Record the wording as it stands.
- Do not generalise to another chip.
- Do not assume success on one vehicle predicts success on another.

## The limit of this lesson

This lesson explains no cloning procedure and contains no execution steps. Its job is to make the technician read the limit before promising a customer anything.

## In practice

If the source says cloning is not possible, the professional answer is to pass that limit to the customer, not to try undocumented routes.

> **Safety:** لا إجراءات نسخ في المحتوى التعليمي.

Sources: S001 - evidence status: source_grounded

## Recognising and safely testing a chip

*Objective: Choose a test that consumes no attempts and changes no registrations.*

## Test steps

1. Confirm the key type and where the chip sits.
2. Read the identifier if the equipment displays it.
3. Compare it with the source page.
4. Confirm the reader field around the ignition.
5. Record the result before any state-changing action.

## What to avoid

- Repeated attempts on a unit that may limit them.
- Mixing a test with a registration in one session without recording what happened.
- Relying on a single symptom.

## The rule

A good test leaves the vehicle exactly as it was.

> **Safety:** الفحص لا يغيّر الحالة ولا يستهلك محاولات.

Sources: S001,S008 - evidence status: source_grounded

---

## Notice

This chapter is educational and contains no protection-system bypass procedures and no secrets. Facts attributed to project sources are read as stated; what is not stated is not assumed.
