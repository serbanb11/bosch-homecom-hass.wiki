# Entities Reference

Complete reference of all entities created by the integration, organized by platform and device type.

## Climate

| Device Types | Entity Class | Translation Key | Features |
|-------------|-------------|-----------------|----------|
| RAC | `BoschComRacClimate` | `ac` | Temperature, temperature range, fan mode, preset mode, swing, horizontal swing, turn on/off |
| K30, K40, ICOM, RRC2 | `BoschComK40Climate` | `hc` | Temperature, preset mode (away) |

**RAC Climate** -- One per device. Full AC control with 6 HVAC modes, 5 fan speeds, and swing control.

**K40 Climate** -- One per heating circuit (`hc1`, `hc2`, etc.). Shows room temperature, humidity, and heating/cooling action derived from summer/winter mode.

## Fan

| Device Types | Entity Class | Translation Key | Features |
|-------------|-------------|-----------------|----------|
| K30, K40, ICOM | `BoschComDhwFan` | `ventilation` | Preset mode, turn on/off |

One per ventilation zone. Speed levels: min, red, nom, max, dem. Only created when ventilation data is present in the coordinator.

## Select

### RAC Selects

| Entity Class | Translation Key | Description |
|-------------|-----------------|-------------|
| `BoschComSelectAirflowHorizontal` | `airflow_horizontal` | Horizontal vane position |
| `BoschComSelectAirflowVertical` | `airflow_vertical` | Vertical vane position |
| `BoschComSelectProgram` | `program` | Active switch program |

Only created if the device reports the corresponding capability in `stardard_functions` or `switch_programs`.

### K30/K40/ICOM/RRC2 Selects

| Entity Class | Translation Key | Scope | Description |
|-------------|-----------------|-------|-------------|
| `BoschComSelectDhwOperationMode` | `dhw_operation_mode` | Per DHW circuit | DHW operation mode |
| `BoschComSelectDhwCurrentTemp` | `dhw_current_temp` | Per DHW circuit | DHW temperature level |
| `BoschComSelectHcOperationMode` | `hc_operation_mode` | Per heating circuit | HC operation mode (off/manual/auto) |
| `BoschComSelectHcSuwiMode` | `hc_suwi_mode` | Per heating circuit | Summer/winter setting; reads and writes `suWiSwitchMode`, falling back to `currentSuWiMode` |
| `BoschComSelectHcHeatcoolMode` | `hc_heatcool_mode` | Per heating circuit | Heat/cool mode |
| `BoschComSelectAwayMode` | `away_mode` | Per device | Away mode on/off |
| `BoschComSelectHolidayMode` | `holiday_mode` | Per device | Holiday mode program |

Each select entity is only created if the corresponding data field is non-null in the coordinator data.

## Sensor

### Notification Sensors (all device types)

| Device Types | Entity Class | Description |
|-------------|-------------|-------------|
| RAC | `BoschComSensorNotificationsRac` | Device notifications |
| K30, K40, ICOM, RRC2 | `BoschComSensorNotificationsK40` | Device notifications |
| WDDW2 | `BoschComSensorNotificationsWddw2` | Device notifications |

### K30/K40/ICOM/RRC2 Sensors

| Entity Class | Scope | State | Key Attributes |
|-------------|-------|-------|----------------|
| `BoschComSensorDhw` | Per DHW circuit | Current temp | operationMode, currentTemperatureLevel, charge, chargeRemainingTime, singleChargeSetpoint, temp levels |
| `BoschComSensorHc` | Per heating circuit | Current mode | currentSuWiMode, heatCoolMode, roomTemp, actualHumidity, manualRoomSetpoint, currentRoomSetpoint |
| `BoschComSensorHs` | Per heat source | Type | numberOfStarts (ch/dhw/total), temperatures, modulation, output, eheater, compressor, consumption totals |
| `BoschComSensorVentilation` | Per ventilation zone | Fan level | Operation mode |
| `BoschComSensorSolarCircuit` | Per solar circuit and reading (K30, K40) | Collector / tank / tank bottom / max cylinder temperature, solar yield (kWh) | -- |
| `BoschComLocalSensor` | Per gateway with local access (K30, K40) | Local-only readings, see [[K30 K40 Devices]] | -- |
| `BoschComLocalSourceSensor` | Per gateway with local access | `both` / `local` / `cloud` | -- |
| Outdoor temperature | Per device | Temperature | -- |
| `BoschComDerivedDeltaTSensor` | Per heat source | Delta T | Derived from supply - return temperature |

### WDDW2 Sensors (descriptor-based)

| Key | Name | Device Class | Unit | State Class |
|-----|------|-------------|------|-------------|
| `operation_mode` | DHW Operation Mode | -- | -- | -- |
| `air_box_temperature` | Air Box Temperature | Temperature | °C | measurement |
| `inlet_temperature` | DHW Inlet Temperature | Temperature | °C | measurement |
| `outlet_temperature` | DHW Outlet Temperature | Temperature | °C | measurement |
| `water_flow` | DHW Water Flow | -- | -- | measurement |
| `heat_source_starts` | Heat Source Starts | -- | -- | total_increasing |

## Switch

| Device Types | Entity Class | Translation Key | Description |
|-------------|-------------|-----------------|-------------|
| RAC | `BoschComSwitchAirPurification` | `plasmacluster` | Plasmacluster air purification on/off |

Only created if the device reports `airPurificationMode` in `advanced_functions`.

## Water Heater

| Device Types | Entity Class | Translation Key | Features |
|-------------|-------------|-----------------|----------|
| K30, K40, ICOM, RRC2 | `BoschComK40WaterHeater` | -- | Operation mode |
| WDDW2 | `BoschComWddw2WaterHeater` | `dhw` | Operation mode, target temperature |

**K40 Water Heater** -- One per device. Supports operation modes: Eco+, Eco, Comfort, Program, Off.

**WDDW2 Water Heater** -- One per DHW circuit. Supports operation modes (from device) and target temperature with configurable min/max.

## Unique ID Format

All entities follow the pattern: `{device_id}-{field}-{suffix}`

Examples:
- Climate: `{device_id}-hc1`
- Select: `{device_id}-hc1-suwi`
- Sensor: `{device_id}-dhw1`
- Fan: `{device_id}-vent1-fan`
