# Split Studio update file

`version.json` is what the app reads on every launch (Settings > About > Check for updates does the same).
It is served by GitHub Pages at `https://chkhlv.github.io/split-studio/version.json` (repo: github.com/chkhlv/split-studio).
To change it: open the repo, click version.json, then the pencil icon, edit, Commit changes. It is live in about a minute.

## Releasing a new version
1. In `config.py` raise `APP_VERSION` (e.g. 1.0.1 -> 1.0.2).
2. Build: `build.ps1`, then `installer\make-installer.ps1`.
3. Upload the new `installer\Output\SplitStudio-Setup-<version>.exe` to Whop (replace the old file).
4. Only then, in the GitHub repo, edit `version.json`: set `"version"` to the same number and update `"notes"`.
   Everyone on an older version sees the "New version available" window next time they open the app.

## In-app updates (1.0.2+)
`"installer"` is a direct https link to the setup .exe (a GitHub release asset:
`https://github.com/chkhlv/split-studio/releases/download/v<version>/SplitStudio-Setup-<version>.exe`),
`"sha256"` its SHA-256 (lower case, `Get-FileHash <exe>`), `"size"` its size in bytes.
With those, "Update now" downloads it, checks the hash, installs silently and the app reopens.
Upload the release asset BEFORE changing version.json. A wrong hash = users see "could not be downloaded".

`"url"` is where the "Get update" button goes (your Whop product page). It can be changed any time, no rebuild needed.
Never rename the repo or the file: older copies of the app keep looking at this exact address.
