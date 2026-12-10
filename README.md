# XpengHA: Wear OS app for your Xpeng, through Home Assistant

An **unofficial** Wear OS app that shows the state of your Xpeng and controls it from your wrist. There is no official Xpeng API. The app talks only to **your own Home Assistant (HA)**, using the entities created by the **xpengtk** integration.

> **Not affiliated with, endorsed by or connected to XPENG, Home Assistant or Nabu Casa.** All trademarks belong to their owners. See [Disclaimer and safety](#disclaimer-and-safety).

![watch](docs/images/watch.png)

## Thanks

This app would not exist without the **xpengtk** integration for Home Assistant. Huge thanks to its author, **[xpengtoolkit](https://github.com/xpengtoolkit)**, for building it and making the car's data and commands available in HA.

**This app does not work without the [xpengtk integration](https://github.com/xpengtoolkit/xpengtoolkit).** It does not talk to the car and does not use any Xpeng servers. It only reads and presses the entities that xpengtk creates in your Home Assistant, using the entity names defined by that integration.

## Contents

- [Features](#features)
- [Screenshots](#screenshots)
- [Requirements](#requirements)
- [Installation](#installation)
- [First-time setup](#first-time-setup)
- [Entities the app uses](#entities-the-app-uses)
- [Voice control](#voice-control)
- [Tile and complication](#tile-and-complication)
- [Privacy](#privacy)
- [Security notes](#security-notes)
- [Disclaimer and safety](#disclaimer-and-safety)
- [Tested devices and cars](#tested-devices-and-cars)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [License](#license)

## Features

The app has five pages. Swipe left/right between them, or turn the bezel.

### 1. Main
- Battery %, range, lock status and a picture of your car (six pictures to choose from).
- "Last data update" time. It turns amber when the car's data is more than 2 hours old.
- A red warning icon if the trunk, windows or charge port are open.
- Lock button. Unlocking needs a second tap within about 3.5 seconds.
- Refresh button that wakes the car and asks it to report new data.
- Pulsing bolt while charging.
- Microphone button for voice commands.

### 2. Controls
Four big buttons: windows (open/close), trunk (open/close), charge port (open/close) and door lock.

### 3. Climate
Swipe up/down inside this page:
- **Main:** interior temperature, **MAX heat**, **MAX cool**, and target temperature with − / +. Tap the temperature number to switch the A/C on or off.
- **Seat and wheel heating:** driver, passenger, rear left, rear right and steering wheel. Each tap cycles through the levels.
- **Seat ventilation:** driver and passenger.

When the car is hot the ventilation page comes first, and when it is cold the heating page comes first.

### 4. Charge
Battery ring, power (kW), current (A) and time remaining. While charging there is a **Stop charging** button, which needs a second tap to confirm.

### 5. Settings / status
- Connection status and errors
- **Find car** (flashes the lights and sounds the horn)
- Choose car picture
- Customize the tile
- Reload data
- Vibration on/off
- **Wake car on open** on/off
- Voice language
- Wake word on/off (experimental)
- Connection settings (URL, token, VIN part)
- App version

### Also included
- A **watch-face complication** (battery %).
- A **customizable tile** with 4 slots.
- **Voice commands** in 8 languages.
- Haptic feedback and per-button feedback (spinner, then a check or a cross).

## Screenshots

| Page | Screenshot |
|---|---|
| 1. Main | ![Main page](docs/images/main.png) |
| 2. Controls | ![Controls page](docs/images/controls.png) |
| 3a. Climate (main) | ![Climate main](docs/images/climate-main.png) |
| 3b. Climate (seats and wheel) | ![Climate seats](docs/images/climate-seats.png) |
| 3c. Climate (ventilation) | ![Climate ventilation](docs/images/climate-vent.png) |
| 4. Charge | ![Charge page](docs/images/charge.png) |
| 5. Settings / status | ![Settings page](docs/images/settings.png) |
| Tile | ![Tile](docs/images/tile.png) |
| Phone companion | ![Phone companion](docs/images/companion.png) |

## Requirements

| What | Details |
|---|---|
| Home Assistant | A running instance with the **xpengtk** integration installed and working. |
| xpengtk entities | Entity names must match the ones created by xpengtk (`xpeng_<VIN part>_...`). See [Entities](#entities-the-app-uses). |
| HA address (URL) | An **`https://`** address that the **watch itself** can reach: Nabu Casa, DuckDNS, or your own domain. A VPN (Tailscale, WireGuard) also works, but only if the watch can actually use it. Many VPN setups only work on the phone, so test from the watch. |
| Long-lived access token | Created in HA: your profile → **Security** → **Long-lived access tokens** → Create token. |
| VIN part | The part of the entity names that identifies your car. See below. |
| Watch | A **Wear OS** watch (Wear OS 3 or newer, Android 11 / API 30+). Tested only on a Galaxy Watch 4. |
| Way to install the APK | A tool that can install over Wi-Fi ADB, for example the **Bugjaeger** app on the phone, or `adb` on a PC. See [Installation](#installation). |
| Phone (optional) | Android 8+ for the companion app, only used for the one-time setup. |

### What is the "VIN part"?
In Home Assistant the xpengtk entities contain a piece of your car's VIN in their name, for example `sensor.xpeng_810652_battery`. The app needs **that part** (here `810652`) so that it builds the right entity names for **your** car. Everyone has a different one, so the `810652` in these examples is only an example.

To find yours: Home Assistant → **Developer tools → States**, type `xpeng_` in the filter, and look at the names. Enter the part between `xpeng_` and the last word, in lower case.

## Installation

Both apps share one application ID. **Install the watch APK only on the watch and the phone APK only on the phone.** If you install the wrong one on the wrong device, it silently replaces the other.

Download the files from the [**Releases**](https://github.com/kabuumsound/xpengha/releases) page:

- `XpengHA_<version>.apk` for the watch
- `XpengHA_Companion.apk` for the phone (optional)

### Watch (Wi-Fi ADB)
1. On the watch enable developer options. On a Galaxy Watch 4 this is **Settings → About watch → Software**, then tap **Software version** several times.
2. In **Settings → Developer options** switch on **ADB debugging** and **Debug over Wi-Fi**.
3. Choose **Pair new device**. The watch shows an IP address, a **pairing port** and a pairing code.
4. Connect the watch with your installer tool:
   - **Phone:** in Bugjaeger (or a similar ADB app), pair with the pairing code, then connect, then install the APK.
   - **PC:** `adb pair <ip>:<pairing-port>`, then `adb connect <ip>:<connect-port>`, then `adb install XpengHA-watch-<version>.apk`.

   Note that the **pairing port and the connect port are different.** The connect port is shown on the main "Debug over Wi-Fi" screen.
5. The app now appears in the watch's app list.

### Phone (optional companion app)
Open the phone APK on the phone and install it. You may need to allow installing apps from your browser or file manager.

### Updating
Updates install over the old version only if they are signed with the same key, which is the case for all official releases here.

## First-time setup

On first launch the watch shows **Connect to Home Assistant**. You need three things: the **address**, the **token** and the **VIN part**. There are two ways to enter them.

### Option A: phone companion app (easier)
Typing a long token on a watch is painful, so use the phone:
1. Open **XpengHA Companion** on the phone. It checks whether it can see the watch app.
2. Enter the Home Assistant URL (`https://...`), the long-lived token and the VIN part.
3. Tap **Send to Watch**. The watch shows "Settings updated from phone".
4. The watch saves the settings. **You can now uninstall the phone app.** It is not needed for normal use.

On the watch there is also a **Set up on phone** button that opens the companion app on the phone.

### Option B: any other way
- Type the three values directly on the watch.
- Use the phone app once, or any other method you like. Only the watch app needs the values.

The token and settings are stored **on the watch**. You can change them later in **Settings → Connection**.

## Entities the app uses

`<vin>` is your VIN part in lower case. All entities come from the xpengtk integration.

**Sensors and state**

| Entity | Used for |
|---|---|
| `sensor.xpeng_<vin>_battery` | Battery % |
| `sensor.xpeng_<vin>_range` | Range |
| `sensor.xpeng_<vin>_cabin_temperature` | Interior temperature |
| `sensor.xpeng_<vin>_last_data_update` | Time of the last car report |
| `lock.xpeng_<vin>_door_lock` | Lock state and lock/unlock |
| `binary_sensor.xpeng_<vin>_lock` | Lock state (fallback) |
| `cover.xpeng_<vin>_trunk` | Trunk open/closed |
| `binary_sensor.xpeng_<vin>_windows` | Windows open/closed |
| `sensor.xpeng_<vin>_charge_port` | Closed / Open / Connected |
| `binary_sensor.xpeng_<vin>_charging` | Charging yes/no |
| `sensor.xpeng_<vin>_charging_state` | Connected / Disconnected |
| `sensor.xpeng_<vin>_charge_power`, `_charge_current`, `_charge_time_remaining` | Charge page |

**Commands**

| Entity | Used for |
|---|---|
| `button.xpeng_<vin>_wake_vehicle` | Wake the car |
| `button.xpeng_<vin>_honk_horn`, `_flash_lights` | Horn, lights, Find car |
| `button.xpeng_<vin>_close_trunk` | Close trunk |
| `button.xpeng_<vin>_close_windows` | Close windows |
| `button.xpeng_<vin>_open_charge_port`, `_close_charge_port` | Charge port |
| `button.xpeng_<vin>_stop_charging` | Stop charging |
| `climate.xpeng_<vin>_climate` | Target temperature and A/C on/off |
| `select.xpeng_<vin>_driver_seat_heating`, `_passenger_seat_heating`, `_left_rear_seat_heating`, `_right_rear_seat_heating`, `_steering_wheel_heating` | Seat and wheel heating |
| `select.xpeng_<vin>_driver_seat_ventilation`, `_passenger_seat_ventilation` | Seat ventilation |

**Entities with a fixed device name**
These IDs contain `avto_xpengtk` instead of the VIN part, because that is how they were named in the developer's Home Assistant. If your IDs are named differently, these functions will not work until you rename your entities in HA to match, or until the app supports other names (see [Contributing](#contributing)):

- `button.avto_xpengtk_open_trunk`
- `button.avto_xpengtk_open_windows`
- `switch.avto_xpengtk_maximum_heating`
- `switch.avto_xpengtk_maximum_cooling`

The seat heating and ventilation entities are assumed to be `select.` entities with the options `off`, `Heat1`, `Heat2`, `Heat3`, `Ventilation1`,`Ventilation2`,`Ventilation3`, .

If an entity is missing, the app shows `--` and a small red dot on the right edge. The Settings page then shows `Not found: <entity id>`. Please open an issue (see [Contributing](#contributing)).

## Voice control

Tap the microphone button on the main page. Long-press it to switch the language between English, your chosen language and Automatic.

- **Languages:** English, Slovenščina, Français, Italiano, Deutsch, Dansk, Norsk, Español, plus Automatic. Choose in **Settings → Voice language**.
- **Commands:** lock, unlock, horn, lights, wake the car, open/close trunk, open/close windows, open/close charge port, stop charging, max heat on/off, max cool on/off. Examples: "lock the car", "open the trunk", "close the windows", "stop charging".
- **Unlock by voice runs immediately, without a second confirmation.** Anyone near you can say the command too. Keep that in mind.

### Wake word "Xpeng" (experimental)
In **Settings** you can switch on a hands-free wake word. While the app is on screen it listens in short rounds:
- "Xpeng" alone opens the voice dialog.
- "Xpeng lock", "Xpeng horn" and similar commands run at once.
- Sensitive commands (unlock, open trunk, open windows) only open the dialog, so you must say them a second time.

This needs the **microphone permission**, only works while the app is visible, and depends on how well the watch's recognizer understands the word. It is off by default.

## Tile and complication

- **Complication:** shows battery % as a ring, or battery % with range as text. Tapping it opens the app. Add it from the watch-face editor.
- **Tile:** a 2×2 tile with 4 slots. Choose the widgets in **Settings → Customize Tile**: battery, range, door lock, trunk, windows, charge port, max heat, max cool, charge power, voice mic, refresh, find car, open app. Unlocking from the tile needs a second tap. A tap on the charge-port widget does nothing while a cable is plugged in.

The tile and complication only read data. They **never wake the car**.

## Privacy

**Short version: everything runs on your watch and on your own Home Assistant. There is no server, account, analytics or advertising from the author of this app.** The app only calls the entities listed above on the address you entered.

- **What is stored on the watch:** the HA address, the token and the VIN part, plus a cache of the last known values (battery, lock state and so on). They are kept in the app's private storage on the watch. The token is **not** additionally encrypted on the watch. Backups are disabled.
- **What is stored on the phone (companion app):** address, VIN part, and the token **encrypted** with a key in the Android Keystore.
- **How settings reach the watch:** the companion app sends them through the Wear OS Data Layer (Google Play services). The watch deletes the data item as soon as it has applied it.
- **Network:** the app only connects to the Home Assistant address you entered. Nothing is sent to the author or to third parties by the app itself.
- **Microphone:**
  - The voice button uses the watch's system speech recognition dialog. The app only receives the **recognized text**. It does not record or store audio.
  - The `RECORD_AUDIO` permission is requested **only** if you switch on the experimental wake word.
  - The speech recognition itself is done by the watch's speech service (on a Galaxy Watch 4 this is Google's). It may send audio to that provider, subject to their privacy policy.
- **Permissions:** Internet, vibration, wake lock, and optionally the microphone.

## Security notes

- **Use `https://` only.** Release builds block plain `http://` on purpose, because the token is sent with every request and would be readable on the network.
- **The long-lived token is powerful.** Anyone who has it can control your Home Assistant as that user. Consider creating a **separate, non-admin HA user** just for this app and a token from it. If the watch is lost, delete the token (HA profile → Security → Long-lived access tokens).
- **Exposing Home Assistant to the internet carries risk.** If you open it up, use a valid HTTPS certificate, strong passwords, two-factor authentication, and keep HA updated. Nabu Casa Cloud or a VPN are safer than opening ports yourself. Never expose HA over plain `http://`.
- Do not share screenshots that show your URL, token or VIN part.

## Disclaimer and safety

This is an **unofficial, community project**. It is **not affiliated with, authorized or endorsed by XPENG, Home Assistant or Nabu Casa**. "Xpeng" and other names are trademarks of their respective owners and are used only to describe compatibility.

**⚠️ Use at your own risk.** The app can **unlock your car, open the trunk, open the windows, open the charge port, sound the horn, stop charging and start the climate system.** Commands can be delayed, fail, or be triggered by mistake (including by someone else's voice). The state shown on screen can be out of date, because the car reports to the cloud with a delay. Waking the car repeatedly can drain its 12 V battery.

The software is provided **"as is", without any warranty**. The author is not responsible for damage, theft, injury, battery drain or any other loss that results from using it. Only use it with a car you own or are allowed to control. Make sure the car is parked and safe before you send commands.

## Tested devices and cars

- **Watch:** tested **only on a Samsung Galaxy Watch 4** (round screen). It works only on **Wear OS**. Other Wear OS watches should work but are untested. Square screens are untested.
- **Car:** built around the **Xpeng G6** and the entities available for it. G9 and P7 pictures are included, but their entities have not been verified.
- **Other models:** other cars may expose different entities (for example rear seat ventilation) or lack some of the ones used here. Please suggest changes and add-ons, see below.

## Troubleshooting

| Message / symptom | What to check |
|---|---|
| `Invalid token` | Create a new long-lived token and enter it again. |
| `Can't find server` / `Can't connect` / `Server timeout` | Check the address, that the watch has internet (Wi-Fi/LTE or via the phone), and that HA is reachable from outside your home network. |
| `SSL/HTTPS error` | The certificate is not valid for that address. |
| `Cleartext HTTP traffic not permitted` | Use `https://`. |
| `Not found: <entity id>` | The entity name does not exist in your HA. Check the VIN part and the entity list. |
| Values show `--` | Entity missing or unavailable in HA. |
| Data looks old | HA itself can be stale. Tap the refresh button on the Main page (it wakes the car). |
| A/C does not react | The car must be awake. Wake it first. |
| Phone and watch app keep replacing each other | Both share one application ID. Install each only on its own device. |

## Contributing

Suggestions and issues are welcome, especially for **other Xpeng models and extra entities** (for example rear seat ventilation, defrost, more climate options).

When you open an issue, please include:
- your car model and year,
- the list of your `xpeng_...` entities from HA (Developer tools → States),
- what the app shows and what you expected.

## License

See the [LICENSE](https://github.com/kabuumsound/XpengHA/blob/main/LICENSE) file.
