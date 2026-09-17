# ZMK-SailStone

ZMK firmware config for **SailStone** — a standalone, wireless **fader volume controller** by Split Logic Keyboards. Up to eight slide faders on I2C VIK fader modules, reported to the PC over Bluetooth (or USB) as a vendor-page HID device that the [ZMK Volume Fader](https://github.com/Aleblazer/zmk-volume-fader) app reads.

Sibling to [LiberArk68](https://github.com/Aleblazer/ZMK-LiberArk68)'s dual-fader variant — same fader pipeline, but a one-piece BLE unit instead of split halves + a USB dongle.

## Hardware

- **MCU:** Xiao nRF52840 (or Xiao nRF52840 Plus) on the Split Logic VIK backbone board
- **Faders:** up to two [VIK fader modules](https://github.com/Aleblazer/VIK-Fader) — 2x or 4x — each an ADS1115 with FET-gated pots:

  | Slot | Module address | Pot gate (GP2) | ALERT/RDY (GP1) | Report axes |
  |------|----------------|----------------|-----------------|-------------|
  | VIK1 | `0x48` (JP1, default) | D1 = P0.03 | D0 (unused) | 1–4 |
  | VIK2 | `0x49` (cut JP1, bridge JP2) | D3 = P0.29 | D2 (unused) | 5–8 |

  Both slots share SDA/SCL (D4/D5). A 2x module uses AIN0/AIN1 only.
- **Battery:** the Xiao's LiPo pads (level reported over BLE)

## Choosing a build

GitHub Actions builds every slot combination. Flash the `sailstone-vik1_<size>-vik2_<size>` image matching the **module size in each slot**:

- A slot left **empty** is fine — that module's ADC fails its setup probe at boot and is never sampled, so e.g. `vik1_4x-vik2_4x` also runs a single 4x module in VIK1.
- A **2x module needs a 2x build** for its slot: in a 4x build its unused AIN2/AIN3 read a floating input and keep the module awake.

To build a combination by hand, list the base shield first, then one add-on per populated slot:

```yaml
- board: xiao_ble//zmk
  shield: sailstone sailstone_vik1_4x sailstone_vik2_2x
```

Coming from the old nice!nano build, flash `settings_reset` first (wait ~5 s), then the SailStone image.

## Battery

With no key to wake it, the unit doesn't deep-sleep, so the faders' **idle** sampling is their standing cost. Each module powers all of its pots (330 µA each) for a whole scan, and the ADS1115 converts one input at a time, so a 4x module costs roughly 60 µA idle at the default 5 Hz (vs ~360 µA if it sampled at the 30 Hz moving rate). Each module idles independently. Tuning and the estimate table live in `boards/shields/sailstone/sailstone_faders.dtsi`.

## How it talks to the PC

The faders are emitted via the [zmk-hid-io](https://github.com/Aleblazer/zmk-hid-io) fork's joystick interface, **entirely on a vendor HID page (0xFF00)** so neither Windows nor Steam treat it as a game controller. ZMK uses **USB when docked, Bluetooth (HID-over-GATT) otherwise**. In the app's setup wizard, move each fader to bind it — axes are fixed per slot, so gaps from a 2x module don't matter.

## Layout

- `config/west.yml` — manifest (ZMK + the analog-input and hid-io forks, pinned)
- `boards/shields/sailstone/`
  - `sailstone.overlay` — base shield: mock kscan, hid-io forwarder, I2C bus
  - `sailstone_faders.dtsi` — shared ADS1115 channel template, sampling/battery tuning, per-fader settings
  - `sailstone_vik1.dtsi`, `sailstone_vik2.dtsi` — one module per slot (address, gate pin, axes)
  - `sailstone_vik{1,2}_{2x,4x}.overlay` — the add-on shields
- `build.yaml` — every slot combination + `settings_reset`
