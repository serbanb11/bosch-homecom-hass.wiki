# Troubleshooting

## Authentication Issues

### "Cannot connect to Bosch servers"

**Cause:** The authorization code is invalid, expired, or the Bosch API is unreachable.

**Solutions:**
- Generate a fresh authorization code -- codes are single-use and expire quickly
- Use a private/incognito browser window to avoid session conflicts
- Verify you copied only the `code` value (not the full URL or other parameters)
- The code should end in `-1`
- Check your internet connection

### Re-authentication Required

**Cause:** Access and refresh tokens have both expired.

**Solutions:**
- Click the re-authentication notification in Home Assistant
- Follow the browser authentication flow again to obtain a new code
- If re-authentication repeatedly fails, delete and re-add the integration

### "No devices found"

**Cause:** The account has no devices registered, or the API returned an empty device list.

**Solutions:**
- Verify devices are visible in the Bosch HomeCom Easy mobile app
- Try again -- the API may have had a temporary issue
- Ensure your SingleKey ID account is the same one linked to your devices

## Entity Issues

### Entities Show "Unknown" or "Unavailable"

**Cause:** The device is offline, the API returned incomplete data, or a field is `None`.

**Solutions:**
- Check that your Bosch device is powered on and connected to the internet
- Check the HomeCom Easy app to verify the device is online
- Wait for the next polling cycle (default 60 seconds)
- Check Home Assistant logs for API errors

### One Device Is Offline

Since v1.4.5 a device that does not answer at startup is skipped with a warning and the others are set up normally. The skipped device keeps being polled and the integration reloads itself once it answers, which creates its entities. Before that, one unreachable unit (for example a RAC answering every endpoint with `406`) stopped the whole entry from loading ([#180](https://github.com/serbanb11/bosch-homecom-hass/issues/180)).

### A Select Reverts After Changing It

A write the Bosch gateway refuses now raises an error in Home Assistant instead of silently reverting on the next poll (`homecom_alt` 1.7.3+). For the heating circuit summer/winter select specifically, see [[K30 K40 Devices]].

### Entities Briefly Keep an Old Value

K30/K40 and ICOM hold a field the cloud stopped delivering at its last known value for 15 minutes before showing it as unknown. See [[K30 K40 Devices]].

### Missing Entities

**Cause:** Some entities are only created if the device reports the corresponding capability.

**Details:**
- **Plasmacluster switch** -- Only created if `airPurificationMode` exists in `advanced_functions`
- **Airflow selects** -- Only created if `airFlowHorizontal`/`airFlowVertical` exist in `stardard_functions`
- **Program select** -- Only created if `activeProgram` exists in `switch_programs`
- **DHW/HC selects** -- Only created if the corresponding data field is non-null
- **Fan entities** -- Only created if ventilation zones are present
- **Heat source sensors** -- Only created if heat source data is present
- **Solar thermal sensors** -- Only created if the system has a solar circuit, and only for the readings the device serves
- **Local-only sensors** -- Only created for a K 40 RF gateway with local network access configured (the K 30 RF has no Local API)

### Entities Not Updating

**Solutions:**
- Check the polling interval in integration options
- Verify the integration is not in a re-authentication state
- Check Home Assistant logs for `UpdateFailed` errors
- Try reloading the integration from **Settings** > **Devices & Services**

## Local Network Access (K 40 RF)

| Symptom | Cause |
|---------|-------|
| "Cannot reach the gateway" on the first setup | The read port `9443` does not listen until a first token exists, and the gateway drops traffic to closed ports, so it looks like a firewall problem. Token requests go to `9442` |
| "Needs proof you are next to it" | Press WLAN + Wireless together for one second and submit within five minutes |
| "Cannot store another token" | The gateway's token store is full. Revoke an unused token (see the [Bosch API docs](https://github.com/bosch-home-comfort/api-docs)) |
| Local sensors unavailable, everything else fine | The gateway stopped answering on the LAN (address changed, firmware below 15.00.01). Check the **Data source** sensor: `cloud` means only the cloud delivered |
| Nothing changed after saving local access | Fixed in v1.5.0, which reloads the integration on save |

## API Errors

### "504" Timeout on Firmware Request

**Behavior:** The integration logs a warning and sets firmware to "unknown". This is non-fatal -- the integration continues to work.

**Cause:** The Bosch API timed out when fetching firmware info for a specific device.

### `ApiError` / `UpdateFailed`

**Cause:** The Bosch cloud API returned an error during a data update.

**Solutions:**
- This is usually transient -- the coordinator will retry on the next polling cycle
- If persistent, check the Bosch HomeCom Easy app for device issues
- Check Home Assistant logs for the specific error message

### `InvalidSensorDataError`

**Cause:** The API returned malformed or unexpected sensor data.

**Solutions:**
- Usually transient -- will resolve on the next successful poll
- If persistent, file a [GitHub issue](https://github.com/serbanb11/bosch-homecom-hass/issues) with your device type and the error details

## Logging

Enable debug logging to get detailed information:

### Via configuration.yaml

```yaml
logger:
  default: warning
  logs:
    custom_components.bosch_homecom: debug
    homecom_alt: debug
```

### Via Developer Tools

1. **Developer Tools** > **Services**
2. Call `logger.set_level` with:
   ```yaml
   service: logger.set_level
   data:
     custom_components.bosch_homecom: debug
     homecom_alt: debug
   ```

Debug logs will show:
- Token refresh details (old/new tokens)
- API request/response data
- Coordinator update cycles
- Entity state changes

## Common Log Messages

| Message | Meaning |
|---------|---------|
| `Firmware request for X timed out (504)` | Non-fatal timeout, firmware set to "unknown" |
| `Coordinator not found for entity X` | Service call targeted an entity whose coordinator doesn't exist |
| `No valid credentials provided` | Config entry is missing token or refresh token |
| `Device_Id: X, old_refresh_token: Y, new_refresh_token: Z` | Token was refreshed (debug level) |
