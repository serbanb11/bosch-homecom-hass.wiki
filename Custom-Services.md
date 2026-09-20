# Custom Services

The integration registers three custom services for advanced operations that go beyond standard entity controls.

## `bosch_homecom.set_dhw_tempreture`

Set the temperature of a DHW (domestic hot water) circuit for a specific level.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `entity_id` | entity | Yes | -- | Target entity (DHW-related) |
| `level` | select | Yes | `eco` | Temperature level to set: `eco`, `high`, `low`, `manual` |
| `temperature` | number | Yes | -- | Temperature in °C (30-53, step 0.1) |

### Example

```yaml
service: bosch_homecom.set_dhw_tempreture
target:
  entity_id: water_heater.boschcom_k40_100000000_waterheater
data:
  level: "high"
  temperature: 50.0
```

### Developer Tools Example

In **Developer Tools** > **Services**:
1. Select service `bosch_homecom.set_dhw_tempreture`
2. Select your water heater entity
3. Set level to `eco`, `high`, `low`, or `manual`
4. Set temperature value
5. Click **Call Service**

---

## `bosch_homecom.set_dhw_extrahot_water`

Start or stop the extra hot water (charge) mode for a DHW circuit. This temporarily heats the water to a higher temperature.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `entity_id` | entity | Yes | -- | Target entity (DHW-related) |
| `mode` | select | Yes | `start` | `start` or `stop` |
| `duration` | number | No | 60 | Duration in minutes (60-2880, only used with `start`) |

### Example -- Start Extra Hot Water

```yaml
service: bosch_homecom.set_dhw_extrahot_water
target:
  entity_id: water_heater.boschcom_k40_100000000_waterheater
data:
  mode: "start"
  duration: 120
```

### Example -- Stop Extra Hot Water

```yaml
service: bosch_homecom.set_dhw_extrahot_water
target:
  entity_id: water_heater.boschcom_k40_100000000_waterheater
data:
  mode: "stop"
```

### Behavior

When `mode` is `start`:
1. Sets the charge duration (if provided)
2. Starts the charge

When `mode` is `stop`:
1. Stops the charge immediately (duration is ignored)

---

## `bosch_homecom.get_custom_path_service`

Query any API endpoint on a Bosch device. This is a diagnostic/advanced service that returns raw API data. It uses the first coordinator's API client.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `device_id` | string | Yes | -- | The device ID to query |
| `path` | string | Yes | -- | API resource path to fetch |

### Example

```yaml
service: bosch_homecom.get_custom_path_service
data:
  device_id: "100000000"
  path: "/resource/notifications"
```

### Response

This service returns a response object (uses `SupportsResponse.ONLY`). Call it from Developer Tools > Services with **Return response** enabled to see the raw data.

### Common Paths

| Path | Description |
|------|-------------|
| `/resource/notifications` | Device notifications |
| `/dhwCircuits` | DHW circuit data |
| `/heatingCircuits` | Heating circuit data |
| `/heatSources` | Heat source data |

> **Tip:** Use this service to explore what data your device exposes, which can help when requesting new features or debugging issues.

---

## `bosch_homecom.get_recordings_service`

Fetches `/recordings/*` endpoints (daily energy and recording data such as the emon totals or ventilation heat recovery). These are only served through the bulk endpoint, so `get_custom_path_service` returns nothing for them.

| Parameter | Required | Description |
|-----------|----------|-------------|
| `device_id` | Yes | The device id to fetch data from |
| `paths` | Yes | List of `/recordings/...` paths, each optionally with `?interval=YYYY-MM-DD`. Up to 30 per call, chunked automatically |

```yaml
service: bosch_homecom.get_recordings_service
data:
  device_id: "100000000"
  paths:
    - /recordings/heatSources/emon/total/outputProduced?interval=2026-07-06
```

---

## `bosch_homecom.get_shadow_service`

Returns the raw MQTT device shadow (`reported` / `desired`) of a Matter-commissioned AC. See [[Bacon RAC Devices]]. These devices are not REST devices, so `get_custom_path_service` cannot reach them.

| Parameter | Required | Description |
|-----------|----------|-------------|
| `device_id` | Yes | The `bacon_rac` device id (serial), e.g. `86DM-673-614317-000000` |

---

## `bosch_homecom.capture_raw_service`

Records everything Matter-commissioned ACs publish over a fixed window and returns it. Unlike `get_shadow_service` it waits rather than fetches: the channel that carries the room temperature is push-only and cannot be polled.

| Parameter | Required | Default | Description |
|-----------|----------|---------|-------------|
| `device_id` | No | all devices | Limit the capture to one device id (serial) |
| `seconds` | No | 120 | How long to listen, 5 to 2100. Devices publish about every 30 minutes, so use 2100 to be sure a sensor reading is included |

All three return a response object: call them from **Developer Tools** > **Services** with **Return response** enabled.
