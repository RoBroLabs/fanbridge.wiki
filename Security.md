# Security

- In-app password authentication.
- CSRF protection on POST/PUT/DELETE.
- Headers: X-Content-Type-Options, X-Frame-Options, Referrer-Policy.
- CSP: same-origin only (Ko-fi iframe allowed).
- Runs unprivileged — no need for `--privileged`.
- Use HTTPS + `FANBRIDGE_SECURE_COOKIES=1` for secure cookies.