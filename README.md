# Shlink URL Shortener (shlink-sso)

TOS 7 Deb application (iframe / `.sock`): a TOS-authenticated gateway, access-audit portal and
webhook event bridge for Shlink.

## Integration points

- **TOS authentication**: platform `Cookie` + `X-Csrf-Token` headers required (HTTP 401 otherwise).
- **Upstream health probe**: `GET /api/status` probes the configured upstream Shlink
  `/rest/health` endpoint (default `http://127.0.0.1:8080`).
- **Webhook bridge**: `POST /v2/proxy/shlink-sso/api/webhook` normalizes Shlink event payloads
  (`type`/`action` or `event` strings; `shortUrl`/`visit`/`tag`/`domain`/`user`/`data` blocks):
  - short URLs: `short-url-created`/`short-url-updated` (low), `short-url-deleted`/`short-url-event` (medium),
    `short-url-error` (high), `short-url-visited` (low, with visit geo/referer summary)
  - tags / domains: `tag-created`/`tag-updated`/`domain-updated` (low), `tag-deleted` (medium),
    `domain-created` (medium), `domain-deleted` (high)
  - users / auth: `user-created`/`user-updated` (medium), `user-deleted`/`login-failed` (high),
    `login-success` (low), `api-key-created/deleted`
- **Audit**: `GET /api/audit` records access and normalized webhook events (JSONL, 2 MB rotation).

## Build / test

```bash
python3 gateway-kit/generate.py --app=shlink-sso --name="Shlink URL Shortener" \
  --adapter=shlink --upstream=http://127.0.0.1:8080 \
  --repo=https://github.com/yv-meng/shlink-sso --version=1.0.0
python3 test_deb_local.py shlink-sso <work_dir>
```

## Runtime permissions

| Permission / path | Purpose |
|---|---|
| Unix socket `/var/api/shlink-sso.sock` | TOS platform proxy |
| `/usr/local/shlink-sso/data`, `logs` | config + audit logs |
| system user/group `shlink-sso` (created by postinst) | isolated runtime |
| Shared Folder: None | no shared folders used |
