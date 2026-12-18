# Split Studio update file

`version.json` is what the app reads on every launch (Settings > About > Check for updates does the same).
It is served by GitHub Pages at `https://<your-username>.github.io/split-studio/version.json`.

## Releasing a new version
1. In `config.py` raise `APP_VERSION` (e.g. 1.0.1 -> 1.0.2).
2. Build: `build.ps1`, then `installer\make-installer.ps1`.
3. Upload the new `installer\Output\SplitStudio-Setup-<version>.exe` to Whop (replace the old file).
4. Only then, in the GitHub repo, edit `version.json`: set `"version"` to the same number and update `"notes"`.
   Everyone on an older version sees the "New version available" window next time they open the app.

`"url"` is where the "Get update" button goes (your Whop product page). It can be changed any time, no rebuild needed.
Never rename the repo or the file: older copies of the app keep looking at this exact address.
