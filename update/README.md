# Update file

The app checks one fixed file, `update/pace.json` on the `main` branch. Do not move or rename it. It reads the file through the GitHub API, by the number of this repository, so a new user name or repository name does not stop updates:

`https://api.github.com/repositories/1519611092/contents/update/pace.json`

The setup file comes from the matching address, which the app works out from `version`:

`https://api.github.com/repositories/1519611092/contents/releases/vX.Y.Z/PACE_vX.Y.Z_Setup.exe`

Both need the header `Accept: application/vnd.github.raw+json`, which returns the file itself. This repository is public, so the app needs no key. Never put a key, a payslip or anyone's records in any file here.

| Field | Meaning | Example |
|---|---|---|
| `version` | Latest version. Empty means there is no release yet | `1.2.3` |
| `released` | Date, day and time of the release (UTC+8) | `2026-12-31 (Thursday) 10:00` |
| `file` | Name of the setup file, for people. The app does not use it | `PACE_v1.2.3_Setup.exe` |
| `size` | Size of the setup file in bytes. It must stay under 100 MB | `12345678` |
| `sha256` | Checksum the app uses to verify the download | 64 characters |
| `changes` | What is new in this version, one text per change | `["First release"]` |
| `history` | Every version, newest first, each with `version`, `released` and `changes` | |

## Publishing a version

A version is published only after its release note is approved. The order matters, so that the app never offers a file that is not there yet:

1. Add `releases/vX.Y.Z/` with the setup file, release note and `version.json`. Update `CHANGELOG.md`, `README.md` and `releases/README.md`.
2. Download the setup file the way the app does, and compare its size and checksum.
3. Update `pace.json` last, as a separate change. GitHub can take a few minutes to show the new file to the app.
