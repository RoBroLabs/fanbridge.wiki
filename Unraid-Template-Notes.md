# Unraid Template Notes

- Map `/dev/serial/by-id` (read-only).
- Bind `/var/local/emhttp/disks.ini` (read-only).
- Leave `FANBRIDGE_SERIAL_PORT` blank for auto-detect.
- Device mapping preferred over bind-mounting raw TTY paths.