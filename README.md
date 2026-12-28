<!-- showcase:banner:start -->
<p align="center">
  <img src="docs/images/banner.png" alt="human-agent-feedback-necklace by CompleteTech LLC" width="100%">
</p>
<!-- showcase:banner:end -->

<!-- showcase:nav:start -->
**CompleteTech Hardware** · [All repositories](https://github.com/CompleteTech-Hardware) · [Contributing](https://github.com/CompleteTech-LLC/.github/blob/main/CONTRIBUTING.md) · [Security](https://github.com/CompleteTech-LLC/.github/blob/main/SECURITY.md)
<!-- showcase:nav:end -->

<div align="center">

# Human Agent Feedback Necklace

<!-- showcase:badges:start -->
![Type Hardware](https://img.shields.io/badge/type-Hardware-005ADD)
![License CC-BY-4.0](https://img.shields.io/badge/license-CC--BY--4.0-64748B)
<!-- showcase:badges:end -->

<!-- showcase:tagline:start -->
<!-- showcase:tagline:generated sha256=72d81ca97e67de30509e7fd4c61863f100ea50eb1781258a5103b49a2a359c4d -->
**Build a necklace that lets AI agents signal through lights and vibration, from KiCad files for an ESP32-C6 board.**
<!-- showcase:tagline:end -->

</div>

---

## About

KiCad project for the Human Agent Feedback Necklace by CompleteTech LLC - Timothy Gregg.

State: hardware design, unknown whether built; last design commit 2026-04-13 (later commits only touch the README). The repo holds the KiCad schematic, PCB, custom symbols and footprint, and BOM. It contains no firmware.

### Current Design Notes

- Controller: Seeed Studio XIAO ESP32-C6 DIP.
- LEDs: four cut NeoPixels from one Adafruit 2958 strip, daisy-chained for independent addressability.
- Haptics: four Adafruit DRV2605L haptic driver boards, each isolated on its own TCA9548A I2C mux channel for independent control.
- Power: LiPo input, MOSFET switch, Pololu 5 V boost rail for LEDs, and firmware current limits recommended for simultaneous LED and haptic output.

## Quick Start

Requires a recent KiCad release (schematic file format version 20260306). Open `human-agent-feedback.kicad_pro` in KiCad. `output.pdf` is a PDF in the repo root and `pcb-fab-bom.csv` is the carrier-board BOM. Vendor reference files for the off-board modules are under `imports/`.

Website: https://www.complete.tech

Repository: https://github.com/CompleteTech-Hardware/human-agent-feedback-necklace

## Development

Latest local KiCad checks passed:

- ERC: 0 violations
- DRC: 0 violations
- Unconnected items: 0
- Schematic parity: 0

## Notes

### Assembly Boundary

The KiCad PCB is a carrier/control board, not a single-board implementation of the full wearable. The on-board PCB assembly places only:

- BT1: board-side JST-PH battery connector for the Adafruit 3898 LiPo pack.
- C1-C3, F1, R1, U1, and U4.

The following are intentionally off-board modules or harnessed parts and are kept in the schematic/BOM for full-product assembly tracking:

- J1: Adafruit 6050 sunken USB-C breakout, wired power-only.
- LED1-LED4: cut Adafruit 2958 NeoPixel sections, chained U4 Y -> R1 -> LED1 -> LED2 -> LED3 -> LED4.
- M1-M4: Adafruit 1201 vibration motors.
- SW1: Pololu 2810 MOSFET switch.
- U2, U5, U6, U7: Adafruit 2305 DRV2605L haptic boards.
- U3: Pololu 4941 U3V16F5 boost regulator.
- U8: Adafruit 2717 TCA9548A I2C mux, with channels 0-3 feeding the four DRV2605L boards.

Use `pcb-fab-bom.csv` for carrier-board assembly. Use the KiCad full BOM for product-level sourcing and harness planning.

### Power Budget

Firmware must enforce the current budget for simultaneous visual and haptic feedback:

- NeoPixel worst case: 4 x 60 mA = 240 mA on `LED_5V` at full-white/full-bright.
- Haptic reserve before prototype measurement: 4 x 100 mA = 400 mA.
- Firmware operating target: keep aggregate LED current at or below 120 mA when haptics are active.
- Prohibited firmware state: all four motors active while LED1-LED4 are full-white/full-bright.

## License

Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); see [`LICENSE`](LICENSE).
Copyright (c) 2026 CompleteTech LLC. CompleteTech names and logos are reserved.

The vendor files in `imports/` and `footprints/` are not covered. They keep their own
licenses, such as CC BY-SA 3.0 for the Adafruit boards (see the `license.txt` next to them).

<!-- showcase:credit:start -->
<!-- generated-by: github-showcase-skill v=1.0.0 std=ct-std-v1 -->
<p align="center"><sub>README styled with <a href="https://github.com/CompleteTech-Skills/github-showcase-skill">github-showcase-skill</a> by CompleteTech LLC · <a href="https://github.com/CompleteTech-Skills/github-showcase-skill#quick-start">Get the skill</a></sub></p>
<!-- showcase:credit:end -->

<!-- showcase:footer:start -->
<p align="center">
  <a href="https://www.complete.tech">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/CompleteTech-Skills/github-showcase-skill/main/assets/brand/logo-dark.png">
      <img src="https://raw.githubusercontent.com/CompleteTech-Skills/github-showcase-skill/main/assets/brand/logo.png" alt="CompleteTech LLC" width="200">
    </picture>
  </a>
  <br>
  Built by <a href="https://www.complete.tech">CompleteTech LLC</a> · Innovation at Every Integration
</p>
<!-- showcase:footer:end -->
