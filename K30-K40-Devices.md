# K30 / K40 Devices (Bosch Boilers)

This page covers Bosch K30 and K40 boiler devices. These share the same coordinator and API client and expose identical entity types.

## Tested Models

- K40
- K30
- Buderus Logatherm WLW 186i heat pump with MX300 communication module (registered as K30)

## Entities Created

### Climate Entity (per heating circuit)

One climate entity is created for each heating circuit reported by the device (e.g., `hc1`, `hc2`).

| Feature | Values |
|---------|--------|
| HVAC modes | Off, Auto |
| Preset modes | None, Away |
| Temperature | Target from `currentRoomSetpoint`, current from `roomTemp` |
| Humidity | Current from `actualHumidity` |
| HVAC action | Derived from `currentSuWiMode` (idle/heating/cooling) |

**Control:**
- `async_set_temperature` -- Sets the manual room setpoint for the heating circuit
- `async_set_preset_mode` -- Toggles away mode on/off

### Water Heater Entity

A single water heater entity per device.

| Feature | Values |
|---------|--------|
| Operation modes | Eco+ (`eco`), Eco (`low`), Comfort (`high`), Program (`ownprogram`), Off |
| Current temperature | From `actualTemp` |

### Select Entities

| Entity | Scope | Options | Description |
|--------|-------|---------|-------------|
| DHW operation mode | Per DHW circuit | Device-reported allowed values | Domestic hot water operation mode |
| DHW temperature level | Per DHW circuit | Device-reported allowed values | Current temperature level (eco/low/high) |
| HC operation mode | Per heating circuit | off, manual, auto | Heating circuit operation mode |
| HC summer/winter mode | Per heating circuit | forced, off, cooling | Summer/winter mode |
| HC heat/cool mode | Per heating circuit | heat, cool, heatCool | Heating/cooling mode |
| Away mode | Per device | on, off | Away mode toggle |
| Holiday mode | Per device | hm1-hm8 | Holiday mode program selection |

### Sensor Entities

| Entity | State | Key Attributes |
|--------|-------|----------------|
| Notifications | Notification list | -- |
| DHW (per circuit) | Current temperature | operationMode, currentTemperatureLevel, charge, chargeRemainingTime, singleChargeSetpoint, temperature per level |
| Heating circuit (per HC) | Current mode | currentSuWiMode, heatCoolMode, roomTemp, actualHumidity, manualRoomSetpoint, currentRoomSetpoint, coolingRoomTempSetpoint |
| Heat source | Type | numberOfStartsCh, numberOfStartsDhw, numberOfStartsTotal, returnTemperature, actualSupplyTemperature, actualModulation, outputProduced, eheater, compressor, totalWorkingTime, totalConsumptionEheater, totalConsumptionCompressor, totalConsumptionOutputProduced |
| Ventilation (if present) | Fan level | Operation mode, exhaust fan level |
| Outdoor temperature | Temperature value | -- |

### Fan Entity (if ventilation zones exist)

One fan entity per ventilation zone.

| Feature | Values |
|---------|--------|
| Preset modes | Device-reported allowed values |
| Speed levels | min, red, nom, max, dem |

## Custom Services

See [[Custom Services]] for service calls specific to DHW circuits (temperature setting, extra hot water).
