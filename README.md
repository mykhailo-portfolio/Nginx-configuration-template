# Nginx reverse proxy – config template

Reusable nginx config and snippets for a server-side reverse proxy (no Docker). Copy into your server's nginx config dir (e.g. `/etc/nginx/`), uncomment and adjust placeholders.

## Structure

- **default.conf** – main `server {}` block; only includes, no long blocks. Start here.
- **snippets/** – one file per concern. Include only what you need.

| Snippet | Purpose |
|--------|--------|
| ssl.conf | Certificates, TLS version, ciphers |
| redirects.conf | HTTP→HTTPS, www↔non-www, path redirects |
| security-headers.conf | X-Frame-Options, HSTS, CSP, etc. |
| locations.conf | Paths: /api/, /webhook/, /, static |
| rate-limit.conf | Request limits per IP |
| ip-access.conf | Whitelist/blacklist by IP (server-wide). For per-path rules create a snippet per case and include it inside that location. |
| logging.conf | Access/error log format and paths |
| body-timeouts.conf | Client body size, proxy timeouts |
| proxy-headers.conf | X-Real-IP, X-Forwarded-*, Host, WebSocket |
| static-cache.conf | Caching for static assets |

## Use

1. Copy this folder (or its contents) to your nginx config directory so that `snippets/` sits next to your main config.
2. In `default.conf` (or your site file), uncomment the `include` lines you need.
3. In each snippet, uncomment the blocks you need and replace placeholders: `your-domain.com`, `APP_PORT`, `BOT_WEBHOOK_PATH`, etc.
4. Test: `nginx -t`. Reload: `nginx -s reload` or `systemctl reload nginx`.

Placeholders are marked with `PLACEHOLDER_` or in comments.

**Rate limiting:** `limit_req_zone` must be defined in the main `nginx.conf` inside `http {}`. See comment in `snippets/rate-limit.conf`.
