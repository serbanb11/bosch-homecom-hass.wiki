# Bosch HomeCom Easy - Home Assistant Integration

A Home Assistant custom component for controlling Bosch HomeCom Easy-connected appliances via cloud polling.

This integration communicates with Bosch appliances through the HomeCom Easy cloud API using SingleKey ID authentication. It supports air conditioning units, boilers, heat pumps, thermostats, and water heaters.

**Current version:** 1.3.22
**IoT class:** Cloud Polling
**HACS:** Supported via custom repository

---

## Wiki Contents

### Getting Started
- [[Installation]] - Install via HACS or manually
- [[Authentication]] - Obtain your SingleKey ID authorization code
- [[Configuration]] - Set up the integration in Home Assistant

### Device Guides
- [[RAC Devices]] - Residential Air Conditioning (Climate 3000i/5000i/6000i)
- [[K30 K40 Devices]] - Bosch boilers and heating systems
- [[ICOM Devices]] - Bosch heat pumps (IVT Aero Series)
- [[RRC2 Devices]] - Bosch thermostats
- [[WDDW2 Devices]] - Bosch water heaters (Hydronext)

### Reference
- [[Entities Reference]] - Complete list of all entities by device type
- [[Custom Services]] - Available service calls and their parameters
- [[Template Sensors]] - Template sensor examples for energy tracking
- [[Lovelace Cards]] - Dashboard card configurations
- [[Options and Tuning]] - Configurable options (polling interval, etc.)

### Troubleshooting
- [[Troubleshooting]] - Common issues and solutions
- [[Diagnostics]] - Using the built-in diagnostics tool

### Development
- [[Architecture]] - Code structure and design patterns
- [[Contributing]] - Development setup, testing, and contribution guidelines

---

## Supported Devices

| Device Type | Model | Tested Models |
|-------------|-------|---------------|
| RAC | Residential Air Conditioning | Climate Class 3000i, 5000i, 6000i |
| K40 | Bosch Boiler | K40 |
| K30 | Bosch Boiler | K30, Buderus Logatherm WLW 186i (MX300 module) |
| ICOM | Bosch Heat Pump | IVT Aero Series |
| RRC2 | Bosch Thermostat | RRC2 |
| WDDW2 | Bosch Water Heater | Hydronext 5700s (WiFi module 7736505449) |

> **Note:** Bosch Climate Class 3000i and 7000i models based on Midea are **not** supported.

## Quick Links

- [GitHub Repository](https://github.com/serbanb11/bosch-homecom-hass)
- [Issue Tracker](https://github.com/serbanb11/bosch-homecom-hass/issues)
- [HACS](https://hacs.xyz/)
