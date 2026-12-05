# ZHA quirk: Tuya TS0601 energy meters (zigpy-compatible fix)

A custom [ZHA](https://www.home-assistant.io/integrations/zha/) quirk for Tuya `TS0601` Zigbee energy meters (1- and 2-channel, uni- and bidirectional, including the PJ-1203A "Dual Meter").

The quirk is based on the work of **wolsty7** (`ts0601_energy_meter_from_wolsty7.py`). This repository carries a fix that makes it load again on current Home Assistant Core / zigpy releases.

## Why this fix exists

After a recent Home Assistant Core update the quirk stopped loading and the meter stopped working. ZHA logged:

```
Unexpected exception importing custom quirk 'ts0601_energy_meter_from_wolsty7'
...
ValueError: Attribute (id=634, name='ac_frequency_coefficient') has type
<class 'zigpy.types.basic.uint32_t_be'>, which has no ZCL data type:
set `zcl_type` explicitly
```

**Cause:** newer zigpy no longer guesses a ZCL data type from the Python type. The quirk declared its manufacturer attributes in the old tuple style, e.g. `("ac_frequency_coefficient", t.uint32_t_be, True)`. zigpy cannot map `uint32_t_be` (Tuya's big-endian 32-bit integer) to a ZCL type, so the import failed and ZHA discarded the whole quirk.

**Fix:** the `attributes` dict of `TuyaEnergyMeterManufCluster` now uses explicit `ZCLAttributeDef(..., zcl_type=...)` entries, built through a small `_attr()` helper:

| Python type | Declared ZCL type |
|---|---|
| `t.uint32_t_be` (coefficients, update period) | `DataTypeId.uint32` |
| `PowerFlow`, `ChannelConfiguration` | `DataTypeId.enum8` |
| `t.Bool` (suppress reverse flow, power flow preempt) | `DataTypeId.bool_` |

Datapoint mappings and calculation logic are unchanged. Verified working on a real device after the change.

## Supported devices

| Manufacturer | Model | Device class |
|---|---|---|
| `_TZE204_cjbofhxw` | `TS0601` | `TuyaEnergyMeter_1CH` |
| `_TZE204_ac0fhfiq` | `TS0601` | `TuyaEnergyMeter_1CHB` |
| `_TZE200_rks0sgb7` | `TS0601` | `TuyaEnergyMeter_2CHB_EARU` |
| `_TZE204_81yrt3lo` | `TS0601` | `TuyaEnergyMeter_2CHB_MatSeePlus` (PJ-1203A) |
| `_TZE284_81yrt3lo` | `TS0601` | `TuyaEnergyMeter_2CHB_MatSeePlus2` (PJ-1203A v2) |

Two-channel meters expose channel A on endpoint 1 and channel B on endpoint 2. Endpoint 3 carries the virtual (combined) channel, whose behaviour depends on the channel configuration (for example A + B, A - B, grid + production, consumption - production).

## Installation

1. Copy `ts0601_energy_meter_from_wolsty7.py` into your custom quirks folder, for example `/config/custom_zha_quirks/`.
2. Enable the folder in `configuration.yaml`:

   ```yaml
   zha:
     custom_quirks_path: /config/custom_zha_quirks/
   ```

3. **Restart Home Assistant.** Reloading the ZHA integration is not enough for quirk changes.
4. Check **Settings -> System -> Logs** and make sure there is no `Unexpected exception importing custom quirk` message.
5. If the device still shows old entities, open its ZHA device page and choose **Reconfigure**. Re-pair it only if that does not help.

> Your own folder may be `/homeassistant/...` or `/config/...` depending on the install type. Use the path your installation actually mounts.

## Troubleshooting

- **Quirk fails to import after a Core update:** read the first `ValueError` or `ImportError` in the traceback. Later errors are often side effects of the first one.
- **`zhaquirks.tuya` imports:** the quirk imports `TuyaLocalCluster`, `TuyaZBElectricalMeasurement`, `TuyaZBMeteringClusterWithUnit` and `zhaquirks.tuya.mcu`. These come from the zha-quirks package bundled with Home Assistant, not from this repository. Do not copy `zhaquirks/tuya/__init__.py` into the custom quirks folder.
- **Enable debug logging** for quirk-level details:

  ```yaml
  logger:
    default: warning
    logs:
      zhaquirks: debug
      homeassistant.components.zha: debug
  ```

## Repository contents

| File | Purpose |
|---|---|
| `ts0601_energy_meter_from_wolsty7.py` | The ZHA quirk |
| `README.md` | This document |

## Credits

- Original quirk: **wolsty7**
- zigpy `zcl_type` compatibility fix: see the "Why this fix exists" section above

## License

The upstream quirk's license has not been confirmed. Check the original project's license before choosing one for this repository, and add a `LICENSE` file accordingly.
