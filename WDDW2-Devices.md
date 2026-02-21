# WDDW2 Devices (Bosch Water Heaters)

WDDW2 devices are standalone Bosch water heaters with their own dedicated coordinator and API client.

## Tested Models

- Hydronext 5700s with WiFi module Bosch 7736505449

## Entities Created

### Water Heater Entity (per DHW circuit)

One water heater entity per DHW circuit (e.g., `dhw1`).

| Feature | Values |
|---------|--------|
| Operation modes | Device-reported allowed values |
| Target temperature | Adjustable (default range 36-60 °C, step 1 °C) |
| Temperature limits | From `tempLevel.manual.minValue` / `maxValue` |

**Control:**
- `async_set_operation_mode` -- Set the DHW operation mode
- `async_set_temperature` -- Set target temperature (automatically switches to `manual` mode if not already)

### Sensor Entities

| Entity | State | Device Class | Unit |
|--------|-------|--------------|------|
| Notifications | Notification list | -- | -- |
| DHW Operation Mode | Current mode | -- | -- |
| Air Box Temperature | Temperature | Temperature | °C |
| DHW Inlet Temperature | Temperature | Temperature | °C |
| DHW Outlet Temperature | Temperature | Temperature | °C |
| DHW Water Flow | Flow rate | -- | (from API) |
| Heat Source Starts | Total starts | -- | total_increasing |

Sensor entities for WDDW2 are defined via descriptors in `const.py` (`BOSCH_SENSOR_DESCRIPTORS["wddw2"]`), each with a path into the coordinator data structure.

## Device Type Mapping

The integration identifies WDDW2 devices by `deviceType: "wddw2"` in the API response. They are routed to `BoschComModuleCoordinatorWddw2` and `HomeComWddw2`.

## Differences from K30/K40

- WDDW2 has no climate entities (no heating circuits)
- WDDW2 has no select entities
- WDDW2 water heater supports target temperature setting (K30/K40 water heater only supports operation mode)
- WDDW2 sensors use a descriptor-based system rather than per-entity classes
