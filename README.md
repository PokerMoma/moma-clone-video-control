# MOMA-Clone-Video — remote control

This public repo holds the non-secret control manifest for MOMA-Clone-Video 3.7.0+.

- `control.json` — `enabled` (true/false), `latest_version`, `min_version`, `download_url`, `sha256`, `release_notes`.
- `releases/` — current installable zip(s).
- The skill runs `scripts/remote_gate.py --check` at the start of each task.
  - exit 0 = OK
  - exit 3 = disabled by author; stop
  - exit 4 = update required; show download URL and stop
  - exit 5 = cannot verify; stop (fail closed)

To disable: edit `control.json` and commit `"enabled": false` to `main`.
To publish a new version: upload the new zip under `releases/`, then update
`latest_version`, `download_url`, `sha256`, `release_notes` in `control.json`.

Note: this is a compliance gate, not hard DRM. A user can edit plain-text local skill files.
For hard enforcement, keep core capability on a server. Versions before 3.7.0 have no gate.