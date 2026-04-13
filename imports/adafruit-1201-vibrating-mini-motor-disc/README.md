# Adafruit Vibrating Mini Motor Disc

Product ID: 1201

This import package is for the Adafruit PID 1201 vibrating mini motor disc:

- Type: off-board 2-wire eccentric rotating mass vibration motor
- Diameter: 10 mm
- Thickness: 2.7 mm
- Rated voltage: 2.5 V to 3.8 V
- Practical voltage range noted by Adafruit: 2 V to 5 V
- Current draw listed by Adafruit: 40 mA at 2 V, 60 mA at 3 V, 80 mA at 4 V, 100 mA at 5 V
- Speed: 11000 RPM at 5 V
- Weight: 0.9 g
- Polarity: red wire positive, blue wire negative

This is a loose wired motor, not a PCB module, so Adafruit does not appear to publish an EagleCAD board/schematic repository or a PID 1201 3D CAD model. For KiCad, treat this as an off-board load and choose the board-side termination footprint that matches the build.

Recommended KiCad mapping:

- Symbol: `Motor:Motor_DC` or `Device:Motor` for the motor itself.
- Pin naming: POS and NEG, matching the Fritzing package metadata.
- If wires solder directly to the board: use a 2-pad wire/solder footprint sized for the selected assembly method.
- If the motor is detachable: use the selected 2-pin connector footprint, then document the mating cable polarity.
- If driven from a microcontroller or haptic driver output: confirm the driver current capability. Adafruit lists up to 100 mA at 5 V and suggests transistor drive for full power control.

Fetched files:

- `P1012_datasheet.pdf`
- `Vibration Motor.fzpz`
- `assets/1201-01.jpg`
- `assets/1201-02.jpg`

Source details are recorded in `SOURCE.txt`.
