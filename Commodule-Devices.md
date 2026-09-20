# Commodule Devices (Bosch Wallbox)

This page covers Bosch EV chargers connected through the HomeCom Easy app, listed by the integration as device type `commodule`.

## Tested Models

- Wallbox 7000i

## Entities Created

Entities are created **per charge point** the wallbox reports (for example `cp1`), plus one network sensor per wallbox.

### Sensor Entities

| Entity | Unit / values | Description |
|--------|---------------|-------------|
| Wallbox State | `available`, `authenticated`, `preparing`, `locked`, `charging`, `suspendedev`, `suspendedevse`, `init`, `faulted`, `limited`, `phaseswitch` | Charge point state |
| Wallbox Power | W | Current charging power |
| Wallbox Energy Total | kWh, total increasing | Lifetime energy counter, usable in the energy dashboard |
| Wallbox Temperature | °C | Wallbox temperature |
| Wallbox Phases | -- | Number of phases in use |
| Wallbox Phase (one per reported phase reading) | -- | Per-phase value, with the remaining fields of that reading as attributes |
| Wallbox Charge Log | Timestamp | Start of the last charge session |

**Charge Log attributes** (last session): `energy`, `begin`, `end`, `plugged`, `unplugged`, `session_duration`, `charging_duration`, `cost_total`, `cost_unit`, `cost_currency`, `meter_begin`, `meter_end`, and, when the wallbox reports a solar split, `solar_energy`, `grid_energy`, `solar_saving`.

The state is the session start time rather than its energy so that it changes whenever a new session is logged, even if two sessions delivered the same energy. That makes it a reliable automation trigger.

### Switch Entities

| Entity | Description |
|--------|-------------|
| Wallbox Locked | Lock or unlock the charge point |
| Wallbox Auth | Require authentication before charging |
| Wallbox RFID Secure | Require a known RFID card |

### Select Entity

| Entity | Options | Description |
|--------|---------|-------------|
| Charging Strategy | `default`, `solar-eco` | Only created if the charge point reports allowed values |

### Number Entities

| Entity | Range | Description |
|--------|-------|-------------|
| Electricity Price | -- | Price the wallbox uses to compute session cost |
| Charging Limit | 6 to 16 A, step 1 | Maximum charging current |

### Button Entities

| Entity | Description |
|--------|-------------|
| Authenticate Charging | Authenticate on the charge point |
| Start Charging | Start charging |
| Pause Charging | Pause charging |

All three send the **Wallbox label** configured in the integration options as the name of the requester, see below.

### Binary Sensor

| Entity | Description |
|--------|-------------|
| Wallbox Network | On when the wallbox reports its Ethernet or Wi-Fi interface as connected |

## Options

**Settings** > **Devices & Services** > **Bosch HomeCom** > **Configure** > **General settings**:

| Option | Default | Description |
|--------|---------|-------------|
| Wallbox label | `Wallbox` | The name sent to the wallbox with the authenticate, start and pause commands |

## Example: Notify When a Charge Session Ends

```yaml
automation:
  - alias: "Wallbox session finished"
    trigger:
      - platform: state
        entity_id: sensor.YOUR_WALLBOX_CHARGE_LOG
    action:
      - service: notify.notify
        data:
          message: >
            Charged {{ state_attr('sensor.YOUR_WALLBOX_CHARGE_LOG', 'energy') }} kWh,
            cost {{ state_attr('sensor.YOUR_WALLBOX_CHARGE_LOG', 'cost_total') }}
            {{ state_attr('sensor.YOUR_WALLBOX_CHARGE_LOG', 'cost_currency') }}
```

Replace the entity id with your own; the unit of `energy` is whatever the wallbox reports for the session.
