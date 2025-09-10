#### 3. **Configuration**
```markdown
# Configuration

## WebUI
- **Drives & Config**: set fan curves, thresholds, overrides.
- **Serial Tab**: run PING/STATUS/VERSION/TEST commands; use PWM slider.
- **Link Updates**: shows firmware version and update availability.

## Environment Variables
- `FANBRIDGE_SERIAL_PORT` = preferred port (blank = auto-detect).
- `FANBRIDGE_SERIAL_BAUD` = default 115200.
- `FANBRIDGE_SECURE_COOKIES` = set `1` when serving over HTTPS.
- `FANBRIDGE_CONFIG` = override config path (`/config/config.yml`).
- `GUNICORN_WORKERS` = default 2.
- `GUNICORN_TIMEOUT` = default 30s.