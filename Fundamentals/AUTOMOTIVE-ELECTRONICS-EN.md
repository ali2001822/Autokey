# Automotive Electronics

> Original educational content prepared from the project sources. Facts and figures link back to the source register.

## What this chapter covers

- Control units ECU, BCM, BSI, UCH
- Memory, processor and control unit
- Power and ground
- Safe electronic diagnosis concepts
- When specialist service is needed
- A fault versus a design limit

---

## Control units ECU, BCM, BSI, UCH

*Objective: Explain each unit’s job and tell a name from a function.*

## The names

- **ECU**: engine control unit. Manages running and emissions.
- **BCM**: body control module. Manages locks, lighting and wipers.
- **BSI**: body systems interface, a name used in particular families.
- **UCH**: passenger compartment control unit, another name in other families.

## An important note

The names are not globally standard. The same function may carry a different name between makers. Search for the function, not the name.

## In practice

When reading a source page, tie the name to a stated function. Do not assume BSI means the same thing across all vehicles.

> **Safety:** وصفي.

Sources: S008 - evidence status: general_reference

## Memory, processor and control unit

*Objective: Separate storage, execution and the whole function.*

## The differences

**Memory** stores. **The processor** executes. **A control unit** combines processor, memory and inputs and outputs to perform a function in the vehicle.

## Memory types

- **EEPROM**: keeps data without power, and can be rewritten electrically.
- **Flash**: holds programs and tables.
- **RAM**: loses its content when power is removed.

## Why it matters

"The unit is dead" may mean a failed processor, damaged memory, or a missing supply. Each has a different test, and mixing them wastes time.

> **Safety:** وصفي.

Sources: S008 - evidence status: general_reference

## Power and ground

*Objective: Test power and ground before condemning a unit.*

## The rule

Before you call a unit failed, confirm that power arrives and that ground is sound.

## What to check

- Battery voltage under a light load.
- Voltage present at the unit's supply terminal.
- Voltage drop while cranking or operating.
- Ground resistance.

## Symptoms that mislead

A unit that works sometimes and then stops is usually a connection or ground, not the unit. A unit that never works with good supply is a unit or programming possibility.

## A warning

Do not disconnect terminals or bridge wires to experiment. Measure only.

> **Safety:** لا تجسير ولا فصل عشوائي.

Sources: S008 - evidence status: general_reference

## Safe electronic diagnosis concepts

*Objective: Define the boundary of your work before you start.*

## Safe diagnosis

It is reading state and understanding it without changing it, and without reaching security data or modifying security-system memory.

## What it includes

- Reading fault codes and understanding their meaning.
- Measuring supply and communication.
- Comparing behaviour with a trustworthy source.

## What it excludes

- Board repair and soldering.
- Extracting security data.
- Modifying security-system memory.

## Why the boundary matters

Working beyond it can erase keys or disable a unit, and the cost lands on the customer and on your reputation.

> **Safety:** هذا الدرس يعرّف الحدود ولا يعلّم تجاوزها.

Sources: S008 - evidence status: general_reference

## When specialist service is needed

*Objective: Know when to stop.*

## Stop signs

- All working keys lost.
- A unit refuses a legitimate operation with sound supply and communication.
- Several symptoms across different units at once.
- Contradictory readings that do not repeat.

## What to do

Record what you tested and what it showed, and pass the case to a qualified party with that description. A precise description saves time and mistakes.

## What not to do

Do not try undocumented routes, and do not promise a customer an outcome before it is confirmed.

> **Safety:** التوقف في الوقت الصحيح جزء من المهنية.

Sources: S008 - evidence status: general_reference

## A fault versus a design limit

*Objective: Tell what is broken from what was never designed to work.*

## Examples

- A key that does not work at a long distance may have a deliberately short range for security.
- A system that refuses to add a key without a code is a design rule, not a fault.
- A function absent from a particular trim level is not a fault.

## Why it matters

Confusing the two leads to unnecessary repair, or to promising a customer a function that does not exist.

## In practice

Before judging, ask: does the source state this function for this vehicle? If it does not, do not assume it exists.

> **Safety:** وصفي.

Sources: S001,S008 - evidence status: general_reference

---

## Notice

This chapter is educational and contains no protection-system bypass procedures and no secrets. Facts attributed to project sources are read as stated; what is not stated is not assumed.
