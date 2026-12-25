# Registers

[Back to the README](README.md). Source: [Unical control manual](https://www.unicalag.it/upload/blocchi/X4028allegatoMANUALE_UTENTE1-1X_00338956-manuale-controllo-hp_ower-one-r_ed5.pdf), pp. 45-48, where you will also find the registers for larger units (second circuit, compressors 2 and 3, solar).

Everything in **Read** was read on a real HP_OWER ONE 120R unless marked *manual only*.

## Read

| Register | Content | Unit |
| --- | --- | --- |
| 200 | Status: 0 standby, 1 cooling, 2 heating, 4 DHW only, 5 cooling + DHW, 6 heating + DHW | |
| 242 | Setpoint in use | °C x 10 |
| 247 | Temperature the unit is regulating on | °C x 10 |
| 253 / 254 | Evaporating / condensing temperature | °C x 10 |
| 305 | Compressor hours | h |
| 400 / 401 | Water inlet / outlet, [to be checked](README.md#3-read) | °C x 10 |
| 405 | DHW tank | °C x 10 |
| 406 / 414 | High / low pressure | bar x 100 |
| 422 / 433 | Compressor suction / discharge | °C x 10 |
| 428 | Outdoor air | °C x 10 |
| 440 | Remote system probe, if fitted (*manual only*) | °C x 10 |
| 7000 / 7001 | Fan / internal pump speed | % x 10 |
| 7214 | Bit 13 defrost requested, bit 14 defrost running | bits |
| 7216 | Bit 5 legionella cycle running, bit 6 failed | bits |
| 7217 | Bit 0: 0 primary setpoints, 1 secondary | bits |
| 1-4, 80-97 | Firmware, serial number (*manual only*) | |

Temperatures are signed: read them as `int16`.

## Write

| Register | Content | Values | Enable first | Tested |
| --- | --- | --- | --- | --- |
| 7200 | Mode, same values as 200 | 0, 1, 2, 4, 5, 6 | 7201 bit 0 | 0, 2 and 6 |
| 7201 | Enable mask | bits | | bit 0 |
| 7203 / 7206 | Cooling setpoint, primary / secondary | 5-23 °C | 7201 bit 1 | no |
| 7204 / 7207 | Heating setpoint, primary / secondary | 25-55 °C | 7201 bit 1 | no |
| 7205 | DHW setpoint | 25-55 °C | 7201 bit 1 | no |

Setpoints are in tenths of a degree: 37.0 °C is 370. With bit 1 of 7201 off they read 0. What the unit does if that bit is switched on while they still hold 0 is **not known**.

Register 7202 holds other commands (forced demand, legionella cycle, air purge, forced defrost), not tested: see p. 46 of the manual. Never write 1135: it is the Modbus address.

## Alarms

One bit per alarm. These are the ones for a unit with one compressor; the full list is on pp. 47-48 of the manual.

| Register | Bit: code |
| --- | --- |
| 950 | 0: E001 high pressure; 1: E002 low pressure; 2: E003 compressor thermal; 3: E004 fan thermal; 4: E005 antifreeze; 5: E006 no water flow; 7: E008 compressor driver limitation; 8: E009 discharge temperature; 15: E016 pump thermal |
| 951 | 1: E018 water too hot; 3: E020 pressure transducers swapped; 11: E041 inconsistent temperatures; 12: E042 poor DHW heat exchange; 13: E050 DHW tank too hot |
| 952 | Probe faults. 0: E611 water inlet; 1: E621 water outlet; 2: E631 suction; 3: E641 discharge or high pressure switch; 4: E651 outdoor; 5: E661 DHW; 6: E671 remote; 8: E691 low pressure; 9: E701 high pressure; 10: E711 0-10 V input |
| 954 | Inverter. 1: E801 no communication; 4: E851 hardware fault; 7: E861 overcurrent; 10: E871 too hot; 13: E881 supply voltage |
