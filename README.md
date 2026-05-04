# BoxShop

Community payload catalog for [bigbox](https://github.com/darkLabz001/bigbox) devices.

## What's a payload?

A self-contained bundle of files that bigbox knows how to install into the right place on the device. Four categories in v1:

| Category   | What it contains                                      |
|------------|-------------------------------------------------------|
| `themes`   | UI color palette + icon set                           |
| `ble`      | BLE spam packs, BLE chat templates                    |
| `wireless` | Eviltwin / captive portals, Wi-Fi wordlists           |
| `recon`    | OSINT recipes, target lists, recon scripts            |

## How it works

The bigbox client fetches `index.json` from this repo, lists what's available in the on-device Shop section (and the web UI Shop tab), and downloads selected payloads via raw GitHub URLs. Each downloaded file is verified against the SHA256 in its `manifest.json` before install.

## Trust model

Payloads merged into `main` by the maintainer are flagged `trusted: true` in the catalog. PRs from contributors land as `trusted: false` until reviewed; the bigbox UI shows an `UNVERIFIED` badge on those.

This is a security-research tool. Do not install payloads you don't understand.

## Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md).
