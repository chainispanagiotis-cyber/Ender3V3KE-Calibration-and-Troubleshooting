# Ender-3 V3 KE — Reliability and Print Quality

**Documentation revision:** v0.3
**Date:** December 27, 2026
**Status:** Ongoing experimental investigation

## Human & AI Collaboration

Real-world experiments by loyxten, mechanical assistance
by Spyros, and technical analysis with ChatGPT.

This document extends the previous v0.1 and v0.2
documentation without replacing historical evidence.

## 1. Mechanical stability

Following the December 13 maintenance, substantially
reduced Y-carriage play and improved printing consistency
were reported. This maintenance was already documented
in v0.1 and is not a new discovery.

Independent displacement measurements remain unavailable.
Occasional regional first-layer failures were still observed.

## 2. Bed mesh evolution

| Reference | Minimum mm | Maximum mm | Range mm |
|---|---:|---:|---:|
| Earlier Rapid tests | — | — | ~0.900 |
| Earlier Automatic tests | — | — | ~0.690–0.700 |
| December 15 published snapshot | -0.233881 | 0.593952 | 0.827833 |
| December 17 reported Rapid scan | -0.200504 | 0.354116 | 0.554620 |

The December 17 measurement was reported with
100 measurement points and a bed temperature of 60°C.

The newer range is 33.0% smaller than the published
December 15 snapshot and approximately 38.4% smaller
than the earlier approximate Rapid result.

These are descriptive comparisons, not proof of
absolute bed flatness or probe accuracy. Identical
measurement conditions have not been established.
The complete newer measurement matrix remains pending.

## 3. First-layer adhesion and PEI cleaning

By December 21, the owner reported excellent adhesion
after adopting a revised cleaning procedure following
advice from local Creality support:

- Wash the cooled removable plate with lukewarm water
  and mild dishwashing liquid.
- Rinse and dry thoroughly.
- Avoid touching the printing surface.
- Follow the plate manufacturer's instructions.

The contribution of cleaning has not been isolated
from mechanical maintenance and calibration.
Permanent damage from previous IPA use is not established.

## 4. EddyNG intermittent tap warnings

Reported messages include:

- EDDYng: Tap failed
- Probe completed movement before triggering

Warnings were observed during startup, including
the December 20 Eye Bolt job.

Successful prints have also been observed following
occasional initial warnings.

Root cause, retry behavior, thermal dependence and
repeatability remain unverified.

Full startup logs and accepted tap measurements
must be collected. Do not bypass probing errors.

## 5. Eiffel Tower and bridge quality

The lower Eiffel Tower section previously listed
as unfinished was reported completed in red PLA
without supports.

External appearance was reasonably good, but thin
beams, bridges and internal unsupported strands
showed localized defects.

Classification: completed with quality defects.

The final G-code, photographs and complete telemetry
are not attached to this revision.

A separate 0.12 mm experimental profile and small
bridge specimens are being investigated before
attempting the Colosseum model.

Reduced layer height alone does not guarantee
improved bridge performance.

## 6. OrcaSlicer slicing incident — December 27

An imported object named suport-pei-creality-slim.stl
produced the following messages:

- No layers were detected
- Objects are too close to others

Although the owner saw one object, the warning
referenced two similar object names.

Successful workaround:

1. Select the object.
2. Clone it.
3. Delete the original.
4. Slice again.

Slicing succeeded without changing print parameters.

Status: observed workaround, not a confirmed bug fix.
Root cause and reproducibility remain unknown.

Future investigation requires the exact Orca build,
original project, import steps and repeat testing.

## 7. Toolhead adapter board

Reported identification:

- Creality SKU: 2101030210
- Board: E3V3-NOZZLE-CON_V16
- Component: Toolhead Adapter Board / Module PCBA

Local Creality support agreed to provide a replacement
without charge. Receipt, revision compatibility and
operation have not yet been verified in this report.

No causal relationship with previous printing
failures has been demonstrated.

## 8. Firmware and configuration integrity

The December 15 published snapshot confirmed that
11 selected stored configuration files matched the
December 13 Golden Backup by SHA-256.

This does not establish current runtime configuration
or currently installed firmware versions.

The verified historical files remain unchanged.

## 9. Remaining investigations

- Repeat first-layer tests at multiple bed positions.
- Compare three Rapid and Automatic scans per mode
  under matched conditions.
- Capture complete EddyNG startup and retry logs.
- Verify bridge, overhang and fine-detail performance.
- Compare 0.20, 0.16 and 0.12 mm process profiles.
- Verify dimensional accuracy with physical measurements.
- Investigate mechanical strength with comparable specimens.
- Verify the original 0.2/0.4 mm nozzle mismatch metadata.
- Refine provisional Flow Ratio and material-specific PA.
- Investigate filament moisture using controlled comparisons.
- Verify current firmware and configuration hashes.
- Create Golden Backup V2 before firmware experiments.
- Evaluate long-term repeatability.
- Compare firmware telemetry with independent measurements.

## 10. Scientific limitations

Firmware-reported positions are not independent
physical measurements.

A completed print does not prove dimensional accuracy,
mechanical strength or long-term reliability.

No new firmware, physical calibration or validated
profile bundle is included in this documentation revision.

Reported observations must not be confused with
independently verified experimental evidence.

## Conclusion

The printer is showing improved reported reliability.
Several previously observed problems remain open.

Our objective is not simply to make the printer work,
but to understand why it works.

[Project README](README.md)
