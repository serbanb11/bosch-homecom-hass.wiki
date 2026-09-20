# Diagnostics

The integration includes built-in diagnostics support for troubleshooting issues and providing debug information in bug reports.

## Downloading Diagnostics

1. Navigate to **Settings** > **Devices & Services**
2. Find the **Bosch HomeCom** integration
3. Click on the integration entry
4. Click the three-dot menu and select **Download diagnostics**
5. A JSON file will be downloaded

## What's Included

The diagnostics output contains:

### Configuration Info (redacted)

Sensitive fields are automatically redacted:
- `username` -- redacted
- `password` -- redacted
- `code` -- redacted
- `token` -- redacted
- `refresh` -- redacted
- `local_token` and `local_host` (K 40 RF local access) -- redacted. The local token never expires, so this matters

Non-sensitive fields (like `devices` selections) are included.

### Device Data

For each coordinator/device:

| Field | Description |
|-------|-------------|
| `devices` | Device info (type, ID) |
| `firmwares` | Firmware version |
| `notifications` | Current notifications |
| `stardard_functions` | Standard functions (RAC only) |
| `advanced_functions` | Advanced functions (RAC only) |
| `switch_programs` | Switch programs (RAC only) |

> **Note:** K30/K40/ICOM/WDDW2 devices will show empty lists for `stardard_functions`, `advanced_functions`, and `switch_programs` since those are RAC-specific fields.

## Using Diagnostics for Bug Reports

When filing a [GitHub issue](https://github.com/serbanb11/bosch-homecom-hass/issues):

1. Download the diagnostics file
2. Review it to ensure no sensitive information remains (the integration redacts credentials, but double-check)
3. Attach the file to your issue
4. Include:
   - Your device type (RAC, K30, K40, ICOM, RRC2, WDDW2)
   - The specific issue you're experiencing
   - Relevant Home Assistant log entries

## Combining with Debug Logs

For a complete picture, combine diagnostics with debug logging:

```yaml
logger:
  logs:
    custom_components.bosch_homecom: debug
    homecom_alt: debug
```

This gives both the current device state (diagnostics) and the sequence of events leading to an issue (logs).
