# ZHA quirk for Tuya TS0601 energy meters

A custom [ZHA](https://www.home-assistant.io/integrations/zha/) quirk for Tuya `TS0601` Zigbee energy meters in Home Assistant. It supports 1- and 2-channel, unidirectional and bidirectional meters, including the PJ-1203A "Dual Meter".

The code is based on the quirk by [wolsty7](https://github.com/wolsty7).

> **Note:** this project was created with the help of AI (Claude by Anthropic). Review the code before using it, and test it on your own setup.

## Features

- Voltage, current, active power, apparent power, power factor and AC frequency
- Energy delivered and received, with power flow direction handling
- Two independent channels (A and B) on 2-channel meters
- A virtual third channel that combines A and B according to a selectable channel configuration:
  - A + B
  - A - B
  - Grid + production
  - Consumption - production
- Configurable update period and calibration coefficients exposed by the device

## Supported devices

| Manufacturer | Model | Description |
|---|---|---|
| `_TZE204_cjbofhxw` | `TS0601` | 1-channel energy meter |
| `_TZE204_ac0fhfiq` | `TS0601` | 1-channel bidirectional energy meter |
| `_TZE200_rks0sgb7` | `TS0601` | 2-channel bidirectional energy meter (EARU) |
| `_TZE204_81yrt3lo` | `TS0601` | PJ-1203A 2-channel bidirectional energy meter with Zigbee Green Power |
| `_TZE284_81yrt3lo` | `TS0601` | PJ-1203A v2 2-channel bidirectional energy meter with Zigbee Green Power |

On 2-channel meters, channel A is on endpoint 1, channel B is on endpoint 2, and the virtual combined channel is on endpoint 3.

## Installation

1. Copy `ts0601_energy_meter.py` into your custom quirks folder, for example `/config/custom_zha_quirks/`.
2. Enable the folder in `configuration.yaml`:

   ```yaml
   zha:
     custom_quirks_path: /config/custom_zha_quirks/
   ```

3. Restart Home Assistant. Reloading the ZHA integration is not enough for quirk changes.
4. Pair the meter with ZHA. If it was already paired, open its device page in ZHA and choose **Reconfigure**.

The folder path depends on your installation type (`/config/...` or `/homeassistant/...`). Use the path your installation actually mounts.

## Repository contents

| File | Purpose |
|---|---|
| `ts0601_energy_meter.py` | The ZHA quirk |
| `README.md` | This document |

## Credits

- Based on the quirk by [wolsty7](https://github.com/wolsty7)
- Created with the help of AI (Claude by Anthropic)
