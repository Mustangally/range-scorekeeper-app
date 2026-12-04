# Range Day Scorekeeper

An installable, offline web app for scoring range days with friends. It scores each stage with Hit Factor (points / time), converts each stage to a percentage of the stage winner, and adds the stages up for a day total. It also keeps a stage library, a match library, and a drill history so you can track your own improvement over time.

## Using it

**Installed app (recommended).** Open the GitHub Pages address for this repository in Chrome on your phone, open the menu, and choose Install app (or Add to Home screen). After the first load it works with no signal. Saved data belongs to that web address, so keep the address stable and use the Data tab to export backups. (https://mustangally.github.io/range-scorekeeper-app/)

**Single file.** `index.html` also works on its own: open it in any browser, or from a file on your phone. Opened from a file, the microphone shot recorder is not available because the browser blocks it.

## Publishing with GitHub Pages

1. On GitHub, open the repository, then Settings, then Pages.
2. Under Build and deployment, set Source to Deploy from a branch.
3. Choose the `main` branch and the `/ (root)` folder, then Save.
4. After a minute the page shows your address: `https://<your-username>.github.io/<repository-name>/`.

Updates reach the phone after you push: open the app once while online, close it, and open it again. The first open fetches the update in the background, and the second open uses it.

## Files and versions

- `index.html` is always the latest version, and is the page GitHub Pages serves.
- `manifest.webmanifest`, `sw.js`, and `icons/` make it installable and offline-capable.
- `versions/range-scorekeeper-vX.Y.html` is every preserved version, one file each.
- Each version is also a git tag (`v1.5`, `v2.0`, and so on), so `git checkout v4.0` shows that version.
- `CHANGELOG.md` lists what changed in each version, newest first.

## Versioning rules

- **Major (X):** a change to scoring rules, to how data is saved, or to how the app is delivered and installed, where it could change old results, break old exports, or move where data lives.
- **Minor (Y):** a new feature, a screen or wording change, or a fix that leaves existing scoring and saved data alone.

## About the history

Versions 1.0 to 1.4 were not preserved, so history starts at v1.5. Versions 2.0 and 4.0 were rebuilt by replaying the recorded changes onto the preceding snapshot. The 3.x series is represented by its final snapshot (v3.2). Snapshots are kept exactly as they were, so version labels appear inside the page only from v4.2 onward. The filename carries the version for earlier ones. Until v5.1 the latest file was named `range-scorekeeper.html`; from v6.0 it is `index.html`. Commit dates show when this repository was created, not when each version was made.
