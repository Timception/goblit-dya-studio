Goblit by Timception  
---  
![Goblit by Timception](https://github.com/Timception/goblit/blob/main/img/Goblit-Pixel-Graphic.png)  

## 🆕 Key Features

- Configurable in the browser with [DYA Studio](https://studio.dya.cormoran.works) — keymap, **encoder**, and **trackball** settings, no reflashing needed (any [ZMK Studio](https://zmk.studio/) app also works for the keymap)  
- Connects through a **dongle** for improved wireless functionality  
- This is a 37-Key Split Keyboard with a Trackball that requires lots of shortcuts to access the keys otherwise visibly available on a larger split (Not for Beginners)  
- Can be configured to use either MX Switches or Kailh Choc V1/V2 Switches  
- This could be seen as a miniature version of [Drift Keyboard V4](https://github.com/Timception/drift-v4-trackball-dongle)  


# Important Notes on using this keyboard

- My particular solution to using such a small keyboard has led to heavy use of [Mod-Morph Behaviour](https://zmk.dev/docs/keymaps/behaviors/mod-morph) which basically adds custom shortcut combos in addition to predefined layers in the [Keymap File](https://github.com/Timception/goblit/blob/main/config/goblit.keymap). You will likely need to have prior experience with split keyboards and basic coding knowledge to properly fiddle with this. My predefined mod-morphs are essentially mods involving the SHIFT key.  
- TLDR; This keyboard is not for beginners.


# Customizing Keys, Encoder & Trackball (no reflashing)

Open **[DYA Studio](https://studio.dya.cormoran.works)** in Chrome or Edge, plug in the **dongle**, choose **USB**, and pick its serial port.

| Tab | What you can change |
|-----|---------------------|
| **Keymap** | Every key on every layer, macros, combos. Below the keyboard picture, **Rotary Encoder Configuration** sets what the encoder does clockwise / counter-clockwise on each layer. |
| **Trackball** | Two processors: **mouse** (cursor speed, rotation, invert X/Y, the auto-mouse layer and its 0.5 s typing guard / ~0.66 s timeout) and **scroll** (scroll speed, scroll direction, axis lock). |

- Keymap changes need **Save** to be kept. Trackball and encoder changes are saved on the dongle automatically.
- Speed-toggle keys are available in the keymap editor: *1.5x Speed Mouse*, *0.5x Speed Mouse*, *1.5x / 0.5x Speed Scroll* (hold to apply).
- The trackball is still blocked while Lower / Raise / Adjust are held, and fully off on the `trackb_off` layer. Those rules are in firmware, not in DYA Studio.
- To go back to factory settings, flash `settings_reset` on the dongle and then reflash the dongle firmware.


# Keymap

![Keymap](https://github.com/Timception/goblit/blob/main/keymap-drawer/goblit.svg)  


# Origin

- After trying this super tiny split: [Bad-Temper](https://github.com/essFitt/Bad-Temper), I started to actually understand why small keyboards are so fun to use! Very compact and nicely done.


# Acknowledgments

- [ZMK Firmware](https://github.com/zmkfirmware) (MIT License)
- [badjeff/zmk-pmw3610-driver](https://github.com/badjeff/zmk-pmw3610-driver) – PMW3610 driver
- [nuovotaka/zmk-pointing-acceleration-alpha](https://github.com/nuovotaka/zmk-pointing-acceleration-alpha) (MIT License) – Pointer acceleration
- [cormoran/zmk](https://github.com/cormoran/zmk) (MIT License) – ZMK with custom Studio RPC support
- [cormoran/zmk-module-runtime-input-processor](https://github.com/cormoran/zmk-module-runtime-input-processor) (MIT License) – Runtime trackball settings
- [cormoran/zmk-behavior-runtime-sensor-rotate](https://github.com/cormoran/zmk-behavior-runtime-sensor-rotate) (MIT License) – Runtime encoder bindings
- [cormoran/zmk-feature-custom-settings](https://github.com/cormoran/zmk-feature-custom-settings) (MIT License) – Settings storage
- [cormoran/dya-studio](https://github.com/cormoran/dya-studio) (AGPL-3.0) – DYA Studio web configurator
