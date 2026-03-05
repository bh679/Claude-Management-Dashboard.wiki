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
ProxyPass /api/projects http://127.0.0.1:3003/api/projects
ProxyPass /api/ideas http://127.0.0.1:3003/api/ideas
ProxyPass /api/blog http://127.0.0.1:3003/api/blog
```

These rules are placed **before** the chess API catch-all (`/api → :3002`) so they match first.

### Subdirectory `.htaccess` Proxy

Since the dashboard is served from `/ClaudeMD/`, all frontend fetch calls use **relative URLs** (e.g. `fetch('api/projects')` instead of `fetch('/api/projects')`). This ensures requests resolve to `brennan.games/ClaudeMD/api/projects` rather than `brennan.games/api/projects`.

A `public/.htaccess` file provides a fallback proxy rule scoped to the project directory:

```apache
RewriteEngine On
RewriteRule ^api/(.*)$ http://localhost:8080/api/$1 [P,L]
```

> **Note:** On the production server the `bitnami-ssl.conf` ProxyPass rules above handle routing. The `.htaccess` is a fallback for environments where global Apache config isn't available (e.g. shared hosting or local Apache testing). Both approaches coexist without conflict.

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

## Rollback Procedure

### Rolling Back CMD via Git Tags

Every merged feature is tagged `v1.XX.0000`. To roll back to a known-good release:

```bash
# 1. SSH into the server
ssh bitnami@brennan.games

# 2. Navigate to the repo
cd /home/bitnami/server/ClaudeMD-api/

# 3. List available tags to find the target version
git tag --sort=-creatordate | head -10

# 4. Check out the target tag
git checkout v1.XX.0000

# 5. Copy public files to Apache htdocs
cp -r public/* /opt/bitnami/apache/htdocs/ClaudeMD/

# 6. Install dependencies if rolling back across dependency changes
npm install

# 7. Restart the API server
pm2 restart cmd-api
```

> **Note:** After rolling back, the next webhook-triggered deploy will move back to `main` HEAD. To prevent this, either disable the webhook temporarily or push a revert commit to `main`.

### Rolling Back CMUA Independently

CMUA lives in its own sub-repo and runs as a separate PM2 process (`cmua-api` on port 3004). It can be rolled back without affecting CMD:

```bash
cd /home/bitnami/server/Claude-Max-Usage-Analytics/
git tag --sort=-creatordate | head -10
git checkout v0.XX.0000
npm install
pm2 restart cmua-api
```

Check [Version Compatibility](Version-Compatibility) before rolling back CMUA — CMD may have a `requiredAnalyticsVersion` gate that rejects older CMUA versions. If so, roll back CMD as well, or remove the version gate temporarily.

### Rollback vs Hotfix-Forward

| Scenario | Action |
|---|---|
| Broken deploy, cause unknown | **Rollback** to last known-good tag immediately |
| Broken deploy, cause is obvious and small (typo, config) | **Hotfix-forward** — fix on `main`, push, let the webhook redeploy |
| Data corruption or security issue | **Rollback** immediately, then investigate offline |
| Feature regression (functionality works but behaves wrong) | **Hotfix-forward** if fix is < 30 min, otherwise **rollback** |
| CMUA broken but CMD is fine | **Rollback CMUA only** (check version compat) |

**Rule of thumb:** If you can't identify and fix the issue within 15 minutes, rollback first, then investigate.

### Emergency Contacts / Escalation

| Role | Contact | When to escalate |
|---|---|---|
| Project Owner | Brennan Hatton | Any production incident |
| Server Access | Brennan Hatton (SSH key holder) | Cannot SSH or PM2 is unresponsive |
| GitHub Admin | Brennan Hatton (repo owner) | Webhook issues, branch protection |

Escalation path:
1. **First responder** — attempt rollback using the steps above
2. **If rollback fails** — check PM2 logs (`pm2 logs cmd-api`), deploy log (`/home/bitnami/server/deploy-cmd.log`), and Apache error log
3. **If server is unresponsive** — contact Brennan for Lightsail console access

### Verifying the Rollback

After rolling back, verify the system is healthy:

```bash
# 1. Check API health
curl -s https://brennan.games/api/projects | head -c 200

# 2. Check the dashboard loads
curl -s -o /dev/null -w "%{http_code}" https://brennan.games/ClaudeMD/

# 3. Check PM2 process status
pm2 list

# 4. Check PM2 logs for errors
pm2 logs cmd-api --lines 20 --nostream

# 5. Check CMUA health (if applicable)
curl -s http://localhost:3004/api/usage | head -c 200
```

**Expected results:**
- API returns valid JSON (not an error page)
- Dashboard returns HTTP `200`
- PM2 shows `cmd-api` status as `online`
- No crash loops in PM2 logs (watch for rapid restart counts)

If all checks pass, the rollback is complete. Monitor for 10 minutes before standing down.

## Version Gating (Active)

As of **v1.03.0002**, CMD's `package.json` includes `"requiredAnalyticsVersion": "1.01"`. This means the deploy script will **block deployment** if the server's CMUA version is below v1.01.

### How It Works

During deployment, `deploy-run-cmd.sh` calls `check_analytics_compat()` which:

1. Reads `requiredAnalyticsVersion` from CMD's `package.json`
2. Reads CMUA's current version from its `package.json` on the server
3. Compares only the `V.MM` segments (patch is ignored)
4. If CMUA's version is lower, deployment is blocked with HTTP 409

### When to Bump `requiredAnalyticsVersion`

Bump this value when CMD starts relying on a new CMUA feature or API endpoint introduced in a newer CMUA minor version. For example, if CMD adds a feature that calls a CMUA endpoint introduced in v1.02, set `"requiredAnalyticsVersion": "1.02"`.

**Do not bump** for CMUA patch releases (bug fixes) — only bump when CMD requires a new CMUA minor version.

### If a Deploy Is Blocked

1. Check the deploy log: `/home/bitnami/server/deploy-cmd.log`
2. Either deploy CMUA first to meet the required version, or lower `requiredAnalyticsVersion` in CMD if the constraint is no longer needed

See [Version Compatibility](Version-Compatibility) for the full technical specification.

## Related

- [Version Compatibility](Version-Compatibility) — how CMD and CMUA version gating works
- [CMUA Deployment Pipeline](https://github.com/bh679/Claude-Max-Usage-Analytics/wiki/Deployment-Pipeline) — the CMUA deploy pipeline
