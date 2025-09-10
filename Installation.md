# Installation

## Requirements
- Unraid (recommended) or Linux host with Docker.
- USB serial microcontroller (Arduino/RP2040).
- Access to `/var/local/emhttp/disks.ini` (for Unraid).

## Quick Start (Unraid)
1. Install FanBridge from Community Apps.
2. Map your microcontroller device (prefer `/dev/serial/by-id/...`).
3. Bind `/var/local/emhttp/disks.ini` as read-only.
4. Start the container and open WebUI (`http://[IP]:8080/`).
5. On first run, set the admin user/password.

## Quick Start (Docker CLI)
```bash
docker run -d --name fanbridge --restart unless-stopped \
  -p 8080:8080 \
  -v /mnt/user/appdata/fanbridge:/config \
  -v /var/local/emhttp/disks.ini:/unraid/disks.ini:ro \
  -v /dev/serial/by-id:/dev/serial/by-id:ro \
  --device=/dev/ttyACM0 \
  -e FANBRIDGE_SERIAL_PORT=/dev/serial/by-id/usb-Your_Device \
  ghcr.io/robro92/fanbridge:latest