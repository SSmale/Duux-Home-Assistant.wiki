# Getting the sensor data from Home Assistant

Bug reports and requests for new devices need the data Duux returns for your device. Get it from Home Assistant if you can. If you can't, use the API.

## From Home Assistant

1. Go to **Settings → Devices & Services**.
2. Click **Duux**.
3. Click the 3 dots next to your account (it is named after your email address).
4. Click **Download diagnostics**.
5. Open the downloaded file and copy the JSON under the `data` key. Don't attach the whole file.
6. Remove your personal data, as below.

## If you can't use Home Assistant: from the API

Use this if the integration won't set up (for example it finds no devices) or the download fails.

Follow [Getting your sensor data from the API](Getting-Your-Sensor-Data-from-the-API) and copy the response from the `/smarthome/sensor` endpoint. Never post the login response or your token. Then remove your personal data, as below.

## Remove your personal data before posting

Issues are public. The download only hides `deviceId` and `sensor` for you, so check the rest yourself. Replace the value of each of these with `"REDACTED"`, everywhere it appears:

- `deviceId`, `sensor`, `pluginUid` and any MAC address (it looks like `aa:bb:cc:dd:ee:ff`)
- `id` and `name` at the top of each device, `spaceId`, `serialNumber`
- `displayName`, `owner`, `location`, `story`, and the `name` inside `space`
- `address`, `latitude`, `longtitude` (spelt this way in the data)
- `notificationEmail` and any other email address
- `simcard`, if it is not `null`

Keep `type`, `sensorType`, `sensorTypeId` and the readings in `latestData`: they are what we need.

## Post it

Paste the JSON into your [issue](https://github.com/SSmale/Duux-Home-Assistant/issues/new/choose) inside a code block: a line with three backticks (```` ``` ````) above and below it.
