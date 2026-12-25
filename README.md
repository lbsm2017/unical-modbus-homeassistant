# Unical HP_OWER ONE R in Home Assistant over Modbus

[Italiano](README.it.md)

Read a Unical HP_OWER ONE R heat pump from Home Assistant, and optionally switch its operating mode, over a local RS485 cable. No cloud, no extra gateway: YAML packages for Home Assistant's built-in [Modbus integration](https://www.home-assistant.io/integrations/modbus/).

**Unofficial project, not affiliated with or endorsed by Unical.** You use it at your own risk: wiring and writing to a heat pump can affect its operation and its warranty.

## What you get

| Package | What it does |
| --- | --- |
| [`unical_modbus.yaml`](packages/unical_modbus.yaml) | Water, DHW, outdoor and refrigerant temperatures, pressures, fan and pump speed, compressor hours, status |
| [`unical_status.yaml`](packages/unical_status.yaml) | Operating mode as text, alarm codes (`E001`, `E006`...), defrost, legionella cycle |
| [`unical_mode.yaml`](packages/unical_mode.yaml) | Optional, **writes** to the heat pump: `select.unical_mode` with Standby, Heating, Heating + DHW |

The first two only read.

## Compatibility

| Model | State |
| --- | --- |
| HP_OWER ONE 120R (single-phase) | Registers and mode changes tested on a real unit |
| Other HP_OWER ONE R sizes | Not tested. They share the same control manual, so they should work |
| MAXA i-32V5 | Not tested. A [configuration shared by users](https://community.home-assistant.io/t/modbus-heatpump-issue-configuration-esphome/650658) shows the same register map |

The packages here are a cleaned-up, renamed version of a configuration running on that 120R. The renamed files pass Home Assistant's configuration check, but have not themselves been run against the heat pump.

If you try another model, please open an issue and say what works.

## Install

1. Connect a USB-RS485 adapter to the heat pump: see [Wiring](docs/wiring.md).
2. Find the stable path of the adapter in Settings > System > Hardware > All hardware. It starts with `/dev/serial/by-id/`. Add it to `secrets.yaml`:

   ```yaml
   unical_serial_port: /dev/serial/by-id/usb-...
   ```

3. Copy `unical_modbus.yaml` and `unical_status.yaml` to `/config/packages/`, and enable packages in `configuration.yaml`:

   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```

4. Check the configuration, restart Home Assistant, and compare the values with the unit's display.
5. Only once the readings are right, and only if you want to change the mode from Home Assistant, copy `unical_mode.yaml` too and restart.

## Check water inlet and outlet first

The manual says register 400 is the water inlet and 401 the outlet, and the sensors use those names. On the 120R tested here **they behave the other way round**: with the compressor heating, 400 is warmer than 401. The cause is not known; it may be specific to that installation.

To check yours: with the compressor running in heating, the outlet must be warmer than the inlet. If it is not, swap the two `address` values in `unical_modbus.yaml`. Both are valid only while the internal pump is running.

## Changing the mode

`select.unical_mode` calls `script.unical_set_mode`. The script allows only 0, 2 and 6, waits for register 200 to confirm, and leaves the MODE key on the panel usable afterwards.

- Home Assistant's Modbus write action does not report failures to the caller. Trust the status read back, not the command.
- Whether writes end up in the controller's permanent memory is not known. Do not write in a loop: write only when the mode has to change.
- Avoid changing mode while `binary_sensor.unical_defrost` is on.
- Standby turns heating off. In winter, do not rely on it without knowing how your system is protected from freezing.

## Not included, on purpose

Setpoints, cooling, DHW-only mode, forced defrost, air purge and the legionella cycle are documented in [Registers](docs/registers.md) but have no entity, because writing them has not been tested on a real unit.

## Documentation

- [Registers](docs/registers.md): the full map, with what has been tested
- [Alarms](docs/alarms.md): codes and bits
- [Wiring](docs/wiring.md): terminals, cable, serial settings
- [Control manual by Unical](https://www.unicalag.it/upload/blocchi/X4028allegatoMANUALE_UTENTE1-1X_00338956-manuale-controllo-hp_ower-one-r_ed5.pdf) (PDF, Italian): the source of the register map, chapter 15

## License

[MIT](LICENSE). Unical, HP_OWER and MAXA are trademarks of their respective owners and are used only to identify the products.
