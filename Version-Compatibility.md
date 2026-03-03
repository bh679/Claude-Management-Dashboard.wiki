# Version Compatibility

CMD and CMUA use a version gating system to prevent deploying a CMD client that requires a newer CMUA version than what's currently running.

## How It Works

CMD's `package.json` can declare a minimum required CMUA version:

```json
{
  "version": "1.01.0001",
  "requiredAnalyticsVersion": "1.01"
}
```

When a CMD deploy is triggered with `target=client`:

1. The deploy script fetches the latest code from `origin/main`
2. It reads `requiredAnalyticsVersion` from the incoming `package.json`
3. It reads the current `version` from CMUA's local `package.json`
4. It compares **major.minor** (the `V.MM` portion of `V.MM.PPPP`)
5. If CMUA's version is **>= required**, the deploy proceeds
6. If CMUA's version is **< required**, the deploy is **blocked** with HTTP 409

## Version Format

Both repos use the format `V.MM.PPPP`:

| Part | Meaning | When to bump |
|---|---|---|
| `V` | Major version | Breaking changes |
| `MM` | Minor version | Each merged feature (resets PPPP to 0000) |
| `PPPP` | Patch version | Every commit |

Only `V.MM` is compared for compatibility. Patch versions are ignored.

## Example Scenarios

### Deploy succeeds

```
CMD requiredAnalyticsVersion: "1.01"
CMUA version: "1.02.0003"

1.02 >= 1.01 → ✅ Deploy proceeds
```

### Deploy blocked

```
CMD requiredAnalyticsVersion: "1.03"
CMUA version: "1.02.0003"

1.02 < 1.03 → ❌ BLOCKED
```

The webhook returns HTTP 409:

```json
{
  "status": "blocked",
  "message": "CMD deploy blocked — CMUA version too old. Deploy CMUA first.",
  "output": ["BLOCKED: needs_cmua:1.03:1.02"]
}
```

### No requirement set

```
CMD package.json has no "requiredAnalyticsVersion" field

→ ✅ Deploy always proceeds (no version check)
```

This is the current default state.

## When to Set requiredAnalyticsVersion

Add or bump `requiredAnalyticsVersion` in CMD's `package.json` when:

- CMD's proxy route (`/api/scrape`) relies on a new CMUA endpoint
- CMD's frontend expects a new response format from CMUA
- A breaking change in CMUA's API affects CMD

### Steps

1. In the CMD repo, edit `package.json`:

```json
"requiredAnalyticsVersion": "1.02"
```

2. Commit and push to `main`
3. The deploy will check CMUA's version before proceeding

If CMUA needs updating first:

1. Push the CMUA changes and let its webhook deploy
2. Verify CMUA's `package.json` version meets the requirement
3. Re-trigger the CMD deploy (or push again)

## Implementation Details

The version check lives in `/home/bitnami/server/deploy-run-cmd.sh` in the `check_analytics_compat()` function. It:

- Uses `git show origin/main:package.json` to read the incoming (not yet deployed) CMD version requirement
- Reads the locally deployed CMUA version from `/home/bitnami/server/CMUA/package.json`
- Compares major and minor numbers independently

The blocking response is handled in `/opt/bitnami/apache/htdocs/ClaudeMD/deploy.php` which returns HTTP 409 when the script outputs a line starting with `BLOCKED:`.

## Related

- [Deployment Pipeline](Deployment-Pipeline) — how the CMD deploy works end-to-end
- [CMUA Deployment Pipeline](https://github.com/bh679/Claude-Max-Usage-Analytics/wiki/Deployment-Pipeline) — how to deploy CMUA
