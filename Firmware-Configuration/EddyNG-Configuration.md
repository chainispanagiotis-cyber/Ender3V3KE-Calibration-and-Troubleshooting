# BIGTREETECH Eddy Duo and Eddy-NG

Snapshot: 2026-12-15

## Hardware

- BIGTREETECH Eddy Duo
- RP2040 MCU
- Replacement of the original CR-Touch
- Eddy-NG probe implementation

## Verified probe settings

| Parameter | Value |
|---|---|
| Sensor type | btt_eddy |
| I2C bus | i2c0f |
| X offset | 0 mm |
| Y offset | 27 mm |
| Samples per second | 500 |
| Tap target Z | -0.250 mm |
| Tap samples | 5 |
| Tap maximum samples | 20 |
| Tap samples stddev | 0.008 mm |
| Tap use median | False |
| Saved tap drive current | 16 |
| Nozzle preheat for tap | 150 C |
| Stop heaters during touch | True |
| Default mesh scan method | Automatic |

## Practical observations

Rapid scanning produced visible wave-like patterns
in the bed mesh during earlier tests.

Automatic scanning produced more consistent results
on this particular printer.

This observation is hardware-specific and does not
establish a universal problem with rapid scanning.

## Privacy and calibration

The unique USB device identifier and sensor-specific
calibration data are intentionally not published.

Tap target Z is not the same as a live Z-offset.

Every installation requires independent calibration.

## Credits

- BIGTREETECH
- Eddy-NG contributors
- SimpleAF and Kalico contributors

See [Credits and Acknowledgements](../CREDITS.md).
