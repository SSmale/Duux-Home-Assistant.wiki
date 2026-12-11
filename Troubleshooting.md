# Troubleshooting

## Login fails

1. Check your email and password at `https://app.cloudgarden.nl`.
2. If you only use the Duux mobile app with a one-time code, you need to set a password first: go to `https://app.cloudgarden.nl`, click **Forgot Password**, enter your email and set a new password.
3. Check the Home Assistant logs for the detailed error message.

## Device not found

1. Make sure the device is connected to the Duux app.
2. Check that the device is online in the Duux app.
3. Try removing and re-adding the integration.
4. Check the logs: **Settings → System → Logs**.

If your device is not in the [supported list](https://github.com/SSmale/Duux-Home-Assistant#supported-devices) but is a fan, heater or air purifier, the integration tries to set it up automatically and logs a warning with the device details. Please [report it](https://github.com/SSmale/Duux-Home-Assistant/issues/new?template=device_not_supported.yaml) with those details so it can be added.

## Device shows as unavailable

Check the Connectivity sensor for the device: it shows when the device was last seen online. If the device has been offline for a while, check your Wi-Fi connection and the Duux app.

## Enable debug logging

Add this to your `configuration.yaml`, then restart Home Assistant:

```yaml
logger:
  default: info
  logs:
    custom_components.duux: debug
```

Logs can contain device names and MAC addresses. Remove them before posting.

## Still stuck?

[Open an issue](https://github.com/SSmale/Duux-Home-Assistant/issues/new/choose) with your [sensor data](Getting-the-sensor-data-from-Home-Assistant) and the relevant log lines.
