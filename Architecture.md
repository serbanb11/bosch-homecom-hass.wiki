# Architecture

Technical overview of the integration's code structure and design patterns.

## Project Structure

```
custom_components/bosch_homecom/
├── __init__.py          # Entry point, coordinator creation, service registration
├── coordinator.py       # 4 DataUpdateCoordinator subclasses
├── config_flow.py       # ConfigFlow + OptionsFlow
├── const.py             # Constants, model map, sensor descriptors
├── climate.py           # RAC and K40 climate entities
├── sensor.py            # Notification, DHW, HC, heat source, ventilation sensors
├── select.py            # Airflow, program, DHW/HC mode, away/holiday selects
├── switch.py            # Plasmacluster switch (RAC only)
├── fan.py               # Ventilation fan (K30/K40/ICOM)
├── water_heater.py      # K40 and WDDW2 water heaters
├── diagnostics.py       # Config entry diagnostics
├── manifest.json        # Integration metadata
├── services.yaml        # Custom service definitions
├── strings.json         # UI strings
├── icons.json           # Entity icons
└── translations/
    └── en.json          # English translations
```

## Data Flow

```
SingleKey ID (OAuth2)
        │
        ▼
  config_flow.py ──► Config Entry (tokens, devices)
        │
        ▼
  __init__.py
    ├── Creates coordinators (one per device)
    ├── Registers custom services
    └── Forwards platform setup
        │
        ▼
  coordinator.py
    ├── Polls API every N seconds via homecom_alt
    ├── Refreshes tokens (auth provider only)
    └── Stores typed data (BHCDevice*)
        │
        ▼
  Entity files (climate.py, sensor.py, etc.)
    ├── Read state from coordinator.data
    ├── Write commands via coordinator.bhc
    └── Trigger refresh after commands
```

## Coordinator Classes

Four coordinator classes, one per device family:

| Class | Data Type | Device Types |
|-------|-----------|-------------|
| `BoschComModuleCoordinatorGeneric` | `BHCDeviceGeneric` | Unknown types (fallback) |
| `BoschComModuleCoordinatorRac` | `BHCDeviceRac` | RAC |
| `BoschComModuleCoordinatorK40` | `BHCDeviceK40` | K30, K40, ICOM, RRC2 |
| `BoschComModuleCoordinatorWddw2` | `BHCDeviceWddw2` | WDDW2 |

All coordinators share identical structure:
1. **`__init__`** -- Stores `bhc` client, device info, config entry reference
2. **`_async_update_data`** -- Refreshes token (if auth provider) → calls `bhc.async_update()` → returns typed data object
3. **Error handling** -- `ApiError`/`InvalidSensorDataError`/`RetryError` → `UpdateFailed`; `AuthFailedError` → triggers reauth

### Auth Provider Pattern

Only the first coordinator refreshes tokens. This avoids duplicate refresh calls:

```python
is_first = True
for device in filtered_devices:
    auth_provider = is_first
    is_first = False
    # auth_provider=True only for the first coordinator
```

## Entity Pattern

All entities follow the same structure:

```python
class BoschComEntity(CoordinatorEntity, PlatformEntity):
    _attr_has_entity_name = True
    _attr_should_poll = False

    def __init__(self, coordinator, field):
        super().__init__(coordinator)
        self._attr_device_info = coordinator.device_info
        self._attr_unique_id = f"{coordinator.unique_id}-{field}"
        self.set_attr()  # Populate from coordinator.data

    @callback
    def _handle_coordinator_update(self):
        self.set_attr()
        self.async_write_ha_state()

    def set_attr(self):
        # Read from self.coordinator.data and set _attr_* fields
        ...

    async def async_control_method(self, ...):
        await self.coordinator.bhc.async_api_method(...)
        await self.coordinator.async_request_refresh()
```

Key patterns:
- `set_attr()` is called in `__init__` (initial state) and `_handle_coordinator_update` (subsequent updates)
- Control methods always call `async_request_refresh()` after sending a command
- `PARALLEL_UPDATES = 1` prevents concurrent commands to the same device

## API Client Layer

The `homecom_alt` library provides:

| Class | Purpose |
|-------|---------|
| `HomeComAlt` | Factory -- creates device-specific clients, handles initial auth |
| `HomeComRac` | RAC device API |
| `HomeComK40` | K30/K40/ICOM/RRC2 device API |
| `HomeComWddw2` | WDDW2 device API |
| `HomeComGeneric` | Fallback for unknown types |
| `ConnectionOptions` | Auth configuration (token, refresh_token, code) |

Data types returned by `async_update()`:

| Type | Fields |
|------|--------|
| `BHCDeviceGeneric` | device, firmware, notifications |
| `BHCDeviceRac` | + stardard_functions, advanced_functions, switch_programs |
| `BHCDeviceK40` | + holiday_mode, away_mode, power_limitation, outdoor_temp, heat_sources, dhw_circuits, heating_circuits, ventilation |
| `BHCDeviceWddw2` | + dhw_circuits |

## Config Flow

```
async_step_user (username)
    │
    ▼
async_step_browser (auth code → token exchange)
    │
    ▼
async_step_devices (select devices → create entry)
```

Special flows:
- **Reauth**: `async_step_reauth` → `async_step_reauth_confirm` → `async_step_browser` → `async_step_devices`
- **Reconfigure**: `async_step_reconfigure` → `async_step_browser` → `async_step_devices`
- **Options**: `BoschHomeComOptionsFlowHandler.async_step_init` (update interval)

## Service Registration

Services are registered in `async_setup()` (not `async_setup_entry()`), meaning they exist once globally. They find the correct coordinator by parsing the entity ID:

```python
device_id = entity.split("_")[2]
coordinator = next(c for c in coordinators if c.device["deviceId"] == device_id)
```
