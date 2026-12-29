# v0.4-beta — Experimental USB Ethernet & Autonomous Boot

December 29, 2026

This prerelease documents an experimental USB Ethernet implementation on a modified Creality Ender-3 V3 KE using K1C-targeted modules. No printer firmware flash or kernel replacement was performed.

## Validated
- ASIX AX88179B / CDC-NCM adapter, three modules loaded without force.
- 300/300 Ethernet-bound ping replies and bidirectional TCP capture.
- OrcaSlicer upload acceptance and one completed PETG cube while Ethernet was active, before reboot.
- 55.10 MB traffic during the observation window; zero RX/TX errors, but 1,896 additional RX drops.
- Persistent storage, independent boot hook, automatic module loading and DHCP after a guarded reboot.
- Permanent autoboot marker enabled; Wi-Fi remains the default network.

## Not yet validated
Cold-power boot, repeated boots, post-autoboot printing, DHCP renewal, general Ethernet-primary/Wi-Fi fallback, throughput, RX-drop causes and long-term reliability. One Eddy RP2040 reconnect was observed after reboot, cause unknown. Two earlier PETG attempts detached; the successful Grid attempt is not proof of infill causation.

## Documentation
- [English report](Ender3V3KE-Ethernet-EN-v0.4-beta.md)
- [Greek report](Ender3V3KE-Ethernet-GR-v0.4-beta.md)
- [Upstream driver project](https://github.com/Zaknin/Creality-K1C-ethernet-driver)

Independent hobbyist beta, tested on one machine. No third-party driver binaries are included. Previous firmware, calibration and profile snapshots remain unchanged.
