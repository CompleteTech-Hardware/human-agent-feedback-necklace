# Human Agent Feedback Necklace

KiCad project for the Human Agent Feedback Necklace by CompleteTech LLC - Timothy Gregg.

## Current Design Notes

- Controller: Seeed Studio XIAO ESP32-C6 DIP.
- LEDs: four cut NeoPixels from one Adafruit 2958 strip, daisy-chained for independent addressability.
- Haptics: four Adafruit DRV2605L haptic driver boards, each isolated on its own TCA9548A I2C mux channel for independent control.
- Power: LiPo input, MOSFET switch, Pololu 5 V boost rail for LEDs, and firmware current limits recommended for simultaneous LED and haptic output.

## Verification

Latest local KiCad checks passed:

- ERC: 0 violations
- DRC: 0 violations
- Unconnected items: 0
- Schematic parity: 0

