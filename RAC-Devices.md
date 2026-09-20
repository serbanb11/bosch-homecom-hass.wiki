# RAC Devices (Residential Air Conditioning)

This page covers Bosch Residential Air Conditioning devices -- split/wall-mounted AC units controlled via the HomeCom Easy app.

## Tested Models

- Bosch Climate Class 6000i
- Bosch Climate Class 5000i
- Bosch Climate Class 3000i (non-Midea variants only)

> **Not supported:** Climate Class 3000i and 7000i models based on Midea hardware.

## Entities Created

### Climate Entity

The main climate entity provides full HVAC control.

| Feature | Values |
|---------|--------|
| HVAC modes | Off, Auto, Heat, Cool, Dry, Fan Only |
| Fan modes | Auto, Diffuse (quiet), Low, Medium, High |
| Preset modes | None, Boost (full power), Eco |
| Swing (vertical) | On, Off |
| Swing (horizontal) | On, Off |
| Temperature range | 16-30 °C (from device) |

**Supported features:**
- Target temperature
- Target temperature range
- Fan mode
- Preset mode
- Swing mode (vertical)
- Swing horizontal mode
- Turn on / Turn off

### Select Entities

| Entity | Options | Description |
|--------|---------|-------------|
| Horizontal airflow | center, left, right, swing | Horizontal vane position |
| Vertical airflow | auto, angle1-angle5, swing | Vertical vane position |
| Program | program1, program2, ..., off | Switch program selection |

Select entities are only created if the device reports the corresponding capability.

### Switch Entity

| Entity | Description |
|--------|-------------|
| Plasmacluster | Toggle air purification (Plasmacluster) on/off |

Only created if the device supports `airPurificationMode`.

### Sensor Entity

| Entity | Description |
|--------|-------------|
| Notifications | Device notifications (alerts, errors) |

## Climate Mode Mapping

The integration maps between Home Assistant HVAC modes and the Bosch API:

| Home Assistant | Bosch API |
|----------------|-----------|
| `auto` | `auto` |
| `heat` | `heat` |
| `cool` | `cool` |
| `dry` | `dry` |
| `fan_only` | `fanOnly` |
| `off` | `off` (via acControl) |

## Fan Speed Mapping

| Home Assistant | Bosch API |
|----------------|-----------|
| `auto` | `auto` |
| `diffuse` | `quiet` |
| `low` | `low` |
| `medium` | `mid` |
| `high` | `high` |

## Preset Behavior

- **Boost** activates `fullPowerMode`
- **Eco** activates `ecoMode`
- Setting preset to **None** turns off both Boost and Eco

> **Matter-commissioned ACs** (serials like `86DM-…`, including Midea-based units) are a different device type with their own entities, see [[Bacon RAC Devices]].
