# OrcaSlicer profiles — v0.1

Exported from a specific modified Creality Ender-3 V3 KE on 2026-12-15. Developed through hands-on experimentation by loyxten with ChatGPT as a technical assistant.

## Bundle

[Ender3V3KE-Kalico-OrcaProfiles-v0.1.orca_printer](Ender3V3KE-Kalico-OrcaProfiles-v0.1.orca_printer)

Contains three user presets: `Ender-3 V3 KE 0.4 - Kalico`, `Generic PLA - KE Kalico`, and `0.20mm Standard - KE Kalico`. Preset JSON version field: `2.3.2.90` (not necessarily the installed application version).

The bundle was inspected for network addresses, credentials and access keys; none were found. Its contents are unchanged from the original export. No custom bed model or texture is included.

## Compatibility and safety

- These presets inherit OrcaSlicer built-in Creality Ender-3 V3 KE 0.4 nozzle, Generic PLA and 0.20mm Standard presets. They are not a complete standalone snapshot of all resolved settings; inherited values may depend on the OrcaSlicer version.
- Machine start G-code calls `START_PRINT EXTRUDER_TEMP=[nozzle_temperature_initial_layer] BED_TEMP=[bed_temperature_initial_layer_single]` after `M140 S0` and `M104 S0`. End G-code calls `END_PRINT`.
- These macros must already exist and accept the supplied parameters in the target firmware. The bundle does not install Kalico, SimpleAF, EddyNG, or any firmware macros.
- Do not use this blindly on stock firmware or other printers. Verify probing, homing, heating, mesh handling, travel limits, and start/end behavior before printing.
- The saved printer defaults still reference stock Creality filament and process presets. Select the three named custom presets manually after import and inspect the resulting G-code.
- Pressure Advance and nozzle/bed temperatures are not explicitly overridden in the exported filament JSON. Check inherited values and the actual firmware configuration. The project's 0.036 PA and 220/55 °C PLA baseline are machine-specific, not universal settings.
- Motion limits and jerk fields are slicer settings, not measured hardware performance. The exported XY jerk fields are 7; verify compatibility with the actual firmware.
- Back up existing presets before import. Import and printing on a separate machine have not been independently tested.

## Explicit saved overrides

| Setting | Value |
|---|---|
| Nozzle | 0.4 mm |
| Build volume | 220 x 220 x 240 mm |
| Filament flow ratio | 1.03 |
| Maximum volumetric speed | 12 mm³/s |
| Retraction | 0.5 mm at 30 mm/s |
| Z-hop | 0.2 mm, normal lift |
| Outer wall speed | 100 mm/s |
| Top surface speed | 60 mm/s |
| Initial layer infill speed | 50 mm/s |
| Elephant foot compensation | 0 mm |
| XY hole compensation | 0 mm |
| Sparse infill pattern | Aligned Rectilinear |

## Status

Initial working baseline, not a universal or final quality profile. Long-term repeatability, dimensional accuracy, and strength tests remain in progress. Calibrate for your own filament and machine.
