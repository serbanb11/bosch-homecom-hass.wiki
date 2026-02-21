# RRC2 Devices (Bosch Thermostats)

RRC2 devices (Bosch thermostats) use the same coordinator and API client as K30/K40 boilers. All entities and features documented in [[K30 K40 Devices]] apply to RRC2 devices.

## Entity Types

RRC2 devices create the same entity set as K30/K40:

- **Climate** -- One per heating circuit
- **Water heater** -- DHW control
- **Select** -- DHW mode, HC mode, summer/winter, heat/cool, away mode, holiday mode
- **Sensor** -- Notifications, DHW circuits, heating circuits, heat source, outdoor temperature

## Device Type Mapping

The integration identifies RRC2 devices by `deviceType: "rrc2"` in the API response. They are routed to `BoschComModuleCoordinatorK40` and `HomeComK40` internally.

For full entity details, see [[K30 K40 Devices]] and [[Entities Reference]].
