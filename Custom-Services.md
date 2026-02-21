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
