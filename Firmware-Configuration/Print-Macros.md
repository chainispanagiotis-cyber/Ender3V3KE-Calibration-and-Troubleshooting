# Print Start and End Workflow

Snapshot: 2026-12-15  
Sources: `start_end.cfg`, `eddyng_macro.cfg`, `printer.cfg` and the exported v0.1 OrcaSlicer printer profile. The three firmware files were among the eleven files whose SHA-256 hashes matched the Golden Backup of 2026-12-13.

## OrcaSlicer integration

The exported printer profile contains the following start G-code:

```gcode
M140 S0
M104 S0
START_PRINT EXTRUDER_TEMP=[nozzle_temperature_initial_layer] BED_TEMP=[bed_temperature_initial_layer_single]
```

End G-code:

```gcode
END_PRINT
```

These calls depend on the compatible SimpleAF/Kalico macros installed on the printer. The slicer passes the temperatures; if omitted, the firmware macro defaults to 230 °C for the nozzle and 65 °C for the bed. These defaults are not material recommendations. Do not add a second automatic mesh calibration to the slicer start sequence without checking the firmware workflow.

## Stored preparation parameters

| Parameter | Value |
|---|---|
| Nozzle preheat for tap | 150 °C |
| Preparation velocity cap | 400 mm/s |
| Preparation acceleration cap | 10000 mm/s² |
| Preparation square corner velocity cap | 5.0 mm/s |
| Bed heating clearance | 50 mm Z |
| Bed warp stabilisation initial state | Disabled (`value: 0`) |
| Stop heaters during tap | True |
| Stop camera during tap | True, if running |
| Mesh scan method | Automatic |
| Adaptive mesh default | Enabled |
| Full mesh threshold | 75% of bed area (object bounding box) |

The preparation caps are bounded by the current runtime motion limits, not unconditional increases. For example, with the stored printer acceleration limit of 5000 mm/s², the preparation routine does not raise acceleration to 10000 mm/s². Bed warp stabilisation is implemented but disabled in the stored configuration; its runtime switch can change this behaviour.

## START_PRINT sequence

1. Cancel any outstanding cooldown and check filament presence when the configured runout sensor is available.
2. Save current motion limits, begin heating and apply preparation caps where needed.
3. Home if required, move to the configured heating clearance and wait for bed temperature. Optional bed warp stabilisation runs only when enabled.
4. Clear the previous mesh. The Eddy-NG hook waits for nozzle preheat, temporarily switches off heaters and stops the running camera if configured, then performs tap Z homing. After successful tap, the camera and heaters are restored as applicable; the bed and nozzle preheat targets are reached again.
5. Load a requested mesh profile or generate a new mesh. By default adaptive meshing is used, with full-bed meshing selected when the bounding-box threshold is reached. Explicit OrcaSlicer mesh bounds are also supported by the installed macro. The wrapper selects Automatic scanning.
6. Smart Park, wait for the requested final nozzle temperature, then perform Line Purge.
7. Restore the motion limits saved before preparation. Optional upstream hooks can modify the sequence.

## Purge and end-of-print settings

| Parameter | Stored value |
|---|---|
| Purge height | 0.5 mm |
| Purge margin | 15 mm |
| Purge filament amount | 48 mm |
| Purge flow rate | 12 mm³/s |
| End/cancel retraction | 7 mm |
| End/cancel park X, Y | 211, 213 mm |
| Requested parking Z lift | 45 mm (bounded by available Z travel) |
| Optional end cooldown | Disabled |
| Keep bed heated if stabilisation enabled | True (conditional) |

## END_PRINT sequence

Restore the saved motion limits, clear the active mesh, reset the Eddy-NG temporary tap offset, disable the configured runout sensor, retract and park when homed. Turn off heaters unless the conditional bed-heating feature applies, clear scheduled layer pauses, and disable motors and fans when the optional cooldown is not active. The configuration also provides separate cancellation and failure-handling routines.

## Scope and credits

This is a descriptive reference, not an installable macro package. It documents stored settings and code paths, not a new execution trace. No original third-party macro implementation is redistributed here. Runtime overrides, other hardware and upstream versions may behave differently.

See [Credits and Acknowledgements](../CREDITS.md), [Firmware Versions](Firmware-Versions.md), [Eddy-NG Configuration](EddyNG-Configuration.md) and [Bed Mesh](Bed-Mesh.md).
