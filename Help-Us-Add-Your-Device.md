# Help Us Add Your Device

Some Duux devices are known to exist — either from user reports or integration logs — but we don't yet have the full `/smarthome/sensor` API response for them. Without this data we can't properly add support for the device in the integration.

If you own one of the devices listed below, please open a GitHub issue with the full JSON from the `/smarthome/sensor` endpoint. The [Getting Your Sensor Data from the API](Getting-Your-Sensor-Data-from-the-API) wiki page explains how to get this.

When opening the issue, please include:

- The full JSON response from the `/smarthome/sensor` endpoint (redact your `deviceId`, `sensor`, and `pluginUid` values)
- Your device's firmware version if visible in the Duux app

---

## Devices we're missing data for

### DUUX Whisper Flex (original)

| Field | Value |
|---|---|
| `type` | `26` |
| `sensorTypeId` | `36` |

This device has been reported in [GitHub issue #46](https://github.com/SSmale/Duux-Home-Assistant/issues/46) but we have not yet received the full API JSON. If you own this device, please comment on that issue or open a new one with the data.

---

If your device is not listed here but is also not showing up correctly in the integration, please open a [Device not recognised](https://github.com/SSmale/Duux-Home-Assistant/issues/new) issue and include your full `/smarthome/sensor` JSON.
