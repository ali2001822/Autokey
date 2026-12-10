# Communication Protocols

> Original educational content prepared from the project sources. Facts and figures link back to the source register.

## What this chapter covers

- What a protocol is
- The CAN bus
- The LIN bus
- The OBD-II port
- How units exchange information

---

## What a protocol is

*Objective: Explain why communication needs rules, not just a connection.*

## The definition

A protocol is a set of rules: who speaks, when, in what shape, and how errors are detected.

## Why a wire is not enough

A wire carries electricity, but it does not say who starts, how fast data moves, or what the bits mean. Without rules, messages collide.

## In the vehicle

Control units exchange short messages over buses such as CAN and LIN. Each message carries an identifier and data.

## In practice

A "no communication" fault may be a wire, a terminal, or a protocol. A stepped test separates them.

> **Safety:** وصفي.

Sources: S008 - evidence status: general_reference

## The CAN bus

*Objective: Explain the shared bus and identified messages.*

## The idea

CAN is a two-wire bus (CAN-H and CAN-L) shared by several units. Messages carry an identifier that marks their type, and each unit reads what concerns it.

## Advantages

- Fewer wires than connecting every unit to every other.
- Built-in error detection.
- Speed suited to vehicle data.

## Bus fault symptoms

- Several units failing together.
- Missing or unintelligible messages.
- Intermittent behaviour.

## A warning

Measuring a bus needs suitable equipment and knowledge of both wires. Do not bridge wires.

> **Safety:** لا تجسير على الناقل.

Sources: S008 - evidence status: general_reference

## The LIN bus

*Objective: Explain when LIN is used instead of CAN.*

## The idea

LIN is a single-wire bus, slower than CAN, used for simple devices such as some sensors and small motors.

## The difference

- One wire instead of two.
- Lower speed.
- Simpler structure and lower cost.

## In diagnosis

A fault in a device on LIN usually affects that device, not the whole vehicle. That helps bound the problem.

## In practice

If the fault is confined to one small function, look at its terminal and its bus before the main network.

> **Safety:** وصفي.

Sources: S008 - evidence status: general_reference

## The OBD-II port

*Objective: Explain the port’s purpose and its limits.*

## The purpose

OBD-II is a standard diagnostic port created for reading the state of emissions-related and self-diagnostic systems.

## What it allows

- Reading fault codes.
- Reading operating data.
- Checking system readiness.

## What it does not

The port is not a route to security data or to modifying security systems. What it exposes depends on the vehicle and the tool.

## A warning

Do not send write commands through the port without knowing their effect. Some commands change permanent settings.

> **Safety:** لا أوامر كتابة دون معرفة الأثر.

Sources: S008 - evidence status: general_reference

## How units exchange information

*Objective: Describe one message cycle between two units.*

## The cycle

1. A unit needs information.
2. It sends a request with a specific identifier.
3. The addressed unit reads the request and answers.
4. Both sides verify that the message is intact.

## What it explains

- A unit sends and nobody answers: the other end or the bus.
- Repeated answers with no request: interference or a transmit fault.
- Correct messages but wrong behaviour: interpretation or configuration.

## In practice

Naming the stage that failed shortens diagnosis more than describing the symptom.

> **Safety:** وصفي.

Sources: S008 - evidence status: general_reference

---

## Notice

This chapter is educational and contains no protection-system bypass procedures and no secrets. Facts attributed to project sources are read as stated; what is not stated is not assumed.
