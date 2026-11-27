# PhidgetsAccel2MIDI

A Max/MSP patch that converts **Phidgets accelerometer** data into MIDI messages.

## Description
- Reads three‑axis acceleration data from a Phidgets Accelerometer board.
- Maps the X, Y, Z values to MIDI Continuous Controllers (CC) or pitch‑bend for expressive control.
- Ideal for gestural musical interfaces and interactive installations.

## Installation
1. Plug a Phidgets Accelerometer (or any Phidgets board exposing acceleration) into a USB port.
2. Clone the repo and open `PhidgetsAccel2MIDI.maxpat` in Max/MSP.
3. Click **Connect**; the patch will automatically detect the device.

## Usage
- Adjust the scaling sliders to map raw acceleration ranges to appropriate MIDI value ranges (0–127).
- Route the MIDI output to a synthesiser, DAW, or external hardware.

## License
MIT – see `LICENSE`.
