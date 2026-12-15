# Ender-3 V3 KE — From Instability to Measurable Print Quality

**Technical history and troubleshooting guide — version 0.1**  
Reference date: December 15, 2026  
Status: draft pending verification, not a final installation guide.

## 1. Purpose and Human–AI Collaboration

This project was developed collaboratively by a 3D printing enthusiast (loyxten) and ChatGPT as a technical assistant. Spyros contributed to mechanical troubleshooting and maintenance. The owner performed the physical experiments, while ChatGPT assisted with diagnostics, log analysis and documentation.

This report describes the real-world experience of modifying and testing an Ender-3 V3 KE in a home laboratory. Its purpose is not to present a universal solution, but to document failures, successes, diagnostic mistakes and the changes that led to a working baseline. The next phase focuses on repeatability, print quality and mechanical strength.

**Evidence terminology:** “Confirmed” means that a specific file, recording or observation supports the finding. “Reported” means that the finding comes from the test history but the primary record is not available here. “Under investigation” means that causation or repeatability has not yet been established.

## 2. Environment and Evolution

| Component | Configuration |
|---|---|
| Printer | Creality Ender-3 V3 KE, 220 × 220 × 240 mm |
| Physical nozzle | 0.4 mm |
| Original probe | CR-Touch |
| Replacement probe | BTT Eddy Duo with EddyNG |
| Platform | SimpleAF, Kalico, Moonraker |
| Display | Nebula with GrumpyScreen |
| Slicer | OrcaSlicer |
| Monitoring | Separate HP G6 running Debian, Moonraker API, SQLite and TXT logs |

Initially, the stock Creality environment was used with additional services and remote management features. The transition to SimpleAF/Kalico and Eddy Duo took place in late November and early December. On December 13, the reported versions were Kalico host `v2026.08.00-55-g01fa7edf`, mainboard MCU `v2026.08.00-19-g03eaee5c`, and Eddy MCU `v2026.08.00-36-g03d55ed1d`. These are historical snapshots, not a fresh verification of the currently installed versions.

## 3. Test Timeline

| Date (2026) | Event / result | Evidence |
|---|---|---|
| Nov 30 | Orca Cube completed and was visually assessed as nearly perfect by the owner. | Reported |
| Dec 1–7 | CR-Touch replaced with Eddy Duo; repeated tap and mesh calibrations. Thick-base prints succeeded, but adhesion was inconsistent on thin features, propellers and multi-part models. | Reported |
| Dec 4 | Bed-mesh failures before the model started; suspected mechanical play in the bed movement. | Reported |
| Dec 8–9 | Clean SimpleAF/EddyNG reinstallation and recalibration. PETG Cube and hotend fan duct cancellations were recorded with a correct 0.4 mm nozzle profile. | SQLite export and history |
| Dec 9–10 | Wave-like patterns observed in Rapid mesh. Automatic scanning produced a different map and a better first layer. A fan duct test passed its previous failure point but reportedly detached at 8%. | Reported; multiple changes |
| Dec 13 | Mechanical maintenance with Spyros. Reduced play, revised Eddy positioning and configuration changes were reported; four to five tests with one failure. | Reported; individual changes not isolated |
| Dec 14 | Review of old G-code for brittle spool mounts revealed a reported 0.2/0.4 mm nozzle-profile mismatch. Orca presets were reconstructed and PA and Flow calibrations performed. | History and configuration exports |
| Dec 14 | Body1: 442 layers, full completion, stable temperatures and a complete TXT monitoring log. | Confirmed by G-code and log |
| Dec 14 | GrumpyScreen display rotated 180° (`DISPLAY_ROTATE=2`); correct display and good touch response observed. | Observation and terminal output; persistence after reboot not verified here |
| Dec 15 | Eiffel Tower lower section: support-free test with brim around the four feet and the older PLA. The feet looked good at the last report. | In progress; bridging and completion not yet confirmed |

## 4. Failures and Lessons Learned

### 4.1 First-layer adhesion and Z

The first layer was sometimes very good and sometimes detached easily. Results also varied across the bed. The nozzle, tap, mesh, Z-offset, temperatures, mechanical movement and first-layer settings were investigated. No single cause was demonstrated to explain all failures. The Z axis and Eddy probe should not automatically be blamed for every printing issue.

### 4.2 Rapid versus Automatic mesh

Different mesh shapes were reported on this machine, with illustrative ranges of approximately 0.90 mm (Rapid) and 0.69–0.70 mm (Automatic). Switching to Automatic coincided with improvement. These ranges do not establish which map is absolutely accurate and are not a universal assessment of EddyNG. Repeated measurements under identical conditions and independent physical checks are needed.

### 4.3 Mechanical maintenance

Maintenance with Spyros improved the observed results. However, complete before-and-after measurements of mechanical play are unavailable, and individual changes were not tested in isolation. The history also reports changing `sensor_type` from `ldc1612` to `btt_eddy`, recalibration, and acceleration of 5,000 instead of 8,000 mm/s². Before these are published as the final configuration, they must be checked against the December 13 Golden Backup. The same applies to the final Input Shaper frequencies and current `tap_adjust_z`.

### 4.4 Incorrect nozzle profile

The physical nozzle is 0.4 mm. Earlier troubleshooting identified files reportedly sliced using a 0.2 mm profile, while the spool mounts exhibited very low strength. Such a mismatch can affect toolpath planning, wall thickness and bonding. It does not by itself prove the sole cause of every fracture.

Two older settings exports from December 14 confirm Flow 0.98, outer wall speed 200 mm/s, first-layer infill speed 105 mm/s and a change from Gyroid to Aligned Rectilinear between the two jobs. The exact old `nozzle_diameter` value still needs to be attached from the original G-code or corresponding metadata because it is absent from the particular filtered comparison excerpt.

### 4.5 Filament and STL geometry

Moisture, filament diameter and PLA quality were considered possible causes, but the older PLA has not been proven defective. Tests using the same material after the corrections are useful for diagnosis. The original Eiffel Tower STL contained non-manifold edges. Repair in Orca enabled slicing, but the Preview must still be inspected: successful G-code generation does not establish that the geometry is ideal.

## 5. Baseline 01 — Working PLA Profile, December 14, 2026

The following values were checked against the uploaded Body1 G-code, except for PA, which is supported by the runtime log. They apply to this printer, nozzle and specific material.

| Parameter | Value |
|---|---|
| Printer preset | `Ender-3 V3 KE 0.4 - Kalico` |
| Process preset | `0.20mm Standard - KE Kalico` |
| Filament preset | `Generic PLA - KE Kalico` |
| Nozzle / layer / first layer | 0.4 / 0.20 / 0.20 mm |
| Nozzle / bed temperature | 220 / 55 °C |
| Flow Ratio | 1.03 (provisional calibration at the upper end of the test) |
| PA | 0.036, with no Orca override in this G-code |
| Max volumetric speed | 12 mm³/s |
| First layer / first-layer infill | 50 / 50 mm/s |
| Outer wall / top surface | 100 / 60 mm/s |
| Travel | 400 mm/s |
| Default / outer / first-layer acceleration | 5,000 / 4,000 / 1,000 mm/s² |
| Wall generator | Arachne |
| Default / first-layer / outer / inner widths | 105% / 125% / 105% / 112.5% |
| Walls / top / bottom | 2 / 4 / 4 |
| Infill | 15%, Aligned Rectilinear |
| Elephant foot / XY contour / XY hole | 0 / 0 / 0 mm |
| Cooling | 0% on first layer, 100% thereafter |
| Supports / brim (Body1) | Disabled |
| Start / end | `START_PRINT EXTRUDER_TEMP=220 BED_TEMP=55` / `END_PRINT` |

The PA Pattern showed a visually acceptable range of approximately 0.030–0.045, so 0.036 was retained. The Flow Ratio YOLO test produced the visually preferred sample at +0.05, changing the initial 0.98 to 1.03. Because this was at the upper end of the test, it is not a proven optimum. Two walls and 15% infill do not constitute a certified profile for load-bearing parts.

## 6. Baseline 01 — Body1 Monitoring Results

Source: `printer-live-20261214-212134.txt` (December 14, 2026). The Greek technical report records a programmatic review alongside the exported G-code `pa_pattern_100_4000_PLA_7m29s(2).gcode`, whose old name was retained when the file was replaced.

| Measurement | Result |
|---|---|
| Job name | `Body1_PLA_1h31m.gcode` |
| Status | complete, 100% |
| Start / finish | 21:21:55 / 22:58:04 |
| Elapsed time | 1 h 36 min 09 s (including preparation) |
| Slicer estimate | 1 h 31 min 17 s |
| Job samples | 2,555 |
| READ ERROR | 0 |
| G-code layers | 442, nominal height 88.4 mm |
| Nozzle during SCV=7 phase, target 220°C | 218.82–220.90°C, mean 220.00°C |
| Bed during same phase, target 55°C | 54.49–55.75°C, mean 55.00°C |
| PA | 0.036 in all job samples |
| Runtime FlowFactor | 1.0 in all samples (slicer correction incorporated in G-code) |
| SCV | 5 → 7 → 5 |
| Maximum calculated flow in samples with motion and positive extrusion, SCV=7 | 12.01 mm³/s |
| Orca estimate | 13,408.04 mm filament / 39.99 g |
| Kalico report | 13,455.04 mm filament / approximately 40.13 g (assuming density 1.24 g/cm³) |
| Filament length difference | +47.00 mm, approximately +0.35% |

The filter SCV=7 and targets 220/55 contains 2,448 samples. The analysis uses snapshots approximately every two to three seconds, not a continuous record of every move. Consumption figures are not derived from weighing; the difference may include the purge. Brief positive extrusion peaks while the toolhead is stationary may correspond to unretraction. They do not establish equivalent plastic flow through the nozzle. `Layer=None` means that layer number was not recorded.

The measurements indicate thermal stability and consistent execution. They do not independently establish dimensional accuracy, mechanical strength or actual filament feed. Physical testing of the completed object is still pending in this report.

## 7. Independent Monitoring and Its Limitations

The HP G6 collects data through Moonraker without taking control of the printer. Temperatures, reported positions and speeds, printing parameters and job history are recorded. An important finding is that homing coordinates may contain temporary values outside the physical limits, for example Z=363.458 mm during initial homing in the log. This does not indicate physical movement to that height.

Future investigations include a dial indicator for small static Z displacements, independent linear encoders and a filament encoder. No such system has been installed or validated. Component selection and measurement should be conducted separately from the working configuration.

## 8. Eiffel Tower — Quality and Bridging Test

The exported G-code `Eiffel_a_119mm (2)_PLA_7h47m.gcode` confirms the Baseline 01 settings, a nominal time of 7 h 47 min and 95.51 g, without supports or brim. In a Preview with supports enabled, the estimate rose to 9 h and 109.47 g. The critical platform appears as Bridge at Z=53.20 mm, layer 266.

On December 15, the owner reported starting a new variant with brim, without supports and using the older PLA. The final G-code with brim, full monitoring log and final result are not yet available. This is not presented as a completed successful print.

## 9. Next Phase — Quality Rather Than Constant Intervention

1. Preserve Baseline 01 as a backup and keep experimental settings separate. Verify the active firmware/configuration without changing it.
2. Test the first layer at several bed locations: photographs, repeatability and adhesion notes.
3. Dimensional accuracy: print a 20 mm cube, measure X/Y/Z with calipers after cooling, and record the maximum deviation rather than appearance alone.
4. Bridge/overhang tests: evaluate different spans and angles. Record span length, sagging and nozzle collisions.
5. Surface quality and detail: print the same STL at 0.20 and 0.16 or 0.12 mm using separate process presets; compare time, appearance and dimensions.
6. Strength: repeat the old brittle spool mount with the correct nozzle profile and record fracture/bonding under comparable conditions. This does not certify the parts for load-bearing or safety-critical applications.
7. Materials: create a separate copy of the filament preset for SUNLU PLA Rainbow 01 and later PETG. Check temperature, Flow, PA and volumetric limit for each material. Mechanical calibration does not need to be repeated for every spool change.
8. Repeat representative tests three times to investigate consistency before describing the printer as fully stable.

**Rule:** make one deliberate change per test, using identical geometry and conditions as similar as possible. Record failed jobs as well as successful ones. Speed does not take priority over quality.

## 10. Print Test Log Template

| Field | Entry |
|---|---|
| Test ID / date | |
| STL / version and G-code | |
| Filament / color / batch / drying | |
| Printer / process / filament preset | |
| Single deliberate change | |
| Estimated / actual duration | |
| First layer and adhesion | |
| Bridges / surface / detail | |
| Dimensions and weight | |
| Strength / testing method | |
| Result (success, failure, incomplete) | |
| Photos / log / conclusion | |

## 11. Reference Files and Proposed Publication

- Complete Body1 log: `printer-live-20261214-212134.txt`. SHA-256 recorded in the Greek report: `d92a256ad8d86258308386d24c2f3529e4238e06755c874fe3029fd50a5db5b4`.
- Body1 G-code: `pa_pattern_100_4000_PLA_7m29s(2).gcode` (the filename does not describe the content).
- Older G-code comparisons: terminal exports from December 14 at 14:54 and 18:27; SQLite export at 14:50.
- Eiffel G-code without brim: `Eiffel_a_119mm (2)_PLA_7h47m.gcode`.
- Conversation history from November 30 to December 15, photographs and December 13 Golden Backup (original still pending review).

The proposed separate GitHub repository is `Ender3V3KE-Calibration-and-Troubleshooting`, with a README, timeline, troubleshooting guide, profiles, measurements and photographs. Configuration files, logs and scripts must be reviewed for private information, passwords, network addresses, paths and licensing before public release. Third-party STL or G-code files should not be published without checking the applicable rights. The existing camera repository does not need to change. No printer changes or public publication were made while preparing the original report.

---

[Original Greek technical history — v0.1](Ender3V3KE-Technical-History-GR-v0.1.md)

English translation of the Greek v0.1 draft. Reported findings and pending verification have been preserved; no new tests are claimed in this translation.
