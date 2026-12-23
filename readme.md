<p align="center">
  <img src="/images/wled_logo_akemi.png">
  <a href="https://github.com/wled-dev/WLED/releases"><img src="https://img.shields.io/github/release/wled-dev/WLED.svg?style=flat-square"></a>
  <a href="https://raw.githubusercontent.com/wled-dev/WLED/main/LICENSE"><img src="https://img.shields.io/github/license/wled-dev/wled?color=blue&style=flat-square"></a>
  <a href="https://wled.discourse.group"><img src="https://img.shields.io/discourse/topics?colorB=blue&label=forum&server=https%3A%2F%2Fwled.discourse.group%2F&style=flat-square"></a>
  <a href="https://discord.gg/QAh7wJHrRM"><img src="https://img.shields.io/discord/473448917040758787.svg?colorB=blue&label=discord&style=flat-square"></a>
  <a href="https://kno.wled.ge"><img src="https://img.shields.io/badge/quick_start-wiki-blue.svg?style=flat-square"></a>
  <a href="https://github.com/Aircoookie/WLED-App"><img src="https://img.shields.io/badge/app-wled-blue.svg?style=flat-square"></a>
  <a href="https://gitpod.io/#https://github.com/wled-dev/WLED"><img src="https://img.shields.io/badge/Gitpod-ready--to--code-blue?style=flat-square&logo=gitpod"></a>
</p>

# Personal fork: paired RGB+CCT floodlights

## Four-floodlight house effects

The house has two ESP32 controllers, each driving two logical floodlights. Each
floodlight contains RGB and independently temperature-adjustable white LEDs.
This build retains Solid, Breathe, Fade, Colorloop, Rainbow, Chase, Colorful,
Solid Pattern, Candle, Sunrise, Blends, and Slow Transition. It also adds
14 animated house effects: Aurora, Ember, Winter, Holiday, Harvest, Celebration,
Lantern, Moonlight, Spring, Lake, Autumn, Valentine, Shamrock, and Festive
Gold. The effects use the synced WLED clock and repeat the same two-light
pattern on each side; they do not create a four-position chase. Their Speed
slider controls the cycle, and brightness and Channels remain adjustable.
Every effect also moves: Aurora, Moonlight and Autumn drift, Ember, Harvest and
Lantern flicker like a flame, Winter and Festive Gold twinkle, Holiday and Spring
breathe in turns, Lake and Shamrock ripple, Celebration bursts, and Valentine
beats slightly like a heart. Only Snow Melt and the end of New Year are steady.
Use Color only for pure colored light; White only or Color + White enables the
tunable-white output. Lantern and Moonlight are intended for White only, but
also have an RGB fallback when Color only is selected.

Install the same build on both controllers. Enable Wi-Fi Sync sending on the
controller used to change the effect, and enable matching Sync groups and
receiving brightness, color, and effects on the other controller. Each
controller must already be configured for its own two floodlights and GPIO.
The fork adds a private, optional Wi-Fi Sync packet trailer to synchronize the
Channels selection; older firmware ignores it, and this extension is not sent
over ESP-NOW. Sync does not itself configure hardware or guarantee frame-perfect
timing. Random built-in effects can still differ between controllers.

Effect IDs for retained effects remain unchanged. Removed effect IDs are
reserved, so old presets that use them can select a different available effect
when loaded; review and resave affected presets. Save a configuration and
preset backup before installing the build on either controller.

### Snow Melt

**House Snow Melt** (effect ID `235`) holds red, green, blue, warm white and cool
white at 100% on every floodlight, to put as much heat as possible into the
fixtures during snow. It ignores the brightness slider, Channels, temperature and
gamma; turning the light off still works. The previous brightness and Channels
apply again when another effect is selected. Realtime input is not overridden.

This is the highest load the lights can draw: other modes normally share one
white level between warm and cool. Confirm that the power supply and wiring are
rated for all five channels at once. The current limiter still applies if it is
configured, but the example hardware configuration has it **disabled**. The
effect cannot sense snow or temperature and has no timer, and whether it keeps
the lenses clear depends on the fixtures.

### New Year's Eve

**House New Year** (effect ID `236`) follows the controller's local clock:

| Time | Show |
|---|---|
| Until 18:00 on December 31 | Slow color cycle, about one per minute |
| 18:00 to 23:59:50 | The colors gradually speed up to a 10 second cycle |
| Last 10 seconds | A soft swell on every second, gold and then white for 3-2-1 |
| Midnight, about 6 seconds | Alternating flashes in random-looking colors |
| Next 4 minutes | Auld Lang Syne as a gentle baby blue swell, played 5 times |
| Rest of January | Solid baby blue |

Enable **Get time from NTP server** and set the time zone in **Config → Time &
Macros** on **both** controllers. Without this, midnight is at the wrong time. Use
Channels: Color only. The effect must already be selected before midnight.
**House New Year Preview** (ID `237`) plays the show on demand, starting 30 seconds
before a pretend midnight.

The **Midnight flash** slider sets 1 to 9 flashes per second for each light. The
middle is 3; faster flashing can trigger seizures in people with photosensitive
epilepsy, including passers-by.

### Preview effects without flashing

Open [the preview page](tools/house-preview/preview.html) in a browser to watch every
house effect on a drawing of a house and to jump to any part of the New Year show. It
runs the effect code from `FX.cpp` compiled for the browser, so run
[build.js](tools/house-preview/build.js) again after changing an effect. The house and
the spread of the light are illustrations.

### Home Assistant and house scenes

Home Assistant's [native WLED integration](https://www.home-assistant.io/integrations/wled/)
can control effects, brightness and presets. The fork-specific Channels
selector is not part of that integration, and Home Assistant does not provide
independent RGB and tunable-white controls for this hybrid output. Use WLED
presets to select a complete look with its intended channel mode and color
temperature. Directly selecting an effect keeps the current channel mode.
Capabilities reported to Home Assistant depend on the selected mode; if its
controls do not reflect a new mode, refresh or reload the integration.

**Live house card.** [house-lights-card.js](tools/home-assistant/house-lights-card.js)
draws the house with the current effects. Both controllers need revision 13 with NTP on.

1. Copy the card to `config/www/` and add `/local/house-lights-card.js` as a
   JavaScript module under **Settings → Dashboards → Resources**.
2. Copy [house_lights.yaml](tools/home-assistant/house_lights.yaml) to
   `config/packages/`, set the two addresses, and enable packages in
   `configuration.yaml`. Restart Home Assistant.
3. Add a manual card. `light` is optional and makes changes show faster. `lights` is the
   number of connected floodlights, for a controller that is set up for more:

```yaml
type: custom:house-lights-card
controllers:
  - name: Left
    sensor: sensor.house_lights_1
    light: light.your_left_wled_light
    lights: 2
  - name: Right
    sensor: sensor.house_lights_2
    light: light.your_right_wled_light
    lights: 2
```

The card is calculated from the controllers' settings, which Home Assistant reads
every 5 seconds. It is not a camera or a measurement of the light output. Effects
outside the house set show only their main color. `build.js` in
`tools/house-preview` regenerates the card, so copy it again after changing an effect.

[House scene commands](tools/paired-floods/house-scenes.json) contains 18
suggested looks, including a steady warm-white Welcome Home and seasonal and
holiday options. They are examples, not automatically installed presets:

1. Back up existing WLED presets, install this build on both controllers, and
   configure one selected segment covering the two floodlights on each.
2. Apply a scene's `state` object to the controller Home Assistant will control
   through `POST /json/state`, then create a preset in its WLED interface using
   **Use current state**. Give it the scene's `name`; leave brightness and
   segment bounds out of the saved preset. Repeat for the desired looks. Do not
   upload the whole JSON file as `presets.json`, which replaces existing presets.
3. Enable Sync sending for direct/API changes on that controller, and enable
   the same receive group plus brightness, color and effects on the other.
   In Home Assistant, turn on the light first, then select the saved preset
   using the integration's preset select entity. Presets saved without
   brightness do not turn on a light that is off. Only the sending controller
   needs those presets for this arrangement.

The examples leave global brightness unchanged, allowing Home Assistant to
set it independently. They target segment 0 and do not change segment bounds,
GPIO, relay configuration or Wi-Fi. Tune the brightness to the house and
neighbors after installing; their apparent brightness depends on the modules.
A preset sets the white channel and CCT explicitly. Loading one does not
create a Home Assistant scene or install any automation.

For example, replace `CONTROLLER_IP` with the sending controller's address to
apply the Welcome Home scene before saving it in the WLED interface:

```sh
curl -X POST -H 'Content-Type: application/json' \
  -d '{"on":true,"transition":50,"seg":{"id":0,"fx":0,"sx":20,"cm":1,"cct":28,"col":[[0,0,0,180]]}}' \
  http://CONTROLLER_IP/json/state
```

Current build: **17.0.0-devV5-paired.13**, numeric build ID **2612234**.
After flashing, verify this version in **Info** or `/json/info` and refresh the
browser. Uploading the firmware preserves the controller's saved configuration.
Revision 13 reports the effect clock for the live house card and fixes New Year colors
more than 24 days before midnight. Revision 12 adds motion to every house effect and shortens the midnight flashes of House New Year, added in revision 11. Revision 10 improves unattended recovery: the controller reboots itself if its
main loop hangs for 30 seconds, if memory stays critically low, or once if a
working Wi-Fi connection stays lost for 30 minutes. It then starts with its boot
preset or power-on setting, not the previous scene. It also keeps Home Assistant
connected through brief memory shortages and stops malformed packets blocking
sync. `/json/info` now reports `resetReason` and `maxalloc`.
Revision 9 adds House Snow Melt. Revision 8 increases the house effect levels so brightness can be controlled
with the normal brightness slider. Revision 7 fixes sync packet handling and keeps house effects continuous when
the synchronized clock wraps. Revision 4 fixed loading a freshly saved preset
while its UI cache still contains temporary placeholder text.

This fork adds **Paired SK6812 RGB+CCT** (LED type `35`). WLED sees one pixel
per floodlight; the driver sends RGB to physical address `2*n` and tunable white
to address `2*n+1`, using the existing SK6812 transport and color order.

In **Config → LED Preferences**, choose the new type and set **Length to 2**
for the two floodlights on the current controller at `10.0.0.111`. Its tested
settings are **GPIO 2**, **BRG** color order and **Swap: None**; preserve its
existing relay settings (GPIO 18). Each logical floodlight uses two physical
addresses: `0+1 → 0`, `2+3 → 1`. For another controller, use its own data GPIO
and set Length to its number of floodlights. The separate **Warm white channel** and **Cool white
channel** selectors default to **Green** and **Blue**. Either can be reassigned
to Red, Green, Blue or W; the two must differ. These channel names refer to the
sliders that controlled the old white-address segment, before wire color ordering.
The existing Swap control is retained, including WW & CW.

The main **Colors** page and each segment's expanded controls now have a
**Channels** selector: **Color only**, **White only**, or **Color + White**.
New segments default to Color only. Legacy presets without `cm` retain the
segment's current channel mode; re-save them with an explicit mode so loading
a preset does not depend on the previous selection. Choose White only or Color + White to show the white
brightness and temperature controls. Disabled channels are cleared in the driver,
including when automatic white calculation is enabled. Controls and reported
capabilities match the selected mode; presets save the selection as `cm` (`0`,
`1`, `2`). The main selector changes all selected segments, and shows Mixed
when their modes differ.

For independent floodlight modes in an animation, create one segment per logical
pixel and choose each segment's Channels mode. For **Solid**, use one segment
from start `0` to stop `2` to control both together, or select all module
segments before changing the effect and color. White-only animations use their
explicit W component, or derive brightness from RGB when W is zero. Color +
White animations likewise add a white component when their effect supplies only
RGB. **Solid uses the manual white slider**, so its white brightness can be
adjusted independently. The temperature slider controls warm/cool balance.
Use Auto-calculate W from RGB: None and global override Disabled (or None) for
these manual white controls. Brightness limiting scales both addresses without
changing their temperature; logical color readback is retained for effects.

The old `[0,2,4,6,1,3,5,7]` LED map and separate Color/White segments must be
replaced for this output type. If an old map exists, replace it with
[the identity map](tools/paired-floods/ledmap.json) as `/ledmap.json`; no map is
needed when none exists. Use a single segment covering logical pixels **0–1**
(start `0`, stop `2`), and recreate old
presets that restore the two-segment layout. Skip and Reverse now operate on
whole floodlights. Current per LED is current **per floodlight**; the example
uses 110 mA as a migration from two addresses at 55 mA each, not a measured
electrical rating. The current controller has brightness limiting disabled;
the hardware example retains that setting.

Configuration examples for this installation:

- [Hardware settings](tools/paired-floods/hardware.json): a **partial** configuration
  for `POST /json/cfg` after installing this firmware. It contains no Wi-Fi or
  account settings; do not use it as a full configuration restore file.
- [Identity LED map](tools/paired-floods/ledmap.json): upload using `/edit`, then reboot.
- [Single-segment state](tools/paired-floods/state.json): for `POST /json/state`;
  starts at low brightness with red RGB and white off.

Build only the standard ESP32 target locally:

```sh
npm ci
npm test
npm run build
pio run -e esp32dev
```

The OTA binary is `build_output/release/WLED_17.0.0-devV5-paired.13_ESP32.bin`.
`npm test` also runs the production output-driver code on the host, using an
in-memory transport and address/undefined-behavior sanitizers when `g++` is
available. It checks channel mapping, RGB-only chases, temperature, readback,
skip/reverse, limiting, channel modes, the 1D segment compositor, and allocation
failures. Length validation runs in the live configuration constructor, and
failure cleanup cannot release a replacement output's GPIO. Preset-loader
regressions also cover temporary UI placeholders, cached JSON channel modes,
legacy commands and playlists. Only the standard ESP32 target is built locally.

On the two-module installation, the user confirmed red RGB, warm white, cool
white, and a red scan alternating between modules with white off. With paired.3,
all five migrated presets loaded from storage and all three channel modes
survived save/reload. A persistent WebSocket smoke test exercised 217 selectable
effect IDs in each channel mode (651 cases), with no firmware errors or reboot;
four reserved IDs were skipped. White-only Peek frames were checked for grayscale.
These brief tests cover the two-pixel setup, including normal fallbacks; they do
not verify genuine matrix rendering or microphone input. Revision 4 kept the same renderer and its preset-cache UI fix was tested in
the browser. Revisions 5–8 add house effects and a Wi-Fi Sync extension and improve sync
packet handling; these changes have not yet been verified on the controllers.
GitHub Actions are disabled on this personal fork, and no upstream PR is planned.

# Welcome to WLED! ✨

A fast and feature-rich firmware for ESP32 microcontrollers to control addressable LEDs — from simple strips to large 2D matrices and HUB75 panels.

Originally created by [Aircoookie](https://github.com/Aircoookie), now maintained by a community of contributors.

## 🤝 Contributing

Want to help improve WLED? Awesome! Please skim [CONTRIBUTING.md](CONTRIBUTING.md) first - it covers how we like PRs and issues to look, including our take on AI-assisted contributions.
If you're an AI coding agent, [AGENTS.md](AGENTS.md) is for you - please read it before modifying any files. 😊

## ⚙️ Features

### Effects & Visuals
- [**200+ built-in effects**](https://kno.wled.ge/features/effects/) including classic animations, audio-reactive, and 2D/matrix effects
- [50+ color palettes](https://kno.wled.ge/features/palettes/) plus a built-in **custom palette editor** (PixelForge)
- [**2D LED matrix support**](https://kno.wled.ge/advanced/mapping/) with dedicated 2D effects and flexible panel mapping
- [**HUB75 RGB matrix panel support**](https://kno.wled.ge/advanced/HUB75/) (ESP32)
- [**AudioReactive**](https://kno.wled.ge/advanced/audio-reactive/) effects — included by default, responding to sound via microphone, line-in, or network audio source
- Effect blending for smooth transitions between animations
- Antialiased drawing functions for smooth graphics

### Segments & Control
- [**Segments**](https://kno.wled.ge/features/segments/) — apply different effects, colors and palettes to independent parts of your LED setup simultaneously
- Up to **250 presets** to save and recall colors, effects and segment configurations — supports [playlists](https://kno.wled.ge/features/presets/) for automated cycling
- Nightlight function with configurable dimming curve
- Configurable **Auto Brightness Limiter** (per output) for safe operation

### Hardware Support
- **ESP32** (all variants: original, S2, S3, C3)
- [**Up to 17 LED outputs**](https://kno.wled.ge/features/multi-strip/) on ESP32 using parallel I2S + RMT
- [Addressable LED support](https://kno.wled.ge/basics/compatible-led-strips/): WS2812B, WS2811, WS2815, SK6812, WS2805, TM1914, APA102, WS2801, LPD8806, and many more
- RGBW, [RGB+CCT](https://kno.wled.ge/features/cct/) and white-only strips
- PWM outputs for analog LEDs and dimmers
- [**Ethernet** support](https://kno.wled.ge/features/ethernet-lan/) for a wide range of boards (QuinLED, LILYGO, Olimex, and more)
- Filesystem-based config for easy backup and restore of presets and settings
- Full OTA firmware updates (HTTP + ArduinoOTA), password-protectable

### Connectivity & Integrations
- **WLED app** for [Android](https://play.google.com/store/apps/details?id=ca.cgagnier.wlednativeandroid) and [iOS](https://apps.apple.com/gb/app/wled-native/id6446207239)
- [JSON](https://kno.wled.ge/interfaces/json-api/) and [HTTP request](https://kno.wled.ge/interfaces/http-api/) APIs
- **Multi-WiFi** — connect to up to 3 networks with automatic AP fallback
- **ESP-NOW** wireless sync between devices (no WiFi router required)
- [**MQTT**](https://kno.wled.ge/interfaces/mqtt/) with Home Assistant discovery
- [**E1.31, Art-Net**](https://kno.wled.ge/interfaces/e1.31-dmx/), [DDP](https://kno.wled.ge/interfaces/ddp/) and [TPM2.net](https://kno.wled.ge/interfaces/udp-realtime/) for DMX/professional lighting control
- [UDP realtime sync](https://kno.wled.ge/interfaces/udp-notifier/) across multiple WLED devices
- Alexa voice control (on/off, brightness, color)
- [Philips Hue sync](https://kno.wled.ge/interfaces/philips-hue/)
- [diyHue](https://github.com/diyhue/diyHue) and [Hyperion](https://github.com/hyperion-project/hyperion.ng) integration
- [Adalight / TPM2](https://kno.wled.ge/interfaces/serial/) (PC ambilight via serial)
- [Infrared remote control](https://kno.wled.ge/interfaces/infrared/) (24-key RGB, receiver required)
- Timers and schedules (NTP time sync, full timezone and DST support)

### Developer-Friendly
- **Usermod system** — extend WLED with community or custom modules without modifying core code
- Large and active [usermod library](https://kno.wled.ge/advanced/community-usermods/) including AudioReactive, temperature sensors, rotary encoders, displays, and much more
- Well-documented [JSON API](https://kno.wled.ge/interfaces/json-api/)
- Licensed under the **EUPL v1.2**

## 📲 Quick start guide and documentation

See the [documentation at kno.wled.ge](https://kno.wled.ge)!

[Tutorials and getting-started guides](https://kno.wled.ge/basics/tutorials/) to help you get your project running quickly.

## 🖼️ User interface

<img src="/images/macbook-pro-space-gray-on-the-wooden-table.jpg" width="50%"><img src="/images/walking-with-iphone-x.jpg" width="50%">

## 💾 Compatible hardware

See the [compatible hardware list](https://kno.wled.ge/basics/compatible-hardware) on the wiki.

## ✌️ Other

Licensed under the [EUPL v1.2](https://raw.githubusercontent.com/wled-dev/WLED/main/LICENSE).  
Credits to all [contributors](https://kno.wled.ge/about/contributors/)!  
CORS proxy by [Corsfix](https://corsfix.com/).

![CodeRabbit Pull Request Reviews](https://img.shields.io/coderabbit/prs/github/wled/WLED?utm_source=oss&utm_medium=github&utm_campaign=wled%2FWLED&labelColor=171717&color=FF570A&link=https%3A%2F%2Fcoderabbit.ai&label=PR+Reviews+supported+by+CodeRabbit)

Join the Discord server to discuss everything about WLED!

<a href="https://discord.gg/QAh7wJHrRM"><img src="https://discordapp.com/api/guilds/473448917040758787/widget.png?style=banner2" width="25%"></a>

Check out the WLED [Discourse forum](https://wled.discourse.group)!

If you'd like to reach the original creator privately: [dev.aircoookie@gmail.com](mailto:dev.aircoookie@gmail.com).

If WLED brightens up your day, you can [send a gift to Aircoookie via PayPal](https://paypal.me/aircoookie).

---

*Disclaimer:*

If you are prone to photosensitive epilepsy, we recommend you do **not** use this software.  
If you still want to try, avoid strobe, lightning or noise modes and high effect speed settings.

As per the EUPL license, no liability is assumed for any damage to you or any other person or equipment.
