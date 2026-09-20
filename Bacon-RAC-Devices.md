# Bacon RAC Devices (Matter-commissioned ACs)

This page covers air conditioners that were added to the HomeCom Easy app **over Matter** (serial numbers like `86DM-…`), including the Midea-based Climate 3000i / 5000i / 6000i / 7000i units. The integration lists them as device type `bacon_rac`.

They are a different kind of device from the ones on [[RAC Devices]]: they do not appear in the normal HomeCom device list and are not reached over the REST API. Bosch manages them through a separate backend ("bacon"), and the integration talks to it over a cloud **MQTT device shadow**. Air purifiers on the same backend are not supported.

## How It Differs From Other Devices

| | Other devices | `bacon_rac` |
|---|---|---|
| Transport | REST, polled | MQTT over WebSocket, **pushed** |
| State updates | Every polling interval | Immediately when the unit reports a change. The polling interval only acts as keep-alive and reconnect |
| Session | OAuth token per request | The access token is the MQTT password, so the session is renewed about 10 minutes before the token expires (roughly hourly) |
| Room temperature | Part of the state | Arrives on a separate push-only channel, about every 30 minutes |

## Account Requirement

> **Use a dedicated SingleKey ID account for Home Assistant.** SingleKey allows only one active session per account, so logging into the HomeCom Easy app with the same account logs Home Assistant out. Create a second account, share the devices with it from the app, and use that account in Home Assistant. Other device types are unaffected.

Setup is otherwise the same as for every device, see [[Authentication]] and [[Configuration]]. The device is named after the title you gave it in the app.

## Entities Created

### Climate Entity

| Feature | Values |
|---------|--------|
| HVAC modes | Off, Cool, Heat, Auto, Dry, Fan only |
| Fan modes | The speeds the unit declares; otherwise auto, quiet, low, medium, high, turbo |
| Swing | Vertical and horizontal, each on / off |
| Target temperature | Range and step the unit declares; otherwise 16 to 30 °C |
| Current temperature | The last room temperature the unit pushed |

The offered controls follow the unit's **current mode**. The unit publishes which fields it accepts right now, so the target temperature disappears in fan-only mode, fan speed is absent while the unit is off, and a swing axis the unit does not have is never offered. Until that information has arrived the full set is shown.

### Switch Entities (comfort features)

One switch per `*Enabled` comfort feature the unit reports. Which ones exist depends on the model and firmware.

| Switch | Shadow field | Notes |
|--------|--------------|-------|
| Boost | `fullPowerEnabled` | |
| Ionizer | `ionizerEnabled` | |
| Sleep mode | `sleepEnabled` | |
| 8 °C heating | `setbackEnabled` | Frost protection, not an eco or setback mode |
| Eco | `ecoEnabled` | |
| Wind avoid me | `breezeAwayEnabled` | |
| Save+ | `savePlusEnabled` | |
| *(humanized name)* | any other `*Enabled` field | Unknown features are shown rather than dropped |

- Features are **mode-locked** by the unit. Each switch has a `writable_now` attribute; turning on a switch the unit currently has locked raises an error instead of silently doing nothing
- A switch the unit has reported once is re-created on later starts even if the unit is off and no longer lists the field, so it does not turn permanently unavailable. It shows as unknown until the unit reports it again

### Sensor Entities

| Entity | Category | Description |
|--------|----------|-------------|
| Room temperature (last reported) | Diagnostic | The last pushed room temperature, with a `measured_at` attribute so its age is visible |
| Signal quality | Diagnostic, disabled by default | `excellent`, `good`, `fair` or `poor`. The unit reports a word, not a dBm value |

### Binary Sensor

| Entity | Category | Description |
|--------|----------|-------------|
| Connectivity | Diagnostic | The unit's own online flag, with the signal quality as an attribute |

## Custom Services

Two services exist only for these devices, see [[Custom Services]]:

- `bosch_homecom.get_shadow_service` -- returns the raw device shadow (`reported` / `desired`). `get_custom_path_service` cannot reach these devices
- `bosch_homecom.capture_raw_service` -- records everything the devices publish over a window (default 120 s, max 2100 s) and returns it. Use 2100 s to be sure a room-temperature push is included, since those arrive about every 30 minutes

## Known Behaviour

- **Room temperature can be old.** It is pushed on its own schedule, not on request, and some firmware has been seen not refreshing it for a long time. Check `measured_at` on the diagnostic sensor
- **Right after a restart** the room temperature, signal quality and connectivity are unknown until the unit's next push, which can take up to half an hour
- **Feature switches while the unit is off.** Some firmware stops reporting the comfort features while off. The integration keeps the last known value, so the switches stay meaningful
- **Diagnostics** include the raw MQTT capture with serial numbers, Wi-Fi details and Matter pairing codes redacted, see [[Diagnostics]]
