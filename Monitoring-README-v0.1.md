# Ender-3 V3 KE — External Diagnostic Monitor v0.1

Developed through collaboration between a 3D printing enthusiast and ChatGPT. This is a portable **preview** derived from the running Debian 13 / Kalico / SimpleAF / EddyNG installation, not an official Creality tool. No printer firmware modifications are required by the monitor.

## Features and limits

- Approximately 1 Hz collection of Moonraker status, temperature, position, extrusion and EddyNG fields.
- History sync and mapping of OrcaSlicer G-code layer comments to file positions; only active jobs are mapped. File size and layer metadata must match.
- Active mesh capture (10 seconds after previous run ends) and archive of saved `default` mesh (5 minutes after previous run ends), deduplicated by fingerprint. No new probing is triggered.
- Local SQLite dashboard, job comparison, plots, notes and CSV export. UI is currently Greek. Notes modify only the local notes database; printer API requests are GET only.
- Positions and extrusion are firmware estimates, not independent mechanical measurements. Samples may miss brief events. Layer coverage depends on the slicer and Moonraker metadata. The collector stores idle samples too; no automatic database retention is included.
- Camera UI expects `/camera/stream` and `/camera/snapshot` routes on a separately configured reverse proxy; no camera server/proxy is included. Core diagnostics do not depend on camera access.

## Requirements

Linux with systemd user services (original host Debian 13), Python 3 standard library with SQLite >= 3.42 and JSON functions, curl, a reachable trusted LAN Moonraker endpoint with history enabled. The collector expects the exact objects `temperature_sensor btt_eddy`, `temperature_sensor btt_eddy_mcu`, `probe_eddy_ng btt_eddy`, `gcode_macro BED_MESH_CALIBRATE` (including `scan_type`), plus the standard motion, extruder, fan and print objects. Other probe names/firmware require adapting the collector; no generic compatibility is claimed. No authenticated Moonraker support is included; do not disable authentication to make this work.

## Fresh installation only

Do not install over an existing monitor or its databases. Back up any existing installation. Extract the archive and open a terminal in its top-level directory. Run as the intended non-root user:

```sh
# Debian prerequisites (only if needed)
sudo apt install python3 curl
# Refuse to overwrite existing files
if [ -e "$HOME/printer-monitor" ]; then
  echo 'Existing monitor: stop here and use a separate test account.'
else
  cp -r printer-monitor "$HOME/printer-monitor"
fi
```

Proceed only if the new directory was created above. Copy the configuration example and edit it to use the real printer URL (no trailing slash):

```sh
cd ~/printer-monitor
cp monitor.env.example monitor.env
chmod 600 monitor.env
nano monitor.env
python3 init_db.py
set -a; . ./monitor.env; set +a
curl -fsS --max-time 5 "$MOONRAKER_URL/server/info"
```

If initialization or connectivity fails, stop and diagnose before enabling services. To test manually, run `python3 collector.py` for several samples, then Ctrl+C. Run `python3 server.py` in a separate terminal and visit http://127.0.0.1:18769/ on that host. Stop the manual server with Ctrl+C before enabling its service.

From the extracted archive directory (not ~/printer-monitor), check that none of the `printer-diagnostic-*` units already exist in `~/.config/systemd/user/`, then:

```sh
mkdir -p ~/.config/systemd/user
cp -n systemd/* ~/.config/systemd/user/
systemctl --user daemon-reload
systemctl --user enable --now printer-diagnostic-collector.service printer-diagnostic-web.service
systemctl --user enable --now printer-diagnostic-mesh.timer printer-diagnostic-full-mesh.timer printer-diagnostic-history.timer
systemctl --user status printer-diagnostic-collector.service printer-diagnostic-web.service
systemctl --user list-timers
```

User services require an active user manager; enable lingering only if desired and permitted by your administrator. Check collector logs with `journalctl --user -u printer-diagnostic-collector.service -n 30`. Stop services and timers with `systemctl --user disable --now` followed by the same five unit names. This does not remove data.

## Access and privacy

The web server binds to 127.0.0.1:18769. For a remote Linux host, use an SSH tunnel from your computer: `ssh -N -L 18769:127.0.0.1:18769 user@monitor-host` and open http://127.0.0.1:18769/. Do not expose this unauthenticated server to the Internet. Notes can be edited by anyone with access to the dashboard. Use an authenticated reverse proxy if broader access is needed. The monitor stores filenames, job metadata, temperatures and user notes locally; do not publish raw databases or logs without review. Keep an eye on database growth and back it up using SQLite's backup facility.

## Publication changes and validation

The six original Python scripts, HTML and eight systemd units are retained. The private printer URL is replaced with `MOONRAKER_URL`, configured through a local environment file. Added initial database schemas from the live installation, a fresh-install initializer, and documentation. Camera UI is explicitly labelled optional and defaults to no vertical flip. Existing installation has not been changed. No actual user databases, G-code, backups or private network addresses are included.

Local validation: Python compilation, fresh SQLite initialization, schema integrity and localhost API smoke tests. Live Moonraker integration, service activation and camera proxy on a clean external machine remain unverified. Treat this as a preview, not a fully certified installer.
