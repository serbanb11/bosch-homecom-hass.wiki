# Lovelace Cards

Example dashboard configurations for Bosch HomeCom devices.

## RAC (Air Conditioning) -- Mini Climate Card

This example uses the [mini-climate](https://github.com/artem-sedykh/mini-climate-card) custom card with a vertical stack.

```yaml
type: custom:vertical-stack-in-card
cards:
  - type: custom:mini-climate
    name: status
    entity: climate.ac_clima
    group: "yes"
    secondary_info: hvac-mode
    hide_current_temperature: true
    temperature:
      unit: °C
      round: 1
      source:
        entity: sensor.snzb_02_temperature
    indicators:
      power:
        icon: mdi:air-filter
        hide: |
          (climate_entity) => climate_entity.hvac_modes != "off"
        source:
          values:
            "on": plasmacluster on
            "off": plasmacluster off
          entity: switch.ac_plasmacluster
          mapper: value => this.source.values[value]
        tap_action:
          action: call-service
          service: switch.toggle
          service_data:
            entity_id: switch.ac_plasmacluster
      notification:
        source:
          hide: |
            (value) => value !== 'on'
          entity: text.ac_notifications
          mapper: "value => ((value === '[]' | value === '{}') ? '': '!')"
    buttons:
      preset_mode:
        type: dropdown
        icon: mdi:leaf
        state:
          attribute: preset_mode
        source:
          none: none
          boost: boost
          eco: eco
        change_action: >
          (selected, state, entity) => this.call_service('climate',
          'set_preset_mode', { entity_id: entity.entity_id, preset_mode:
          selected })
      vertical:
        icon: mdi:pan-vertical
        type: dropdown
        state:
          entity: select.ac_vertical
        source:
          auto: auto
          angle1: upper
          angle2: up
          angle3: center
          angle4: low
          angle5: lower
          swing: swing
        change_action: >
          (selected, state, entity) => this.call_service('select',
          'select_option', { entity_id: entity.entity_id, option: selected })
      horizontal:
        icon: mdi:pan-horizontal
        type: dropdown
        state:
          entity: select.ac_horizontal
        source:
          center: center
          left: right
          right: left
          swing: swing
        change_action: >
          (selected, state, entity) => this.call_service('select',
          'select_option', { entity_id: entity.entity_id, option: selected })
      program:
        icon: mdi:fan-clock
        type: dropdown
        state:
          entity: select.ac_program
        source:
          "off": "off"
          program2: cooling
          program1: heating
        change_action: >
          (selected, state, entity) => this.call_service('select',
          'select_option', { entity_id: entity.entity_id, option: selected })
```

### Required Custom Cards

- [mini-climate-card](https://github.com/artem-sedykh/mini-climate-card)
- [vertical-stack-in-card](https://github.com/ofekashery/vertical-stack-in-card) (optional, for grouping)

## K30/K40 -- Basic Climate Card

Standard Home Assistant thermostat card for heating circuits:

```yaml
type: thermostat
entity: climate.boschcom_k40_100000000_hc1
features:
  - type: climate-hvac-modes
    hvac_modes:
      - auto
      - "off"
  - type: climate-preset-modes
    preset_modes:
      - none
      - away
```

## K30/K40 -- Water Heater Card

```yaml
type: entities
entities:
  - entity: water_heater.boschcom_k40_100000000_waterheater
  - entity: select.boschcom_k40_100000000_dhw1
  - entity: select.boschcom_k40_100000000_dhw1_temp
  - entity: sensor.boschcom_k40_100000000_dhw1
```

## Sensor Attributes Card

Display heat source attributes using a custom attributes card or entities card with secondary info:

```yaml
type: entities
title: Heat Source
entities:
  - entity: sensor.boschcom_k40_100000000_heat_source
    type: attribute
    attribute: actualSupplyTemperature
    name: Supply Temperature
  - entity: sensor.boschcom_k40_100000000_heat_source
    type: attribute
    attribute: returnTemperature
    name: Return Temperature
  - entity: sensor.boschcom_k40_100000000_heat_source
    type: attribute
    attribute: actualModulation
    name: Modulation
```

> **Note:** Replace entity IDs with your actual device-specific entity IDs. Check **Developer Tools** > **States** for the correct names.
