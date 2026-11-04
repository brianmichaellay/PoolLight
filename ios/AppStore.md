# PoolLight: App Store Connect listing

Copy each field into App Store Connect. Character limits are in brackets.

## App Information

| Field | Value |
|---|---|
| Name [30] | PoolLight Controller (the home screen still shows PoolLight) |
| Subtitle [30] | Colors and shows for your pool |
| Bundle ID | BML.PoolLight |
| SKU | poollight-ios |
| Primary category | Utilities |
| Secondary category | Lifestyle |
| Content rights | Does not contain third-party content |
| Age rating | Answer "No" / "None" to every question (rates 4+) |

## Version 1.0

**Promotional text** [170]

> Turn your pool light on and off and switch between all 12 colors and shows from your iPhone or iPad.

**Description** [4000]

> PoolLight puts your pool light on your iPhone and iPad.
>
> Turn the light on and off and choose any of its 12 colors and light shows, each shown with a preview swatch. Lock a color and return to it later, all without walking out to the switch.
>
> PoolLight works with a PoolLight controller connected to a J&J ColorSplash XG pool light. The controller joins your home Wi-Fi, and PoolLight finds it automatically.
>
> The controller is open source: build your own from an ESP32-S3 board and a relay using the parts list, wiring and firmware at github.com/brianmichaellay/PoolLight.
>
> FEATURES
> • Turn the light on and off
> • Choose from 12 colors and light shows
> • Color Lock and Return to Locked Color
> • Easy Wi-Fi setup: pick your network and enter its password
> • Finds the controller automatically on your network
> • Troubleshooting guidance if the controller can't be found
> • Adjustable relay timing and a built-in controller log
>
> PRIVACY
> PoolLight collects no data. It talks only to your light controller on your local network and never connects to the internet.
>
> Requires a PoolLight light controller (open source; see the link above).

**Keywords** [100, comma-separated, no spaces]

```
pool,light,color,spa,led,remote,wifi,backyard,swimming,lighting,controller
```

| Field | Value |
|---|---|
| Support URL | https://brianmichaellay.github.io/PoolLight/support |
| Marketing URL | https://github.com/brianmichaellay/PoolLight |
| Privacy Policy URL | https://brianmichaellay.github.io/PoolLight/privacy |
| Copyright | 2026 Brian Lay |

## App Privacy

Choose **"No, we do not collect data from this app."** The label will read **Data Not Collected**.

## App Review Information

| Field | Value |
|---|---|
| Sign-in required | No |
| Contact | Your name, phone and email (shown only to Apple) |
| Attachment | A 1–2 minute screen recording of the app controlling the real light (see below) |

**Notes**

> PoolLight controls a pool light through an ESP32-based Wi-Fi light controller on the user's local network. The controller is an open-source design that anyone can build: the parts list, wiring and firmware are published at https://github.com/brianmichaellay/PoolLight.
>
> The app cannot be fully used without this hardware, so a demo video is attached showing the app on a real device controlling the light. In the video, a lamp is plugged into the controller in place of the pool light; the controller switches its power exactly as it does for the pool light.
>
> What the video shows:
> 1. The app finding the light controller on the home network (the "Connected" row at the top).
> 2. Turning the light on and off.
> 3. Choosing colors from the Color menu; the progress panel appears while the controller pulses the light's power to step through colors.
> 4. Color Lock and Return to Locked Color.
> 5. Advanced Settings: relay pulse delay and the controller's log.
>
> Without the hardware, the app shows its "Check the Light on the Controller" screen, which explains how to set up or find the controller.
>
> The app uses the local network only, to find the controller (Bonjour, poollight.local, and a scan of the local subnet) and to send it HTTP commands. It collects no data and connects to no internet servers.

**Demo video checklist**

Record on your iPhone with Control Center › Screen Recording, with the pool light visible in a second recording or filmed with another phone if possible. Show the five steps listed in the notes above.

## Screenshots

| Device | Size (portrait, pixels) |
|---|---|
| iPhone 6.9″ | 1320 × 2868 (or 1290 × 2796) |
| iPad 13″ | 2064 × 2752 (or 2048 × 2732) |

Suggested screens: main screen connected with the light on, the Color menu open, Advanced Settings, the Log, and Wi-Fi setup.
