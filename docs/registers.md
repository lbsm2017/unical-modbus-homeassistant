# Registers

[Back to the README](../README.md)

Source: chapter 15 of the [Unical control manual](https://www.unicalag.it/upload/blocchi/X4028allegatoMANUALE_UTENTE1-1X_00338956-manuale-controllo-hp_ower-one-r_ed5.pdf), 5th edition, pp. 45-48, plus readings and writes on one HP_OWER ONE 120R in December 2026.

- Holding registers only: function 3 to read, 6 or 16 to write.
- Addresses are used as printed, with no offset: confirmed on the 120R.
- Temperatures are tenths of a degree (370 = 37.0 °C), pressures hundredths of a bar, speeds tenths of a percent.
- The manual does not mention signed values. The packages read temperatures as signed, because the outdoor one goes below zero.

What the **State** column means:

| State | Meaning |
| --- | --- |
| Verified | Compared with the unit's display or its actual behaviour on the 120R |
| Read | Read on the 120R, not compared one by one with the display |
| Manual | Only from the manual, never tried |

## Status and control

| Register | Content | Unit | State |
| --- | --- | --- | --- |
| 200 | Current status: 0 standby, 1 cooling, 2 heating, 4 DHW only, 5 cooling + DHW, 6 heating + DHW | | Verified for 0, 2 and 6 |
| 242 | Setpoint in use | °C/10 | Read |
| 247 | Control temperature | °C/10 | Read |
| 7214 | Bit 13 defrost requested, bit 14 defrost running | bits | Read |
| 7216 | Bit 5 legionella cycle running, bit 6 failed or interrupted | bits | Read |
| 7217 | Bit 0: 0 primary setpoints, 1 secondary | bits | Read |
| 950-954 | [Alarms](alarms.md) | bits | Verified for E001 (950 bit 0), the others from the manual |

## Temperatures, pressures, speeds, hours

| Register | Content | Unit | State |
| --- | --- | --- | --- |
| 400 | Water inlet | °C/10 | Read. [Measures the outlet on the 120R tested](../README.md#check-water-inlet-and-outlet-first) |
| 401 | Water outlet | °C/10 | Value verified, but it measures the inlet on the 120R tested |
| 405 | DHW tank | °C/10 | Verified |
| 422 | Compressor suction | °C/10 | Read |
| 428 | Outdoor air | °C/10 | Read. It read several degrees high with the fan stopped |
| 433 | Compressor 1 discharge | °C/10 | Read |
| 253 / 254 | Evaporating / condensing temperature | °C/10 | Read |
| 406 / 414 | High / low pressure | bar/100 | Read |
| 7000 | Condenser fan | %/10 | Read |
| 7001 | Internal pump | %/10 | Read |
| 305 | Compressor 1 hours | h | Read, and it counts up as expected |
| 434, 435 | Compressor 2 and 3 discharge | °C/10 | Manual |
| 437, 438 | Solar collector, solar tank | °C/10 | Manual |
| 440 | Remote system probe, if fitted | °C/10 | Manual |
| 443 | Mixed circuit flow | °C/10 | Manual |
| 447 | DHW preparer recirculation | °C/10 | Manual |
| 307, 309 | Compressor 2 and 3 hours | h | Manual |
| 313, 315, 317 | Circuit 2 compressor hours | h | Manual |
| 626, 627, 628 | Circuit 2 evaporating, condensing, fan | °C/10, %/10 | Manual |
| 20406, 20414 | Circuit 2 high, low pressure | bar/100 | Manual |
| 20422, 20433-20435 | Circuit 2 suction, compressor discharge | °C/10 | Manual |

## Identity

| Register | Content | State |
| --- | --- | --- |
| 1, 2 | Firmware version, release | Manual |
| 3 | High byte sub-release, low byte build day | Manual |
| 4 | High byte build month, low byte build year | Manual |
| 80-97 | Serial number, ASCII | Manual |
| 1135 | Modbus address, 1-200. Writable: **do not write it**, you would lose the connection | Manual |

## Writable registers

| Register | Content | Allowed values | Needs | State |
| --- | --- | --- | --- | --- |
| 7200 | Requested mode, write-only | Same values as 200 | 7201 bit 0 | 0, 2 and 6 verified; 1, 4 and 5 manual |
| 7201 | Enable mask, see below | bits | | Bit 0 verified, others manual |
| 7202 | Commands, see below | bits | see below | Manual |
| 7203 | Cooling setpoint | 5.0-23.0 °C | 7201 bit 1 | Manual |
| 7204 | Heating setpoint | 25.0-55.0 °C | 7201 bit 1 | Manual |
| 7205 | DHW setpoint | 25.0-55.0 °C | 7201 bit 1 | Manual |
| 7206 | Second cooling setpoint | 5.0-23.0 °C | 7201 bit 1 | Manual |
| 7207 | Second heating setpoint | 25.0-55.0 °C | 7201 bit 1 | Manual |
| 7208 | DHW preparer setpoint | 0.0-80.0 °C | 7201 bit 1 | Manual |

Seen on the 120R:

- 7200 answers a read without an error, but does not give the real mode. Read 200 instead.
- With bit 0 of 7201 on, the MODE key on the panel does not respond. With the bit off again, the unit stays in the mode that was written.
- With bit 1 of 7201 off, 7204, 7205 and 7207 read 0 and the unit uses the setpoints set on its panel.

**Before trying setpoints:** nobody has checked what the unit does if bit 1 of 7201 is switched on while the setpoint registers still hold 0.

### Bits of 7201 (enable mask)

| Bit | Enables remote writing of |
| --- | --- |
| 0 | Mode (7200) |
| 1 | Setpoints (7203-7208) |
| 2 | Primary or secondary setpoints (7202 bit 0) |
| 3 | Room demand (7202 bit 1) |
| 4 | DHW demand (7202 bit 2) |
| 5 | Legionella cycle (7202 bit 3) |

### Bits of 7202 (commands)

| Bit | Command | Condition |
| --- | --- | --- |
| 0 | 0 primary setpoints, 1 secondary. Write-only: read it in 7217 | 7201 bit 2 |
| 1 | Force room demand | 7201 bit 3 |
| 2 | Force DHW demand | 7201 bit 4 |
| 3 | Request a legionella cycle: must stay on for the whole cycle | 7201 bit 5 |
| 5 | Purge air from the system | Only in standby |
| 6 | Inhibit DHW demand without leaving the + DHW mode | 7201 bit 3 |
| 7 | Force a defrost | Only in heating (2 or 6) |

Bit 4 is not documented.

## Not available

The manual documents no register for compressor frequency, electrical power or energy, nor for the installer parameters (weather curve, pump mode and so on).
