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
| HC summer/winter mode | Per heating circuit | Device-reported allowed values | Summer/winter setting (see below) |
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
| Solar thermal (per solar circuit, if a collector is installed) | One sensor per reading | Collector temperature, solar yield (kWh, usable in the energy dashboard), tank temperature, tank bottom temperature, max cylinder temperature. Only the readings the device serves are created |

### Fan Entity (if ventilation zones exist)

One fan entity per ventilation zone.

| Feature | Values |
|---------|--------|
| Preset modes | Device-reported allowed values |
| Speed levels | min, red, nom, max, dem |

### Summer/winter select

The select reads and writes `suWiSwitchMode`, the summer/winter **setting**. `currentSuWiMode` only reports the mode the controller is currently in and is read-only; up to v1.4.4 the select wrote to it, the gateway refused the write and the option silently reverted on the next poll ([#170](https://github.com/serbanb11/bosch-homecom-hass/issues/170)).

- If the gateway does not expose `suWiSwitchMode`, the select falls back to `currentSuWiMode` unless that is flagged read-only, in which case no select is created
- The mode the controller is in stays visible as the `currentSuWiMode` attribute of the heating circuit sensor
- A write the gateway refuses now raises an error in Home Assistant instead of failing silently (`homecom_alt` 1.7.3+)

## Local Network Access (K 40 RF)

Since v1.5.0 a K 40 RF gateway on firmware **15.00.01 or newer** can also be read over the LAN, using the [Local API published by Bosch](https://github.com/bosch-home-comfort/api-docs). Thanks to [SchnitzelKopf](https://github.com/SchnitzelKopf) for implementing and testing it against real hardware.

It is optional, configured per gateway, and **read-only**: the Local API has no write support, no `operationMode` resource and no per-level DHW setpoints, so it supplements the cloud and never replaces it. OAuth, device discovery and every control still use the cloud.

### Supported products

As listed by Bosch in the [Local API documentation](https://github.com/bosch-home-comfort/api-docs/blob/main/docs/README.md):

| Product | Brand-specific names | What you can do |
|---------|----------------------|-----------------|
| K 40 RF / MX400 | Bosch Connect-Key K 40 RF, Buderus MX400, and K 40 RF for IVT, Vulcano, and Worcester | Read data from your connected heating system over your local network. |

The integration offers local access for gateways it lists as `k40`. It has been verified on a Bosch Connect-Key K 40 RF on firmware 15.00.01; the other brands use the same gateway but have not been tested here, so reports are welcome.

> **Not for the K 30 RF.** The K 30 has no Local API: it has a single button, no blue LED, and Bosch's *Local API access* document (6721127216) lists only the K 40 RF and MX400 as applicable variants. A token request from a K 30 fails with "gateway not reachable" ([#186](https://github.com/serbanb11/bosch-homecom-hass/issues/186)), so the options step does not offer K 30 gateways.

### Setup

1. **Settings** > **Devices & Services** > **Bosch HomeCom** > **Configure** > **Local network access (K 40 RF)**
2. With more than one K30/K40 gateway, pick the gateway
3. On the gateway, press the **WLAN** and **Wireless** buttons together for about one second. The LEDs blink blue and the gateway accepts a token request for five minutes
4. Enter the gateway hostname or IP address and the **Login** and **Pass** from the gateway label (hyphens in Pass are removed for you) and submit

The integration stores the token, reloads, and starts reading the gateway. To turn it off, open the same step and tick **Remove local access for this gateway**; the token is revoked on the gateway as well.

| Error | Meaning |
|-------|---------|
| Needs proof you are next to it | The button press is missing or older than five minutes |
| Rejected the Login or Pass | Check both against the label |
| Cannot store another token | The gateway's token store is full; revoke an unused token |
| Cannot reach the gateway | Check the address. The read port (`9443`) only opens once a first token exists; the token port is `9442` |

### Local-only sensors

These do not exist in the cloud API. The less commonly useful ones are disabled by default. They follow the **gateway**, not the cloud, so they keep updating through a cloud outage and go unavailable only when the gateway stops answering.

| Sensor | Local resource |
|--------|----------------|
| Compressor power | `/heatSources/compressor/powerElecActual` |
| Electric heater power | `/heatSources/eHeater/powerElecActual` |
| Hot gas / suction gas / compressor temperature | `/heatSources/hs1/refrigerant/*` |
| High / low pressure temperature | `/heatSources/hs1/refrigerant/*` |
| Condenser supply temperature | `/heatSources/hs1/supplyFlowCondenserTemp` |
| Compressor speed | `/heatSources/hs1/refrigerant/compressorActualSpeed` |
| Outdoor unit fan speed | `/heatSources/hs1/oduFanSpeed` |
| Pump volume flow | `/heatSources/hs1/pumpVolumeFlow` |
| Heating / hot water starts | `/heatSources/hs1/numberOfStarts` |
| Heating / hot water runtime | `/heatSources/hs1/workingTime` |
| Data source (diagnostic) | `both`, `local` or `cloud`: which transport delivered the last refresh |

### Behaviour during a cloud outage

While the cloud update fails but the gateway answers locally, the appliance is demonstrably reachable, so cloud-backed entities keep their last values for up to 5 refreshes (about 5 minutes at the default interval) instead of going unavailable. After that they go unavailable so staleness stays bounded.

### Limitations

- Only `hs1`, `dhw1` and `hc1` are read; multi-circuit and cascade systems are not enumerated
- Verified on a Bosch Connect-Key K 40 RF with firmware 15.00.01; the Buderus MX400 and the IVT, Vulcano and Worcester variants are untested
- The gateway certificate cannot be verified by hostname, so the connection is encrypted but the gateway's identity is not checked. Use it on a trusted network
- The token never expires. It is redacted from diagnostics
- A resource the gateway answers `404` for is tried again after an hour (`homecom_alt` 1.8.1+)
- A gateway set up before v1.5.0 has no stored token id, so its old token is only revoked the next time local access is set up again

## Fields the Cloud Stops Delivering

The Bosch cloud sometimes answers normally while single fields (for example the DHW operation mode or the per-level setpoints) come back empty ([#182](https://github.com/serbanb11/bosch-homecom-hass/issues/182)). Since v1.5.0, K30/K40 and ICOM serve such a field from its last known value for **15 minutes**, then pass the empty value on, so an entity does not flip to unknown for a short cloud hiccup but a longer problem still becomes visible. Notifications are never held.

## Custom Services

See [[Custom Services]] for service calls specific to DHW circuits (temperature setting, extra hot water).
