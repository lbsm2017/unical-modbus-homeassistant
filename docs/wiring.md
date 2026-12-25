# Wiring

[Back to the README](../README.md)

**Switch the heat pump off and disconnect it from the mains before opening it.** If you are not qualified to work on the unit's terminal board, have an installer do it.

## Terminals

| Unit terminal | Signal | Adapter |
| --- | --- | --- |
| X-5.2 | R+ | A, or D+ |
| X-5.1 | R- | B, or D- |
| X-4.1 | GNDR (Modbus ground) | GND |
| X-12.1, X-12.2 | 12 V AC for the Unical touch screen | **Do not connect** |

Check the terminal numbers against the wiring diagram of your own model.

Adapter makers do not all agree on which wire is A and which is B. If the heat pump does not answer, first try swapping R+ and R-.

## Cable

From the Unical manual: shielded twisted pair, shield grounded at one end only, 50 m at most, kept away from power cables.

An isolated USB-RS485 adapter is a good idea. The tested setup uses a Waveshare USB TO RS485 (C), without a termination resistor.

## Serial settings

Factory settings, already in the package:

| Setting | Value | Unit parameter |
| --- | --- | --- |
| Speed | 9600 baud | H124 |
| Parity, stop bits | even, 1 | H125 |
| Data bits | 8 | |
| Address | 1 | H126 |

Leave these parameters alone unless you have a reason: the manual itself marks H124 and H125 as reserved in one table.

## One master only

Modbus RTU allows a single master on the bus. Do not connect the Unical touch screen, or any other program reading the same port, together with Home Assistant.
