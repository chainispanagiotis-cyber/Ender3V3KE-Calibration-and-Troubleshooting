# Baseline 01 — First successful monitored PLA reference print

**Date:** 2026-12-14 (local time, Europe/Athens)  
**Status:** Completed print; physical strength and dimensional accuracy not independently validated.  
**Project:** Ender-3 V3 KE — Calibration, Troubleshooting & Print Quality  
**Collaboration:** Real-world testing by loyxten, with ChatGPT as a technical assistant.

## Purpose

This reference run documents a completed print after rebuilding the OrcaSlicer profiles for the physical 0.4 mm nozzle. It provides a baseline for comparing future prints, not proof that every previous fault has been resolved.

## Recorded data

[Download or view the selected print log](Baseline-01-Body1-20261214.txt).

The original terminal log contains 2,566 lines, including a header, nine samples of the preceding calibration job, 2,555 samples of the Body1 job and the completion marker. The shared copy retains the header, all 2,555 Body1 samples and the completion marker. The preceding calibration samples were omitted. The remaining sample lines are unchanged. No IP addresses, credentials or absolute home paths were found in the shared log by a pattern scan.

SHA-256 of the shared copy: `1aa9282533e9e1a046f94c943a550f105793cfba3c6c08848ddebb7821c4ea37`

| Item | Result |
|---|---|
| G-code filename | `Body1_PLA_1h31m.gcode` |
| First recorded job sample | 21:21:55 |
| Last recorded job sample | 22:58:04 |
| Observed job duration | 1 h 36 min 09 s (including preparation) |
| Final reported state | `complete` |
| Final reported progress | 100% |
| Job samples | 2,555 |
| Logged read errors | 0 |
| Reported pressure advance | 0.036 throughout |
| Reported square corner velocity | 5 and 7 mm/s; final 5 mm/s |
| Reported runtime extrusion multiplier | 1.0 |
| Final reported filament usage | 13,455.043 mm |
| Calculated filament mass | 40.13 g, assuming diameter 1.75 mm and density 1.24 g/cm³ |

## Thermal and motion observations

To exclude warm-up, purge and shutdown, the following statistics use only `printing` samples with progress greater than zero and target temperatures of 220°C (nozzle) and 55°C (bed). This yields 2,425 samples, from 21:26:42 to 22:57:57. This explicit filter may produce slightly different ranges from earlier summaries using a different window.

| Parameter | Minimum | Mean | Maximum |
|---|---:|---:|---:|
| Nozzle (°C) | 218.82 | 220.00 | 220.55 |
| Bed (°C) | 54.49 | 55.00 | 55.15 |

Among those samples, 2,147 have positive reported motion speed and extruder velocity. Their mean reported motion speed is 83.51 mm/s, and the maximum calculated volumetric rate is 12.01 mm³/s. There are also 29 samples with zero reported motion speed and calculated volumetric rate above 12 mm³/s; these may reflect extruder-only movements such as unretraction, rather than deposition. The instantaneous cause is not independently established.

The Orca preview estimated 39.99 g of PLA. The firmware-derived estimate is 40.13 g, about 0.35% higher. Neither value is a measured weight.

## Important limitations

- This is a separate terminal log obtained by polling Moonraker approximately every two seconds, not an export from the continuous SQLite collector.
- Reported coordinates, velocity and extruder motion are firmware-derived, not measurements from independent encoders. During homing some reported coordinates exceed physical travel; these are not evidence of actual overtravel.
- Volumetric rate is calculated from reported extruder velocity and assumed filament diameter; actual material flow is not measured.
- `Layer=None` occurs throughout this log. Exact layer-by-layer analysis is not supported by this file alone.
- The slicer flow ratio of 1.03 is a profile setting, baked into generated extrusion commands; the runtime multiplier of 1.0 is not a contradictory measurement.
- A completed print does not establish dimensional accuracy, repeatability or mechanical strength. These remain future tests.

## Next steps

Repeat comparable prints, record physical mass and dimensions, inspect layer bonding and strength, and compare bridge and overhang performance with other materials. Keep the known working profiles unchanged while isolating individual test variables.
