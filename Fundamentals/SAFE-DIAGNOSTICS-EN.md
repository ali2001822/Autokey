# Safe Diagnostics Fundamentals

> Original educational content prepared from the project sources. Facts and figures link back to the source register.

## What this chapter covers

- Check the battery first
- Testing remote response
- Frequency check and identifying the key type
- Remote fault or vehicle fault
- Verifying compatibility
- Tool and software connection problems
- Reading what the tool tells you

---

## Check the battery first

*Objective: Test the battery sensibly before concluding anything.*

## Why first

Low voltage produces symptoms that mimic many faults: a remote that does not respond, a unit that will not communicate, a key that is not read.

## How

- Measure voltage at rest.
- Measure during a start attempt.
- Watch for a sudden voltage drop.
- Check the battery terminals for cleanliness and tightness.

## The result

A weak battery recovers after charging and the symptoms disappear. That saves a full diagnosis in the wrong direction.

> **Safety:** لا تفصل أطراف البطارية أثناء التعرّف.

Sources: S008 - evidence status: general_reference

## Testing remote response

*Objective: Separate the remote’s response from the vehicle’s.*

## Two different steps

**The remote's response**: does it transmit when pressed? Test with suitable equipment.

**The vehicle's response**: does it receive and act? Test by watching the action itself (lock, unlock).

## An important result

A remote that transmits while the vehicle does nothing points to reception or acceptance. A remote that does not transmit points to the key.

## In practice

Do not judge from the remote's light alone; some remotes have none.

> **Safety:** وصفي.

Sources: S001,S002 - evidence status: source_grounded

## Frequency check and identifying the key type

*Objective: Establish key type and vehicle frequency before judging.*

## The order

1. Key type: metal, transponder, remote, proximity.
2. The vehicle's expected frequency.
3. The remote's transmit frequency, if it has one.
4. The reader field, for a proximity system.

## Why the order matters

If you check frequency before the type, you may hunt for a transmission in a key that never transmits.

## In practice

Write the results in one record, because the comparison between them produces the judgement.

> **Safety:** وصفي.

Sources: S001,S002 - evidence status: source_grounded

## Remote fault or vehicle fault

*Objective: Isolate the responsible side in two steps.*

## Isolation

- Try another known remote on the same vehicle.
- Try the same remote on another compatible vehicle where possible.

## Reading the result

| Result | Conclusion |
|---|---|
| Another remote works | the fault is in the first remote |
| Another remote fails | the fault is in the vehicle |
| Both fail elsewhere | the fault is in the keys |

## A warning

Do not use another customer's vehicle for a test without their agreement, and do not bind a key to a vehicle that is not its own.

> **Safety:** احترام موافقة العميل وملكية المركبات.

Sources: S001 - evidence status: general_reference

## Verifying compatibility

*Objective: Explain why a model on a list is not proof.*

## What is enough

- A source that states the vehicle, the chip and the system.
- Matching year range.
- Matching key type.

## What is not enough

- A model appearing on a device list.
- A similar name.
- Success on a similar case.

## The evidence rule

"On the list" is not "proven on this vehicle". Record what you have, name what you do not, and do not promise a customer what is not established.

> **Safety:** لا وعد توافق بلا دليل.

Sources: S001,S011 - evidence status: source_grounded

## Tool and software connection problems

*Objective: Check the causes in order before replacing the tool.*

## Common causes

1. Weak supply or ground in the vehicle.
2. A damaged connector or cable.
3. A software version that does not support the vehicle.
4. The wrong vehicle or system selected in the software.
5. A port that is occupied or protected.

## The order

Start with the simplest: cable, then supply, then the selection in the software, then the version.

## The rule

Do not replace a tool before ruling out cable and supply; they are the most common and the cheapest.

> **Safety:** وصفي.

Sources: S013 - evidence status: general_reference

## Reading what the tool tells you

*Objective: Classify a tool message into one of three cases.*

## Three cases

1. **Confirmed success**: the tool performs and confirms, and the vehicle responds.
2. **Declared failure**: the tool states a clear reason.
3. **Ambiguity**: the tool says "done" without confirming vehicle behaviour.

## The rule

The third case is the dangerous one. "Done" from a tool is not proof until you see an effect on the vehicle: a door opens, the engine turns, a key is accepted.

## In practice

Record the message as it appeared, then record what you saw on the vehicle. The difference between them is the real information.

> **Safety:** لا تعتمد على رسالة الجهاز وحدها.

Sources: S013 - evidence status: general_reference

---

## Notice

This chapter is educational and contains no protection-system bypass procedures and no secrets. Facts attributed to project sources are read as stated; what is not stated is not assumed.
