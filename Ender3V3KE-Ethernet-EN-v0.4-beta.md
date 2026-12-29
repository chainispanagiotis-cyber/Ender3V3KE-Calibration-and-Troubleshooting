# Ender-3 V3 KE — Experimental USB Ethernet (v0.4-beta)

**Test date:** December 29, 2026 (EET)  
**Status:** Experimental validation on one modified printer, not official Creality support.

## Objective and platform

Add wired networking without replacing the running kernel, flashing firmware or disabling the existing Wi-Fi. The tested printer runs SimpleAF, Kalico host `v2026.08.00-56-gac8513b5`, Linux 4.4.94 (MIPS32 R2, SMP PREEMPT), BusyBox 1.31.1 and BTT Eddy Duo/EddyNG. OrcaSlicer and Fluidd/Moonraker were used alongside the existing external monitoring server (HP ProDesk G6, Debian).

The adapter was a UGREEN/ASIX AX88179B (USB VID:PID `0b95:1790`), CDC-NCM configuration 2. The negotiated network link reported 1000 Mbit/s; the USB bus reported 480 Mbit/s signaling. Neither value represents measured application throughput.

## Upstream driver credit and compatibility

The three binaries came from [Zaknin/Creality-K1C-ethernet-driver](https://github.com/Zaknin/Creality-K1C-ethernet-driver), release v1.0.5 as used in the lab. Credit for the driver development belongs to the upstream contributors. The KE experiment is independent and does not imply official or upstream support. We did not run the K1C installer wholesale or redistribute its binaries.

A configuration backup was saved and verified before loading modules; this was not a new complete system image. Architecture, vermagic, exported symbol names and selected ELF properties were compared against the running KE kernel and a stock module. These checks do not prove ABI compatibility. The modules loaded without force, in dependency order: mii, usbnet, cdc_ncm. Initial storage was RAM-backed `/tmp`.

| Binary | SHA-256 |
|---|---|
| mii.ko | `a66d280aa643319a848260e8ade6373415a61e1e07c73e16dacd33f75ac497d8` |
| usbnet.ko | `8a582cb3f480f86126dacc2b7255b45efcb4fb58d591007e6ba653bee08da85d` |
| cdc_ncm.ko | `f12a6cc8faf904a72cb44e21e6ec520efe24b37ae9999a40a1ca0183517d7271` |

## Network tests

- `usb0` registered successfully. Initial DHCP lease was applied manually for testing.
- Ethernet-bound gateway ping: 300/300 replies over approximately five minutes, 0% observed loss, min/avg/max 1.803/1.967/3.651 ms.
- Parallel Wi-Fi/Ethernet initially showed asymmetric routing. A client-specific host route enabled bidirectional Ethernet traffic; packet capture verified this on the tested paths.
- OrcaSlicer accepted an upload using the Ethernet network profile. A separate capture during printing verified bidirectional TCP traffic through the printer adapter, not the original upload itself.
- Existing Wi-Fi monitoring remained operational. The Wi-Fi default gateway was retained. The selected workstation has a more-specific Ethernet route; this is not generalized failover.
- CDC-NCM emitted repeated link notifications at roughly 0.128-second intervals. `ethtool -s usb0 msglvl 3` suppressed link-category logging, including genuine link-change messages; it did not necessarily stop the underlying notifications. Carrier must be monitored separately.

## Quantitative observations

Print-test observation window: 22:15:11–23:18:07, 62 min 56 sec. Values are deltas across the entire window, including idle time and failed attempts.

| Metric | Initial | Final | Delta |
|---|---:|---:|---:|
| RX bytes | 1,024,362 | 6,305,450 | 5,281,088 |
| TX bytes | 1,983,973 | 51,801,826 | 49,817,853 |
| RX packets | 9,075 | 55,299 | 46,224 |
| TX packets | 3,621 | 59,167 | 55,546 |
| RX errors | 0 | 0 | 0 |
| TX errors | 0 | 0 | 0 |
| RX dropped | 614 | 2,510 | 1,896 |
| TX dropped | 0 | 0 | 0 |
| MemAvailable (KiB) | 122,052 | 120,572 | -1,480 |

Total traffic: 55.10 MB (decimal). Aggregate CPU busy time excluding idle and iowait: 12.36%, calculated from `/proc/stat` deltas. Short idle samples: interface down with modules still loaded 8.75%; interface up with original logging 9.64%; interface up with reduced logging 8.70%. These are not controlled statistical comparisons, peak measurements or a throughput benchmark. Zero interface errors does not imply zero dropped packets. The RX drop counter requires further investigation.

## Actual print validation

PETG calibration cube, 240°C nozzle, 70°C bed, 0.20 mm layers, approximately 17 minutes estimated. Two Cross Hatch attempts detached (one early, one near 95%). Cleaning was performed between attempts, and a filament-profile mismatch was noticed. The subsequent Grid attempt completed at 100%; a possible minor elephant foot was reported.

This confirms coexistence of printing and the active Ethernet configuration on this machine, before the reboot. It does not isolate infill as the cause of the earlier failures or prove Ethernet cannot affect printing under other conditions. EddyNG tap warnings predated the Ethernet experiment. Dimensional accuracy and strength were not measured.

## Persistent installation

The writable root overlay had approximately 272.3 MB available, and `/usr/data` had 4.7 GB available. The read-only `/rom` was unchanged. All three modules were copied into `/usr/data/ke-ethernet-lab/modules/`; the SHA-256 digests matched the originals.

Four scripts were created and syntax-checked: `load-modules.sh`, `dhcp-event.sh`, `start-ethernet.sh`, `boot-hook.sh`. The loader checks kernel release, module presence and adapter MAC. The launcher checks USB VID/PID. A separate `udhcpc` client uses a dedicated event script, with a /32 Ethernet address, a lower-preference LAN route and a workstation-specific route, leaving Wi-Fi default routing and DNS unchanged. The local addresses and adapter MAC are omitted from this public report.

`/etc/init.d/S99zz-ke-ethernet` is a new symlink to the boot hook. Existing init scripts were not edited. The hook starts the worker asynchronously. A `boot-once` marker is removed and synced before the guarded loading attempt. The launcher skips loading if the adapter is absent at its boot-time check. This is not a guaranteed recovery mechanism for every kernel fault.

### Guarded reboot result

At 23:35 a full Linux reboot was verified. All three modules loaded automatically, `usb0` was UP/LOWER_UP and DHCP obtained a lease of 86400 seconds. Both Wi-Fi and Ethernet DHCP clients were running. The message level was 3; 5/5 Ethernet-bound pings succeeded, min/avg/max 1.882/1.914/1.967 ms. RX/TX errors were zero and RX dropped was 27. The one-time marker was consumed. The Eddy RP2040 disconnected and re-enumerated as `ttyACM0` around 80 seconds after boot; cause unknown.

At 23:37 the persistent `boot-enabled` marker was created and synced. The scripts do not depend on the G6. Cold power-on with the G6 off, repeated boots, DHCP renewal and a print after autoboot are not yet verified.

### Recovery and limitations

On this specific lab installation, while idle and cooled, an administrator can remove `/usr/data/ke-ethernet-lab/boot-enabled` and `/usr/data/ke-ethernet-lab/boot-once`, sync and reboot to disable subsequent automatic loads. If access is lost, safely power off, disconnect the USB Ethernet adapter and start again. The adapter check is designed to skip loading in that case. No existing modules should be unloaded during printing. This report is not a turnkey installer. Out-of-tree kernel modules can cause instability even when initial tests succeed.

## Beta checklist

- [x] Temporary module loading, Ethernet connectivity and bidirectional TCP capture.
- [x] Five-minute gateway ping test.
- [x] One completed PETG print with active Ethernet, before reboot.
- [x] Persistent module storage and successful guarded Linux reboot.
- [x] Permanent autoboot marker enabled.
- [ ] Cold-power boot, repeat boots and print after autoboot.
- [ ] DHCP renewal/expiry and cable disconnect/reconnect.
- [ ] Ethernet-primary routing and verified automatic Wi-Fi fallback.
- [ ] RX-drop classification, sustained throughput and extended telemetry.
- [ ] Investigate Eddy reconnect against a non-Ethernet baseline.
- [ ] Golden Backup V2 and independent hardware replication.

## Conclusion

USB Ethernet is experimentally functional on the tested modified KE, including real printing and an autonomous software reboot. This is a feasibility milestone, not a stable release, universal compatibility declaration or official Creality guide. Both successful and failed observations are retained.
