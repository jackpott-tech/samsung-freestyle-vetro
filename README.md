# Samsung The Freestyle (1st gen) – Vetro setup guide

How to install **Vetro**, get **root on firmware 1722**, use its API and switch off stock bloat on the **Samsung The Freestyle 1st gen** projector (`SP-LSP3BLAXXE`, Tizen 6.5, firmware `T-KSU2EPWWC-1722.0`).

> Unofficial community guide. Vetro is created by **andrearicci93** — official project and releases: [andrearicci93/vetro](https://github.com/andrearicci93/vetro) (MIT). Use at your own risk.

**Tested with:** Vetro 0.7.9, Vetro Root Companion 2.12.32, Tizen 6.5.0, firmware `T-KSU2EPWWC-1722.0`. Other firmware may differ.

## In this repo

1. [Tools, signing & Vetro API pairing](docs/01-prerequisites.md)
2. [Vetro + root on firmware 1722 (Root Companion / physmap)](docs/02-vetro-root.md)
3. [Debloat with Vetro quick settings](docs/03-debloat.md)
4. [Troubleshooting](docs/04-troubleshooting.md)

## What this gets you

- Vetro dashboard/API on `http://<TV_IP>:8099` (paired browser or Bearer token)
- Persistent root via `org.vetro.physmap` (survives cold boot; boot hook in `/opt/etc/parseinfo.sh`)
- Reversible debloat: TV Plus, Gaming Hub, Alexa, Google Assistant off; voice/Bixby, SmartThings, AirPlay kept
- Foundation for the sibling guides (TizenTube, Tailscale + Jellyfin, CleanFrame home screen)

## Guide series

This is one of four focused guides for the **Samsung The Freestyle (1st gen)**:

- https://github.com/jackpott-tech/samsung-freestyle-vetro — Vetro, root, API, debloat
- https://github.com/jackpott-tech/samsung-freestyle-tailscale-jellyfin — Tailscale + Jellyfin
- https://github.com/jackpott-tech/samsung-freestyle-tizentube — TizenTube instead of stock YouTube
- https://github.com/jackpott-tech/samsung-freestyle-cleanframe — CleanFrame home screen & Mediatheken

## Credits

- **Vetro** & Root Companion — [andrearicci93/vetro](https://github.com/andrearicci93/vetro) (MIT)
- **Apps2Samsung** — [Apps2Samsung/Apps2Samsung](https://github.com/Apps2Samsung/Apps2Samsung) (GPL-3.0) · [apps2samsung.com](https://apps2samsung.com)
- Samsung The Freestyle, Tizen — Samsung Electronics

See [CREDITS.md](CREDITS.md). Documentation under MIT (see [LICENSE](LICENSE)). No affiliation with Samsung or the app authors.
