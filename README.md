# PoolLight

Control a J&J ColorSplash XG pool light from your iPhone or iPad. PoolLight is an open-source ESP32-S3 relay controller plus the PoolLight app.

- [Build your own controller](#build-your-own-controller)
- [Support](https://brianmichaellay.github.io/PoolLight/support)
- [Privacy Policy](https://brianmichaellay.github.io/PoolLight/privacy)

## Device Side (`device/LightControl/LightControl.ino`)

Firmware for an ESP32-S3 that switches the pool light's power with a relay. The light changes colors when its power is turned off and on quickly, so the controller pulses the relay to step through colors.

Features:
- Broadcasts the `LIGHT_SETUP` Wi-Fi network in setup mode and accepts Wi-Fi settings from the app via HTTP POST to `/config`
- Stores settings in flash using `Preferences`
- Retries every 20 seconds until connected; if newly entered settings never connect within 2 minutes (e.g. a wrong password), it returns to setup mode. Settings that have connected before keep retrying.
- Registers as `poollight.local` (mDNS) and serves HTTP commands for power, color, Color Lock, Return, pulse delay and its log
- LED flashes in setup mode, stays solid when connected, and is off while trying to connect
- Holding the button for 10 seconds erases the Wi-Fi settings and returns to setup mode

### Build your own controller

| Part | Connection |
|---|---|
| ESP32-S3 development board | |
| Relay module (active high) | GPIO 4 |
| Momentary push button | GPIO 13 to GND (uses the internal pull-up) |
| Status LED with resistor | GPIO 5 |

Flash the firmware with the Arduino IDE or `arduino-cli`, using the Espressif ESP32 board package and an ESP32-S3 board:

```
arduino-cli compile --fqbn esp32:esp32:esp32s3 device/LightControl
arduino-cli upload --fqbn esp32:esp32:esp32s3 --port <port> device/LightControl
```

**Safety:** the relay switches the pool light's power. Pool lighting circuits must be GFCI protected and wired to local electrical code; have a qualified electrician make the connection to the light's circuit.

## App Side (`ios/`)

PoolLight, an iPhone and iPad SwiftUI app. Open `ios/PoolLight.xcodeproj` in Xcode; the app's code is in `ios/PoolLight/LightControlApp.swift`. Requires iOS 17.6 or later.

Features:
- Finds the controller automatically: last known address, Bonjour, `poollight.local`, then a scan of the local subnet
- Wi-Fi setup over the `LIGHT_SETUP` network: the controller scans for networks and the app sends the chosen SSID/password
- Turns the light on/off and picks any of its 12 colors/shows, with a swatch for each
- Color Lock and Return commands, plus an adjustable pulse delay
- Reads the controller's current state so the app matches the light
- Shows a progress ring while a pulse sequence runs and locks the controls until it finishes
- View or clear the controller's log, and reset its network settings

## Notes

- The Apple device must connect to the ESP32's `LIGHT_SETUP` Wi-Fi network for initial setup.
- After the device receives configuration, it reboots and connects to the customer Wi-Fi.
- You can extend the iOS app to use `NEHotspotConfiguration` or instructions to help users join the Wi-Fi network.

## License

PoolLight (the iOS app and the controller firmware) is open source under the [MIT License](LICENSE).
