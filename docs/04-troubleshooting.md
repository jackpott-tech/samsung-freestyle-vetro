# Troubleshooting

## Root / Vetro

- **`/status` returns 401 "Pair this device first"** — the service is running; pair your browser or use a token ([01](01-prerequisites.md)). Not a fault.
- **Vetro service stops but boot ID is unchanged** (e.g. after heavy app-store use) — relaunch the app: `curl -X POST http://<TV_IP>:8001/api/v2/applications/vetrotvapp.app` (Samsung device API, returns `true`) and check `:8099/status` again.
- **`/update/check` 404** — the updater is driven by the dashboard (it fetches `update-index.json` from the `updates` branch and POSTs the bundle). `GET /update` shows the updater status (last result, pending, rollback available). `/update/check` expects a POST with the bundle JSON — a bare GET answered 404 on the tested TV. To verify "is an update needed" read-only: compare `GET /status` `app.version`/`sourceRevision` and hash the files in `/opt/usr/apps/vetrotvapp/res/wgt` against the bundle manifest.
- **Root blocks**: don't use the old `vddebugmenu`/`sdb-archive` methods on firmware 1722 — the `physmap` companion is the working route.

## General Tizen notes

- `sdb shell` on this TV returned no output; use Vetro's root `/exec` (or its dashboard) for shell access.
- Tizen's busybox has `curl` but no `wget`, `timeout`, `nc`. Use bash `read -t` and `/dev/tcp` for timeouts/network tests.
- A cold boot clears `/tmp`; persist anything you need at boot as a Vetro plugin or inside the app that needs it.
- Keep `Host PC IP` at your PC while installing with Apps2Samsung. Switching it to `127.0.0.1` (needed only by TizenBrew) stops PC-side SDB installs until you switch back.
