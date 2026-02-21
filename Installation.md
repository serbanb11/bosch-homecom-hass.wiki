# Installation

## Prerequisites

Before installing the integration, you must:

1. Have Bosch HomeCom Easy app installed on your phone
2. Have your Bosch devices configured and working in the HomeCom Easy app
3. Have a SingleKey ID account (created during HomeCom Easy app setup)

## Install via HACS (Recommended)

1. Open Home Assistant
2. Navigate to **HACS** > **Integrations**
3. Click the three-dot menu in the top right and select **Custom repositories**
4. Add the repository URL:
   ```
   https://github.com/serbanb11/bosch-homecom-hass
   ```
5. Select **Integration** as the category
6. Click **Add**
7. Search for "Bosch HomeCom" in the HACS integration list
8. Click **Download**
9. Restart Home Assistant

## Manual Installation

1. Download the latest release from the [GitHub releases page](https://github.com/serbanb11/bosch-homecom-hass/releases)
2. Copy the `custom_components/bosch_homecom` directory into your Home Assistant `config/custom_components/` directory
3. The final path should be: `config/custom_components/bosch_homecom/`
4. Restart Home Assistant

### File Structure After Installation

```
config/
  custom_components/
    bosch_homecom/
      __init__.py
      climate.py
      config_flow.py
      const.py
      coordinator.py
      diagnostics.py
      fan.py
      icons.json
      manifest.json
      select.py
      sensor.py
      services.yaml
      strings.json
      switch.py
      water_heater.py
      translations/
        en.json
```

## Adding the Integration

After installation and restart:

1. Navigate to **Settings** > **Devices & Services**
2. Click **+ Add Integration**
3. Search for "Bosch HomeCom"
4. Follow the [[Authentication]] steps to complete setup

## Updating

### Via HACS
HACS will notify you when updates are available. Click **Update** and restart Home Assistant.

### Manual Update
Replace the `custom_components/bosch_homecom/` directory with the new version and restart Home Assistant.
