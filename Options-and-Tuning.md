# Options and Tuning

## Polling Interval

The integration polls the Bosch cloud API at a configurable interval.

| Setting | Range | Default | Location |
|---------|-------|---------|----------|
| Update interval (seconds) | 15 - 3600 | 60 | Integration Options |

### Changing the Interval

1. **Settings** > **Devices & Services**
2. Find **Bosch HomeCom**
3. Click **Configure** > **General settings**
4. Adjust the **Update interval** value
5. Click **Submit**

Saving reloads the integration, so the change applies to all devices without a restart.

### Recommended Values

| Use Case | Interval | Notes |
|----------|----------|-------|
| Active AC control | 15-30s | Fastest response for temperature changes |
| Heating system monitoring | 60s (default) | Good balance of responsiveness and API load |
| Passive monitoring | 300-600s | Lower API usage, suitable for logging-only setups |
| Minimal polling | 3600s | Once per hour, lowest API impact |

### Considerations

- **Lower intervals** give faster entity updates but increase network traffic and API load
- **Very low intervals** (15s) are unlikely to cause issues but provide diminishing returns since Bosch devices don't update their state that frequently
- The interval applies to **all devices** on the same config entry
- Each polling cycle refreshes tokens (for the auth provider coordinator) and fetches full device state

## Parallel Updates

Entity platform files set `PARALLEL_UPDATES` to control how many simultaneous API calls can be made:

| Platform | PARALLEL_UPDATES | Effect |
|----------|-----------------|--------|
| Climate | 1 | One command at a time |
| Fan | 1 | One command at a time |
| Sensor | 0 | Unlimited (read-only) |

This prevents race conditions when sending multiple commands to the same device.

## Token Refresh

- Tokens are refreshed automatically on each coordinator update cycle
- Only the first coordinator (the "auth provider") handles token refresh
- If a token refresh fails, the integration triggers re-authentication
- Updated tokens are persisted to the config entry immediately

## Local Network Access (K 40 RF)

**Configure** > **Local network access (K 40 RF)** sets up optional read-only LAN access for a K 40 RF gateway (not the K 30 RF). See [[K30 K40 Devices]] for the setup steps, the sensors it adds and its limitations.
