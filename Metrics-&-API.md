# Metrics & API

## Prometheus Metrics
- `fanbridge_http_requests_total{method,code}`
- `fanbridge_serial_commands_total{kind,status}`
- `fanbridge_serial_open_failures_total`

## Selected API Endpoints
- `GET /api/status` → overall view.
- `GET /api/serial/status` → serial connection.
- `POST /api/serial/send` → send raw line.
- `POST /api/serial/pwm` → set PWM percent.
- `GET /api/rp/status` → firmware update info.
- `GET /api/logs` → live logs.
- `POST /api/settings` → update config.
- `GET /health` → health check.