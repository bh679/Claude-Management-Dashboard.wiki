# Deployment Pipeline

The Claude Management Dashboard (CMD) uses an automated deployment pipeline triggered by GitHub webhooks on push to `main`.

## Architecture

```
GitHub push → Webhook → deploy.php → deploy-run-cmd.sh
                                           │
                    ┌──────────────────────┴───────────────────────┐
                    │ client                                       │ server / both
              git pull                                       git pull
              cp public/* → htdocs                           npm install (if needed)
                                                             cp public/* → htdocs
                                                             pm2 restart cmd-api
```

## Server Layout

| Component | Path |
|---|---|
| Full repo clone | `/home/bitnami/server/ClaudeMD-api/` |
| Public files (served by Apache) | `/opt/bitnami/apache/htdocs/ClaudeMD/` |
| Deploy script | `/home/bitnami/server/deploy-run-cmd.sh` |
| Deploy webhook | `/opt/bitnami/apache/htdocs/ClaudeMD/deploy.php` |
| Deploy token | `/home/bitnami/server/.deploy-token-cmd` |
| Deploy log | `/home/bitnami/server/deploy-cmd.log` |
| PM2 process | `cmd-api` on port **3003** |

## How Deployment Works

1. A push to `main` on GitHub triggers a webhook
2. GitHub sends a POST to `https://brennan.games/ClaudeMD/deploy.php?token=TOKEN&target=both`
3. `deploy.php` validates the token and calls `deploy-run-cmd.sh`
4. The script:
   - Runs `git pull origin main` in the repo directory
   - Checks [version compatibility](Version-Compatibility) with CMUA (if `requiredAnalyticsVersion` is set)
   - Copies `public/*` to the Apache htdocs directory
   - Installs npm dependencies if `package.json` changed
   - Restarts the PM2 process (`cmd-api`)

## Deploy Targets

| Target | What it does |
|---|---|
| `client` | Git pull + sync public files only (with version compat check) |
| `server` | Git pull + npm install + sync public + PM2 restart |
| `both` | Same as `server` |

## Manual Deploy

Trigger a deploy manually via curl:

```bash
curl "https://brennan.games/ClaudeMD/deploy.php?token=TOKEN&target=both"
```

Or run the script directly on the server:

```bash
/home/bitnami/server/deploy-run-cmd.sh both
```

## Apache Proxy Configuration

CMD's API routes are reverse-proxied through Apache (`bitnami-ssl.conf`):

```apache
ProxyPass /api/scrape http://127.0.0.1:3003/api/scrape
ProxyPass /api/reports http://127.0.0.1:3003/api/reports
ProxyPass /api/ideas http://127.0.0.1:3003/api/ideas
```

These rules are placed **before** the chess API catch-all (`/api → :3002`) so they match first.

## PM2 Process

```bash
# Check status
pm2 list

# View logs
pm2 logs cmd-api

# Manual restart
pm2 restart cmd-api

# The process is saved for auto-start on reboot
pm2 save
```

## Environment Variables

| Variable | Value | Purpose |
|---|---|---|
| `PORT` | `3003` | CMD server port |
| `ANALYTICS_HOST` | `127.0.0.1` | CMUA host for usage proxy |
| `ANALYTICS_PORT` | `3004` | CMUA port for usage proxy |

These are set when starting the PM2 process:

```bash
ANALYTICS_HOST=127.0.0.1 ANALYTICS_PORT=3004 PORT=3003 pm2 start server/index.js --name cmd-api
```

## GitHub Webhook Setup

1. Go to **Settings > Webhooks** on the [Claude-Management-Dashboard](https://github.com/bh679/Claude-Management-Dashboard) repo
2. Click **Add webhook**
3. Set:
   - **Payload URL:** `https://brennan.games/ClaudeMD/deploy.php?token=TOKEN&target=both`
   - **Content type:** `application/json`
   - **SSL verification:** Enabled
   - **Events:** Just the push event
   - **Active:** Checked
4. Click **Add webhook**

Replace `TOKEN` with the contents of `/home/bitnami/server/.deploy-token-cmd` on the server.

## Related

- [Version Compatibility](Version-Compatibility) — how CMD and CMUA version gating works
- [CMUA Deployment Pipeline](https://github.com/bh679/Claude-Max-Usage-Analytics/wiki/Deployment-Pipeline) — the CMUA deploy pipeline
