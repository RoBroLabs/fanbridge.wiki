# Troubleshooting

- **"Operation not permitted"** → use `--device=/dev/ttyACM0`, not bind mounts.
- **Serial not found** → map `/dev/serial/by-id` read-only, ensure device mapping.
- **Logs empty** → ring buffer holds recent entries only; use download.
- **Link Updates wrong** → update to latest image (CAP_SYS_ADMIN fix).