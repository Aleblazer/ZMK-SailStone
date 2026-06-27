# ZMK-SailStone

ZMK firmware config for **SailStone** — a standalone, wireless **2-fader volume controller** by Split Logic Keyboards. Two 10k slide faders on a single nice!nano (clone), reported to the PC over Bluetooth (or USB) as a vendor-page HID device that the [ZMK Volume Fader](https://github.com/Aleblazer/zmk-volume-fader) app reads.

Sibling to [LiberArk68](https://github.com/Aleblazer/ZMK-LiberArk68)'s dual-fader variant — same fader pipeline, but a one-piece BLE unit instead of split halves + a USB dongle.

## Hardware

- **MCU:** nice!nano v2 (or compatible nRF52840 clone)
- **Faders:** two 10k slide pots, wipers to **P0.02 (AIN0, left/X)** and **P0.29 (AIN5, right/Y)**; outer legs to 3V3 and GND. These are the only free SAADC pins broken out on a nice!nano (P0.31/AIN7 is the battery divider).
- **Battery:** standard nice!nano LiPo on `BATTERY+` / `B-` (level reported over BLE).

## How it talks to the PC

The faders are emitted via the [zmk-hid-io](https://github.com/Aleblazer/zmk-hid-io) fork's joystick interface, **entirely on a vendor HID page (0xFF00)** so neither Windows nor Steam treat it as a game controller. ZMK uses **USB when docked, Bluetooth (HID-over-GATT) otherwise**. The app finds the device by its vendor usage, so it works over either transport.

## Building

GitHub Actions builds on every push (`.github/workflows/build.yml`). Grab the `sailstone` UF2 from the run artifacts and flash the nice!nano (double-tap reset → drag-and-drop).

After any change to the HID makeup or pairing, flash the `settings_reset` image first (wait ~5 s), then re-flash `sailstone`.

## Layout

- `config/west.yml` — manifest (ZMK + the analog-input and hid-io forks, pinned)
- `boards/shields/sailstone/` — the shield: `sailstone.overlay` (ADC + 2-axis analog input + forwarder + minimal kscan), `sailstone.conf`, `sailstone.keymap`, `Kconfig.*`
- `build.yaml` — `nice_nano_v2` + `sailstone` (and `settings_reset`)
