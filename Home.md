# Bosch HomeCom Easy - Home Assistant Integration

A Home Assistant custom component for controlling Bosch HomeCom Easy-connected appliances via cloud polling.

This integration communicates with Bosch appliances through the HomeCom Easy cloud API using SingleKey ID authentication. It supports air conditioning units, boilers, heat pumps, thermostats, and water heaters.

**Current version:** see the [latest release](https://github.com/serbanb11/bosch-homecom-hass/releases/latest)
**IoT class:** Cloud Polling, with optional read-only local network access for K 40 RF gateways (see [[K30 K40 Devices]])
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
- [[Commodule Devices]] - Bosch Wallbox EV chargers
- [[Bacon RAC Devices]] - Matter-commissioned air conditioners, including Midea-based units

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
| Commodule | Bosch Wallbox | Wallbox 7000i |
| bacon_rac | Matter-commissioned AC | Climate 3000i/5000i/6000i/7000i, including Midea-based units |

> **Note:** Midea-based ACs commissioned over Matter are supported as `bacon_rac` devices. Air purifiers are not supported.

## Quick Links

- [GitHub Repository](https://github.com/serbanb11/bosch-homecom-hass)
- [Issue Tracker](https://github.com/serbanb11/bosch-homecom-hass/issues)
- [HACS](https://hacs.xyz/)
