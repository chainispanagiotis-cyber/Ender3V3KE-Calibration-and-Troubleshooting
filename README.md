# Ender-3 V3 KE — Calibration, Troubleshooting & Print Quality

## 🤝 Human & AI Collaboration

This project was developed through a collaboration between a 3D printing enthusiast (loyxten) and ChatGPT as a technical assistant.

Together, we spent many hours troubleshooting, experimenting, analyzing logs, investigating hardware and software issues, making mistakes, and learning from them.

We document our successes, failures, incorrect assumptions, and the lessons learned along the way.

Our goal is to share real-world experience and help other Ender-3 V3 KE owners avoid the same mistakes.

## 🎯 Project Objectives

- Printer stability and reliability
- First-layer adhesion
- Mechanical troubleshooting
- Dimensional accuracy
- Print quality and strength
- Repeatable calibration
- Independent monitoring and data analysis

Our priority is quality, accuracy and reliability rather than maximum printing speed.

## 🖨️ Hardware & Software

| Component | Configuration |
|---|---|
| Printer | Creality Ender-3 V3 KE |
| Nozzle | 0.4 mm |
| Platform | SimpleAF |
| Firmware | Kalico |
| Bed probe | BTT Eddy Duo |
| Probe software | EddyNG |
| Display | Nebula Pad / GrumpyScreen |
| Slicer | OrcaSlicer |
| Monitoring | Moonraker, Python and SQLite |
| Monitoring server | HP ProDesk G6 / Debian 13 |

## 📚 Documentation

- [Greek technical history — v0.1](Ender3V3KE-Technical-History-GR-v0.1.md)
- [English technical history — v0.1](Ender3V3KE-Technical-History-EN-v0.1.md)
- [OrcaSlicer calibrated profile bundle — v0.1](Ender3V3KE-Kalico-OrcaProfiles-v0.1.orca_printer)
- [OrcaSlicer profile documentation](OrcaProfiles-README-v0.1.md)
- [External diagnostic monitoring system — Preview v0.1](Ender3V3KE-Monitoring-v0.1.zip)
- [Monitoring documentation and installation guide](Monitoring-README-v0.1.md)
- [Baseline 01 — Technical analysis](Baseline-01-Report-v0.1.md)
- [Baseline 01 — Recorded print telemetry](Baseline-01-Body1-20261214.txt)
- [Firmware configuration and calibration](Firmware-Configuration/README.md)
- [Credits and acknowledgements](CREDITS.md)
- [Photographic evidence and calibration tests](Photos/README.md)
- Print quality tests — In progress

## December 27, 2026 — v0.3 Documentation

- [English technical update](Ender3V3KE-Technical-History-EN-v0.3.md)
- [Greek technical update](Ender3V3KE-Technical-History-GR-v0.3.md)
- [Release notes v0.3](Release-Notes-v0.3.md)

Updated findings include bed mesh evolution, reported
adhesion improvements, intermittent EddyNG warnings,
bridge defects and an OrcaSlicer slicing workaround.

Primary evidence and repeatability tests remain pending.
Previous firmware and profile snapshots remain unchanged.

## December 29, 2026 — v0.4-beta: Experimental USB Ethernet

- [English Ethernet technical report](Ender3V3KE-Ethernet-EN-v0.4-beta.md)
- [Greek Ethernet technical report](Ender3V3KE-Ethernet-GR-v0.4-beta.md)
- [Release notes v0.4-beta](Release-Notes-v0.4-beta.md)

Experimental CDC-NCM USB Ethernet on one modified KE, using K1C-targeted modules with upstream attribution. Validated bidirectional TCP, a completed PETG print and automatic driver loading/DHCP after a guarded reboot. Permanent autoboot is enabled. Cold-power boot, post-autoboot printing, automatic Wi-Fi fallback and long-term reliability remain pending. RX drops remain under investigation. No third-party binaries are included.

## 🔍 Lessons Learned

- Never assume that a single component causes every failure.
- Always verify the nozzle diameter in the slicer.
- Investigate hardware and software separately.
- Change one parameter at a time whenever possible.
- Keep backups of working configurations.
- Firmware-reported positions are not independent physical measurements.
- Successful prints do not automatically prove mechanical strength.

## 📊 Project Status

- [x] Hardware maintenance
- [x] OrcaSlicer profile reconstruction
- [x] Initial Pressure Advance calibration
- [x] Initial Flow Ratio calibration
- [x] Baseline print monitoring
- [ ] Dimensional accuracy testing
- [ ] Bridge and overhang testing
- [ ] Mechanical strength testing
- [ ] Filament comparison
- [ ] Long-term repeatability
- [ ] Final configuration documentation
- [ ] Investigate intermittent EddyNG tap warnings
- [ ] Reproduce OrcaSlicer slicing incident
- [ ] Verify and archive Golden Backup V2

## ⚠️ Important Notice

This is an independent hobbyist project, not an official Creality guide.

All findings are based on experiments conducted on a specific modified printer. Results may differ on other machines.

Always verify compatibility and back up your configuration before making changes.

## 💬 Community

Feedback, suggestions, corrections and shared experiences are welcome.

## ❤️ Project Philosophy

Every failure is an opportunity to learn.

We do not simply want a printer that works.
We want to understand why it works.

---

Project started through human and AI collaboration.
Documentation is continuously evolving.

Last updated: December 29, 2026.
