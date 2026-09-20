# ICOM Devices (Bosch Heat Pumps)

ICOM devices (Bosch heat pumps) use the same coordinator and API client as K30/K40 boilers. All entities and features documented in [[K30 K40 Devices]] apply to ICOM devices.

## Tested Models

- IVT Aero Series

## Entities

ICOM devices create the same entity set as K30/K40:

- **Climate** -- One per heating circuit
- **Water heater** -- DHW control
- **Select** -- DHW mode, HC mode, summer/winter (writes `suWiSwitchMode`, see [[K30 K40 Devices]]), heat/cool, away mode, holiday mode
- **Sensor** -- Notifications, DHW circuits, heating circuits, heat source, ventilation, outdoor temperature
- **Fan** -- Ventilation zones (if present)

## Device Type Mapping

The integration identifies ICOM devices by `deviceType: "icom"` in the API response. They are routed to `BoschComModuleCoordinatorK40` and `HomeComK40` internally.

For full entity details, see [[K30 K40 Devices]] and [[Entities Reference]].
