# Template Sensors

Many useful values from the Bosch integration are exposed as sensor attributes rather than standalone sensors. Use Home Assistant template sensors to extract these into individual entities for dashboards, automations, and energy tracking.

## Heat Source Attribute Templates

### Supply Temperature

```yaml
template:
  - sensor:
      - name: "Boiler Supply Temperature"
        unit_of_measurement: "°C"
        device_class: temperature
        state_class: measurement
        state: >
          {{ state_attr('sensor.boschcom_k40_<your-id>_heat_source', 'actualSupplyTemperature') | replace('C', '') | float }}
        availability: >
          {{ states('sensor.boschcom_k40_<your-id>_heat_source') not in ['unknown','unavailable','none',''] }}
```

### Return Temperature

```yaml
template:
  - sensor:
      - name: "Boiler Return Temperature"
        unit_of_measurement: "°C"
        device_class: temperature
        state_class: measurement
        state: >
          {{ state_attr('sensor.boschcom_k40_<your-id>_heat_source', 'returnTemperature') | replace('C', '') | float }}
        availability: >
          {{ states('sensor.boschcom_k40_<your-id>_heat_source') not in ['unknown','unavailable','none',''] }}
```

### Total Working Time (in hours)

```yaml
template:
  - sensor:
      - name: "Boiler Total Working Time"
        unit_of_measurement: "h"
        state: >
          {{ state_attr('sensor.boschcom_k40_<your-id>_heat_source', 'totalWorkingTime') | replace('s', '') | float / 3600 }}
        availability: >
          {{ states('sensor.boschcom_k40_<your-id>_heat_source') not in ['unknown','unavailable','none',''] }}
```

## Energy Consumption Templates

These templates are useful for tracking energy consumption in the Home Assistant Energy dashboard.

### E-Heater Consumption

```yaml
template:
  - sensor:
      - name: "Heat Pump E-Heater Consumption"
        unit_of_measurement: "kWh"
        device_class: energy
        state_class: total_increasing
        state: >
          {{ states('sensor.warmepumpe_heat_source') | float(0)
              if state_attr('sensor.warmepumpe_heat_source','totalConsumptionEheater') is none
              else state_attr('sensor.warmepumpe_heat_source','totalConsumptionEheater') | float(0)
          }}
```

### Compressor Consumption

```yaml
template:
  - sensor:
      - name: "Heat Pump Compressor Consumption"
        unit_of_measurement: "kWh"
        device_class: energy
        state_class: total_increasing
        state: >
          {{ states('sensor.warmepumpe_heat_source') | float(0)
              if state_attr('sensor.warmepumpe_heat_source','totalConsumptionCompressor') is none
              else state_attr('sensor.warmepumpe_heat_source','totalConsumptionCompressor') | float(0)
          }}
```

### Output Produced

```yaml
template:
  - sensor:
      - name: "Heat Pump Output Produced"
        unit_of_measurement: "kWh"
        device_class: energy
        state_class: total_increasing
        state: >
          {{ state_attr('sensor.warmepumpe_heat_source','totalConsumptionOutputProduced') | float(0) }}
```

## Tips

- Replace `<your-id>` with your actual device ID
- The sensor entity names depend on your device type and ID -- check **Developer Tools** > **States** for the exact entity IDs
- Use `device_class: energy` and `state_class: total_increasing` for sensors that should appear in the Energy dashboard
- The `availability` template prevents errors when the sensor is temporarily unavailable
