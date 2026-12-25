# Unical heat pump over Modbus

[Italiano](README.it.md)

How to read and control a **Unical HP_OWER ONE R** heat pump over Modbus, with a ready-made example for Home Assistant.

Unofficial project, not affiliated with Unical. Use it at your own risk. Tested on one HP_OWER ONE 120R; other sizes share the same manual but have not been tested.

## 1. Connect

You need a USB-RS485 adapter and a shielded twisted-pair cable, 50 m at most. **Switch the heat pump off and disconnect it from the mains first.**

| Heat pump terminal | Adapter |
| --- | --- |
| X-5.2 (R+) | A / D+ |
| X-5.1 (R-) | B / D- |
| X-4.1 (GNDR) | GND |

Do not connect X-12: it carries 12 V for the Unical touch screen. No answer from the heat pump? Swap A and B. Source: [installation manual][inst], p. 26.

## 2. Configure

These settings work with any Modbus client:

| Setting | Value |
| --- | --- |
| Protocol | Modbus RTU |
| Serial | 9600 baud, 8 data bits, even parity, 1 stop bit |
| Address | 1 |
| Read | function 3 (holding registers) |
| Write | function 6 or 16 |

Use register numbers exactly as printed, with no offset. Only one master can be on the bus: Home Assistant **or** the Unical touch screen, not both. Source: [control manual][ctrl], p. 45.

## 3. Read

The most useful registers (the rest are in [registers.md](registers.md), or [mapping.md](mapping.md) for the complete list in Italian):

| Register | Content | Unit |
| --- | --- | --- |
| 200 | Status: 0 standby, 2 heating, 4 DHW, 6 heating + DHW | |
| 400 / 401 | Water inlet / outlet | °C x 10 |
| 405 | Domestic hot water (DHW) | °C x 10 |
| 428 | Outdoor air | °C x 10 |
| 950-954 | Alarms, one bit each | |

One real reading, raw and converted:

| Register | Raw | Value |
| --- | --- | --- |
| 200 | 6 | heating + DHW |
| 405 | 290 | 29.0 °C |
| 406 | 3702 | 37.02 bar |
| 428 | -1 | -0.1 °C |

This is what 40 minutes look like on a real 120R, read every 10 seconds: hot water being used, the tank heating up again, a defrost and a high pressure alarm.

![Chart of registers 400, 401, 405 and 406 over 40 minutes, with a defrost and an E001 alarm](images/readings.png)

**In Home Assistant:**

1. Copy [unical.yaml](unical.yaml) to `/config/packages/`.
2. In `configuration.yaml`:

   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```

3. In `secrets.yaml`, the path of your adapter (Settings > System > Hardware):

   ```yaml
   unical_serial_port: /dev/serial/by-id/usb-...
   ```

4. Restart, and compare the values with the heat pump's display.

**Check water inlet and outlet.** While heating, the outlet must be warmer than the inlet. On the unit tested it was the other way round: if yours is too, swap addresses 400 and 401.

## 4. Write

To change the operating mode:

1. Read 7201 and write it back with bit 0 on. This allows remote changes.
2. Write the mode to 7200: `0` standby, `2` heating, `6` heating + DHW.
3. Read 200 until it shows the new mode.
4. Write 7201 with bit 0 off. While it is on, the MODE key on the panel does not work.

**In Home Assistant:** copy [unical_write.yaml](unical_write.yaml) too, restart, and run `script.unical_set_mode`. If the MODE key ever stops working, for example after a restart in the middle of a write, run the script again.

- Write only when something has to change: it is not known whether writes wear out the controller's memory.
- Never write values that are not in the manual: it warns of unexpected behaviour.
- Standby stops heating. In winter, mind the frost.
- Setpoints can be written according to the manual, but this has **not been tested** here: see [registers.md](registers.md#write).

## Contribute

Tried another model, tested a register or found a mistake? **Open a pull request**: fork the repository, change the file on a new branch and propose it. Please say which model you have, what you tested and, for a new register, the page of the manual. If you prefer, open an issue. For security problems see [SECURITY.md](SECURITY.md).

## Unical references

- [HP_OWER ONE R product page][prod]
- [Control manual][ctrl] (PDF, Italian): Modbus registers in chapter 15, pp. 45-48; alarms on pp. 42-44
- [Installation manual][inst] (PDF, Italian): terminals and cable
- [Technical data][data] (PDF, Italian)

[MIT license](LICENSE). Unical and HP_OWER are trademarks of their owner.

[prod]: https://www.unicalag.it/prodotti/pompe-di-calore-5509/pompe-di-calore-aria-acqua/4028/hp_ower-one-r
[ctrl]: https://www.unicalag.it/upload/blocchi/X4028allegatoMANUALE_UTENTE1-1X_00338956-manuale-controllo-hp_ower-one-r_ed5.pdf
[inst]: https://www.unicalag.it/upload/blocchi/X4028allegatoMANUALE_INSTALLAZIONE1-1X_00338957-manuale-install-hp-ower-one-r-7-ed.pdf
[data]: https://www.unicalag.it/upload/blocchi/X4028allegatoDATI_TECNICI1-1X_hp_ower-one-r_05-2025_it.pdf
