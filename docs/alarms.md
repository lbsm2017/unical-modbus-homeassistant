# Alarms

[Back to the README](../README.md)

`sensor.unical_alarm` decodes registers 950-954, one bit per alarm. Bit positions come from chapter 15 of the Unical control manual (ed. 5, pp. 47-48); the descriptions are ours. All 70 documented bits are mapped. A bit that is not documented comes out as `R<register>B<bit>`, for example `R951B4`.

The manual documents no Modbus register to reset an alarm. These registers are read-only.

Some codes can only be seen on the unit's display, because the manual gives them no bit: `E00` (standby from the remote on/off input) and `E891`-`E971` (inverter).

Which alarms can occur depends on the unit. Codes for modules 1 and 2, inverters 2 and 3 and compressors 2 and 3 should not appear on a single-compressor unit without expansion modules.

| Register | Bit | Code | Meaning |
| --- | --- | --- | --- |
| 950 | 0 | E001 | High pressure |
| 950 | 1 | E002 | Low pressure |
| 950 | 2 | E003 | Compressor thermal protection |
| 950 | 3 | E004 | Fan thermal protection |
| 950 | 4 | E005 | Antifreeze |
| 950 | 5 | E006 | No water flow |
| 950 | 6 | E007 | DHW preparer temperature too low |
| 950 | 7 | E008 | Compressor driver limitation (the bit is listed as a lubrication fault) |
| 950 | 8 | E009 | Compressor 1 discharge temperature too high |
| 950 | 9 | E010 | Solar collector temperature too high |
| 950 | 12 | E013 | Compressor 2 thermal protection |
| 950 | 13 | E014 | Fan 2 thermal protection |
| 950 | 15 | E016 | Pump thermal protection |
| 951 | 1 | E018 | Water temperature too high |
| 951 | 2 | E019 | Compressor 2 discharge temperature too high |
| 951 | 3 | E020 | Pressure transducers swapped |
| 951 | 6 | E023 | Compressor 3 thermal protection |
| 951 | 7 | E024 | Fan 3 thermal protection |
| 951 | 9 | E026 | Pump 2 thermal protection |
| 951 | 11 | E041 | Inconsistent temperatures / 4-way valve |
| 951 | 12 | E042 | Insufficient heat exchange in DHW mode |
| 951 | 13 | E050 | DHW tank temperature too high |
| 951 | 14 | E101 | I/O module 1 disconnected |
| 951 | 15 | E102 | I/O module 2 disconnected |
| 952 | 0 | E611 | Fault: water inlet probe |
| 952 | 1 | E621 | Fault: water outlet probe |
| 952 | 2 | E631 | Fault: compressor suction probe |
| 952 | 3 | E641 | Fault: compressor discharge probe, or high pressure switch tripped |
| 952 | 4 | E651 | Fault: outdoor air probe |
| 952 | 5 | E661 | Fault: DHW probe |
| 952 | 6 | E671 | Fault: remote system probe |
| 952 | 7 | E681 | Fault: probe 8 (not named in the manual) |
| 952 | 8 | E691 | Fault: low pressure transducer |
| 952 | 9 | E701 | Fault: high pressure transducer |
| 952 | 10 | E711 | Fault: 0-10 V input |
| 952 | 11 | E612 | Fault: water inlet probe, module 1 |
| 952 | 12 | E622 | Fault: water outlet probe, module 1 |
| 952 | 13 | E632 | Fault: compressor suction probe, module 1 |
| 952 | 14 | E642 | Fault: compressor discharge probe, module 1 |
| 952 | 15 | E652 | Fault: outdoor air probe, module 1 |
| 953 | 0 | E662 | Fault: DHW probe, module 1 |
| 953 | 1 | E672 | Fault: remote system probe, module 1 |
| 953 | 2 | E682 | Fault: probe 8 (not named in the manual), module 1 |
| 953 | 3 | E692 | Fault: low pressure transducer, module 1 |
| 953 | 4 | E702 | Fault: high pressure transducer, module 1 |
| 953 | 5 | E712 | Fault: 0-10 V input, module 1 |
| 953 | 6 | E613 | Fault: water inlet probe, module 2 |
| 953 | 7 | E623 | Fault: water outlet probe, module 2 |
| 953 | 8 | E633 | Fault: compressor suction probe, module 2 |
| 953 | 9 | E643 | Fault: compressor discharge probe, module 2 |
| 953 | 10 | E653 | Fault: outdoor air probe, module 2 |
| 953 | 11 | E663 | Fault: DHW probe, module 2 |
| 953 | 12 | E673 | Fault: remote system probe, module 2 |
| 953 | 13 | E683 | Fault: probe 8 (not named in the manual), module 2 |
| 953 | 14 | E693 | Fault: low pressure transducer, module 2 |
| 953 | 15 | E703 | Fault: high pressure transducer, module 2 |
| 954 | 0 | E713 | Fault: 0-10 V input, module 2 |
| 954 | 1 | E801 | Inverter 1: communication lost |
| 954 | 2 | E802 | Inverter 2: communication lost |
| 954 | 3 | E803 | Inverter 3: communication lost |
| 954 | 4 | E851 | Inverter 1: hardware fault |
| 954 | 5 | E852 | Inverter 2: hardware fault |
| 954 | 6 | E853 | Inverter 3: hardware fault |
| 954 | 7 | E861 | Inverter 1: overcurrent |
| 954 | 8 | E862 | Inverter 2: overcurrent |
| 954 | 9 | E863 | Inverter 3: overcurrent |
| 954 | 10 | E871 | Inverter 1: temperature too high |
| 954 | 11 | E872 | Inverter 2: temperature too high |
| 954 | 12 | E873 | Inverter 3: temperature too high |
| 954 | 13 | E881 | Inverter 1: supply voltage out of range |
