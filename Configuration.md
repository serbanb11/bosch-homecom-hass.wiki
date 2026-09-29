# Configuration

## Initial Setup

The integration is configured entirely through the Home Assistant UI. There is no YAML configuration.

### Config Flow Steps

1. **User Step** -- Enter your SingleKey ID username
2. **Browser Step** -- Enter the authorization code obtained from the browser (see [[Authentication]])
3. **Devices Step** -- Select which devices to manage (each device appears as a toggle with its device ID and type)

After completing the config flow, the integration will:
- Create one coordinator per selected device
- Register all entities for the selected device types
- Begin polling every 60 seconds (default)

## Options

After initial setup, you can adjust runtime options:

1. Navigate to **Settings** > **Devices & Services**
2. Find the **Bosch HomeCom** integration
3. Click **Configure** and pick **General settings** or **Local network access (K 40 RF)**

### Available Options

| Option | Description | Range | Default |
|--------|-------------|-------|---------|
| Update interval (seconds) | How often the integration polls the Bosch cloud API | 15 - 3600 | 60 |

Setting a lower interval gives faster updates but increases API load. Setting it too low may cause rate limiting.

### Local Network Access (K 40 RF)

Optional, read-only LAN access for a K 40 RF gateway on firmware 15.00.01 or newer (not the K 30 RF, which has no Local API). It needs the gateway address, the Login and Pass from its label, and a button press on the gateway. See [[K30 K40 Devices]].

## Reconfiguration

To add or remove devices without deleting the integration:

1. Navigate to **Settings** > **Devices & Services**
2. Find the **Bosch HomeCom** integration
3. Click the three-dot menu and select **Reconfigure**
4. Follow the authentication flow again
5. Select or deselect devices

## Re-authentication

If your tokens expire and cannot be refreshed automatically, the integration will request re-authentication:

1. A notification will appear in Home Assistant indicating re-authentication is needed
2. Click the notification or navigate to the integration
3. Follow the browser authentication flow to obtain a new code
4. The integration will resume normal operation with new tokens

## Multiple Accounts

Each SingleKey ID account is a separate config entry. Add the integration again to configure a second account.

## Removing the Integration

1. Navigate to **Settings** > **Devices & Services**
2. Find the **Bosch HomeCom** integration
3. Click the three-dot menu and select **Delete**

This removes all devices, entities, and stored credentials.
