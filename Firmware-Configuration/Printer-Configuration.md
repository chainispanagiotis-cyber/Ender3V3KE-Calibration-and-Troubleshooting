# Verified Printer Configuration

Snapshot: 2026-12-15
Source: printer.cfg
Golden Backup: 2026-12-13 (identical SHA-256)

## Motion settings

| Parameter | Value |
|---|---|
| Kinematics | Cartesian |
| Maximum velocity | 500 mm/s |
| Maximum acceleration | 5000 mm/s² |
| Square corner velocity | 5.0 mm/s |
| Maximum Z velocity | 30 mm/s |
| Maximum Z acceleration | 300 mm/s² |

## Stepper configuration

| Axis | Rotation distance | Microsteps |
|---|---:|---:|
| X | 40 | 16 |
| Y | 60 | 16 |
| Z | 8 | 16 |
| Extruder | 7.53 | 16 |

## Configured axis limits

| Axis | Minimum | Maximum |
|---|---:|---:|
| X | -12 mm | 221 mm |
| Y | -20 mm | 223 mm |
| Z | -5 mm | 243 mm |

These are firmware motion limits, not the printable
build volume of 220 x 220 x 240 mm.

## Extruder

- Nozzle diameter: 0.400 mm
- Filament diameter: 1.750 mm
- Pressure advance: 0.036

## Saved Input Shaper

| Axis | Type | Frequency |
|---|---|---|
| X | MZV | 57.4 Hz |
| Y | EI | 33.6 Hz |

## Important notice

These values document one specific printer.
They are not universal calibration recommendations.

Do not apply these settings without checking
hardware compatibility and performing independent
calibration.

See [Credits](../CREDITS.md).
