# Gas Boiler Packages

Home Assistant YAML packages for a gas boiler (Bosch Condens 5700i W) read through an [EMS-ESP](https://emsesp.org) gateway over MQTT. The packages only read boiler data: they never send commands to the boiler.

> These packages are written for one house: the EMS-ESP entity IDs (`sensor.boiler_*`, `binary_sensor.boiler_*`) are in the YAML. Use them as an example, or change the IDs to yours.

## Files

| File | What it does |
|---|---|
| `gas_boiler_status.yaml` | `sensor.gas_boiler_status`: the boiler service code number as Ukrainian text (heating, DHW charging, pause, …) |
| `gas_boiler_gas.yaml` | Estimated gas use (not a meter): `sensor.gas_boiler_gas_rate` (m³/h now) and `sensor.gas_boiler_gas_total` (m³ since the EMS-ESP gateway was installed), and the same split into `sensor.gas_boiler_gas_heating` and `sensor.gas_boiler_gas_dhw` (add these two to the Energy dashboard, not the total too) |
| `gas_boiler_last_error.yaml` | `sensor.gas_boiler_last_error`: the last boiler error as Ukrainian text, with attributes `code`, `approx_time` and `raw` |
| `gas_boiler_stats.yaml` | `history_stats` for today: hours in heating (200), DHW charging (201) and pause (204), and the number of DHW and pause periods |

## Requirements

- Home Assistant 2026.11 or newer (template option `default_entity_id`).
- Packages enabled in `configuration.yaml`:

  ```yaml
  homeassistant:
    packages: !include_dir_named packages
  ```

  `!include_dir_named` also reads sub-folders, so this repository can live in `/config/packages/gas_boiler/`. It skips files and folders whose names start with a dot (`.github`, `.yamllint`).
- EMS-ESP with MQTT Discovery (prefix `homeassistant`, entity ID format "Single instance, short name"), so the boiler entities are `sensor.boiler_servicecodenumber`, `sensor.boiler_servicecode`, ….

## Install

In the Terminal & SSH app:

```bash
cd /config/packages
git clone https://github.com/halupa-lab/gas-boiler-packages.git gas_boiler
cd gas_boiler
git checkout v0.6.0
```

Then Developer tools → YAML → **Check configuration**, and reload **Template entities** (or restart Home Assistant if the new sensor does not appear).

## Update and rollback

Every version is a git tag (see [CHANGELOG.md](CHANGELOG.md)). To install a version, or to go back to an older one:

```bash
cd /config/packages/gas_boiler
git fetch --tags
git checkout vX.Y.Z
```

Then **Check configuration** and reload what the version notes say, or restart Home Assistant.

## Checks

GitHub Actions runs on every push: `yamllint` and the official Home Assistant config check (`check_config` in the `home-assistant:stable` container) with these packages in `packages/gas_boiler`.

## License

MIT
