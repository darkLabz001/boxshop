# Contributing to BoxShop

## Adding a payload

1. Pick a unique id: `<category>-<short-name>` (lowercase, hyphens). Examples: `theme-amber-crt`, `ble-applejuice-essentials`, `wireless-google-portal`.
2. Create `payloads/<id>/`:
   ```
   payloads/<id>/
   ├── manifest.json
   └── files/
       └── ...                # whatever the payload ships
   ```
3. Fill in `manifest.json` (see schema below).
4. Add an entry for your payload to the top-level `index.json`.
5. Open a PR.

PRs land as `trusted: false`. The maintainer flips the flag during review if everything checks out.

## `manifest.json` schema

```json
{
  "id": "theme-amber-crt",
  "type": "themes",
  "name": "Amber CRT",
  "version": "1.0",
  "author": "your-handle",
  "summary": "Phosphor-amber theme reminiscent of an old IBM monitor.",
  "files": [
    {
      "src": "files/theme.json",
      "dst": "theme.json",
      "sha256": "abc123..."
    }
  ]
}
```

- `id` must match the directory name and the entry in `index.json`.
- `type` must be one of: `themes`, `ble`, `wireless`, `recon`.
- `src` is a path relative to the payload directory (always under `files/`).
- `dst` is a path relative to the install root for the type. The bigbox client resolves install roots:
  - `themes` → `/opt/bigbox/config/themes/<id>/`
  - `ble` → `/opt/bigbox/data/ble/<id>/`
  - `wireless` → `/opt/bigbox/data/wireless/<id>/`
  - `recon` → `/opt/bigbox/data/recon/<id>/`
- `sha256` is the lowercase hex digest of the file at `src`. Compute with `sha256sum files/<file>`.

## `index.json` entry

```json
{
  "id": "theme-amber-crt",
  "name": "Amber CRT",
  "type": "themes",
  "version": "1.0",
  "author": "your-handle",
  "trusted": false,
  "summary": "Phosphor-amber theme reminiscent of an old IBM monitor.",
  "tags": ["theme", "amber", "crt"],
  "path": "payloads/theme-amber-crt"
}
```

`trusted` stays `false` in your PR; the maintainer flips it on merge if appropriate.

## Rules

- No code that is *only* useful for unauthorized targeting of real-world systems you don't own. This catalog is meant for authorized security research, CTFs, and educational use. PRs that look like targeted attack tooling will be closed.
- No copyrighted material you don't have rights to redistribute.
- Keep payloads small (<10 MB per payload). Larger assets (e.g. wordlists) should link to upstream sources.
- One payload per PR.
