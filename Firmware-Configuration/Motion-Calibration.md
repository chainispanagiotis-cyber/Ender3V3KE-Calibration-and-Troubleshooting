# Input Shaper and Pressure Advance

Snapshot: 2026-12-15

## Input Shaper

Calibration hardware: ADXL345 accelerometer.

| Axis | Shaper type | Saved frequency |
|---|---|---|
| X | MZV | 57.4 Hz |
| Y | EI | 33.6 Hz |

## Resonance tester configuration

| Parameter | Value |
|---|---|
| Accelerometer | ADXL345 |
| Axes mapping | z,y,x |
| Acceleration per Hz | 70 |
| Maximum test frequency | 90 Hz |
| Sweeping period | 1.2 s |
| Probe position | 117.5,117.5,100 |

## Pressure Advance

- Saved firmware value: 0.036
- Calibration method: OrcaSlicer PA Pattern
- Visually acceptable range: approximately 0.030-0.045
- Retained value: 0.036

Baseline 01 telemetry reported pressure advance
of 0.036 throughout the recorded print.

## Flow Ratio

- Previous value: 0.98
- Provisional calibrated value: 1.03
- Method: OrcaSlicer Flow Ratio YOLO test

The selected sample was at the upper end of the
tested range. Further refinement may be required.

## Important limitations

These results are specific to this printer,
its mechanical condition and tested filament.

Independent calibration is required after hardware
changes or when using different materials.

## Related documentation

- [Printer Configuration](Printer-Configuration.md)
- [Baseline 01](../Baseline-01-Report-v0.1.md)
- [Credits](../CREDITS.md)
