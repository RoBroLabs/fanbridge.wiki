Below is a ready-to-paste wiki page covering install, configuration, features, security, troubleshooting, and release workflow for FanBridge.

Overview

FanBridge reads Unraid drive temperatures and bridges them to an external microcontroller (Arduino/RP2040) over USB serial to control PWM fans.
Designed to run unprivileged on Unraid with a simple device mapping. No in-container firmware flashing; the UI shows “Link Updates” info only.
Ships with a secure-by-default web UI, basic metrics, and production guidance.
Features

Drive → PWM mapping via custom fan curves and overrides.
USB serial control of microcontroller (PING/STATUS/VERSION and PWM set).
Link Updates (view-only): controller version, manifest URL, “latest” version, update availability.
Logs viewer with default download window set to last 24h.
In-app username/password auth; CSRF protection; rate limiting.
Basic Prometheus metrics at /metrics.
Optional secure cookies; standard security headers and CSP.
Persistent footer links (GitHub, Donate, API, Health, Support).
Requirements

Unraid (recommended) or any Linux host with Docker.
USB serial microcontroller (Arduino/RP2040).
For Unraid, access to /var/local/emhttp/disks.ini (read-only bind into container).
Quick Start (Unraid)

Install the app from Community Applications (or your user template).
Set Device mapping for your microcontroller:
Prefer mapping the by-id device: /dev/serial/by-id/usb-...
Alternatively map /dev/ttyACM0 or /dev/ttyUSB0
Add Path mapping (recommended):
Host: /dev/serial/by-id → Container: /dev/serial/by-id (Read-only)
Bind Unraid disks.ini:
Host: /var/local/emhttp/disks.ini → Container: /unraid/disks.ini (Read-only)
Optional environment variables:
FANBRIDGE_SERIAL_PORT = /dev/serial/by-id/usb-... (leave blank to auto-detect; the app prefers by-id when present)
FANBRIDGE_SERIAL_BAUD = 115200 (default)
FANBRIDGE_SECURE_COOKIES = 1 (enable when serving over HTTPS)
Start the container and open the WebUI (default http://[IP]:8080/).
On first run, set the admin user/password.
Quick Start (Docker CLI)

Map your device and disks.ini read-only; expose /dev/serial/by-id for stable paths.
Example:
docker run -d --name fanbridge
--restart unless-stopped
-p 8080:8080
-v /mnt/user/appdata/fanbridge:/config
-v /var/local/emhttp/disks.ini:/unraid/disks.ini:ro
-v /dev/serial/by-id:/dev/serial/by-id:ro
--device=/dev/ttyACM0
-e FANBRIDGE_SERIAL_PORT=/dev/serial/by-id/usb-Your_Device
ghcr.io/robro92/fanbridge:latest
Notes:

Use --device=/dev/ttyACM0 (or your by-id device) rather than bind-mounting the TTY path.
Leave FANBRIDGE_SERIAL_PORT empty to auto-detect; by-id will be preferred.
Configuration

Access the UI → Drives & Config:
Set HDD/SSD fan curves and override thresholds.
Optional “Apply to controller” (auto-apply) sends PWM periodically with hysteresis.
Serial tools (Serial tab):
PING/TEST/VERSION/STATUS commands.
PWM slider for quick sanity checks.
Link Updates (Serial tab):
Shows if a newer firmware is available for your selected board.
Flashing is intentionally disabled in the container; follow your normal microcontroller update process outside the container.
Environment Variables

FANBRIDGE_CONFIG: override config path (default /config/config.yml).
FANBRIDGE_SERIAL_PORT: preferred port; leave blank to auto-detect; by-id is preferred when present.
FANBRIDGE_SERIAL_BAUD: serial baud (default 115200).
FANBRIDGE_SECURE_COOKIES: set 1 for secure cookies when using HTTPS.
GUNICORN_WORKERS: worker processes (default 2).
GUNICORN_TIMEOUT: request timeout seconds (default 30).
Security

Authentication with password-protected UI; CSRF protection on mutating endpoints.
Security headers and CSP:
X-Content-Type-Options, X-Frame-Options, Referrer-Policy
CSP allows only same-origin scripts; Ko‑fi iframe is allowed for the support modal.
Enable HTTPS at your reverse proxy and set FANBRIDGE_SECURE_COOKIES=1 so session cookies use the Secure attribute.
The container runs unprivileged. No need for --privileged or cgroup rules when using proper Device mapping.
Metrics

Prometheus text endpoint at /metrics:
fanbridge_http_requests_total{method,code}
fanbridge_serial_commands_total{kind,status}
fanbridge_serial_open_failures_total
API Endpoints (selected)

GET /api/status → overall view + recommended PWM + serial summary.
GET /api/serial/status → serial availability/connection detail.
POST /api/serial/send → send a single line (JSON: { "line": "..." }).
POST /api/serial/pwm → set PWM percent (JSON: { "value": 0..100 }).
GET /api/rp/status → link updates info, controller version, board, manifest.
GET /api/logs → live logs; filters and pagination params available.
GET /api/logs/download → export logs; supports from_ts, to_ts, min_level.
POST /api/log_level → set runtime log level.
POST /api/settings, POST /api/curves, POST /api/reset_defaults → config endpoints.
GET /health → simple healthcheck.
Troubleshooting

“Operation not permitted” opening /dev/ttyACM0:
You bind-mounted the TTY path instead of mapping as a device.
Fix: use --device=/dev/ttyACM0 (or by-id device). Bind-mounting a TTY does not grant device cgroup access.
Serial not found:
Ensure /dev/serial/by-id is mapped read-only and a device is mapped.
If the by-id path changes, update FANBRIDGE_SERIAL_PORT or leave blank to auto-detect.
Link Updates shows “privileged: yes” incorrectly:
Fixed by checking CAP_SYS_ADMIN precisely; update to the latest image if you still see this.
Logs appear empty:
The in-memory ring buffer retains recent logs only. Use the download feature to fetch recent entries and diagnostics.
Releases & Images

Images are published to GHCR:
ghcr.io/robro92/fanbridge:latest
ghcr.io/robro92/fanbridge:X.Y.Z (tagged releases)
CI pushes edge and sha-<commit> tags to GHCR for main/master testing.
GitHub Releases are generated from fanbridge/RELEASE.md.
Unraid Template Notes

Use Device mapping for your controller (by-id preferred).
Map /dev/serial/by-id (ro).
Bind /var/local/emhttp/disks.ini (ro) to /unraid/disks.ini so FanBridge can read temperatures.
FANBRIDGE_SERIAL_PORT can be left blank; auto-detect prefers by-id when present.
Ko‑fi Support

Bottom-right “Support Me” button opens an in-app modal with a Ko‑fi iframe over HTTPS.
No external scripts are used; payments are handled securely by ko-fi.com.
Contributing

PRs welcome. For local development:
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements-dev.txt
Run with python fanbridge/container/app.py for local testing (sim mode for disks).
License & Credits

MIT License (see repository).
Thanks to the Unraid community and contributors for early feedback and testing.