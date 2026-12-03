# Range Day Scorekeeper

A single-file, offline web app for scoring range days with friends. It scores each stage with Hit Factor (points / time), converts each stage to a percentage of the stage winner, and adds the stages up for a day total. It also keeps a drill library and a drill history so you can track your own improvement over time.

## Using it

Open `range-scorekeeper.html` in Chrome or any modern browser. There is nothing to install and no server. Data is saved in that browser on that device, so use the Data tab to export backups.

## Files and versions

- `range-scorekeeper.html` is always the latest version.
- `versions/range-scorekeeper-vX.Y.html` is every preserved version, one file each.
- Each version is also a git tag (`v1.5`, `v2.0`, and so on), so `git checkout v4.0` shows that version.
- `CHANGELOG.md` lists what changed in each version, newest first.

## Versioning rules

- **Major (X):** a change to scoring rules, new major feature, or to how data is saved, that could change old results or break old exports.
- **Minor (Y):** a new minor feature, a screen or wording change, or a fix that leaves existing scoring and saved data alone.

## About the history

Versions 1.0 to 1.4 were not preserved, so history starts at v1.5. Versions 2.0 and 4.0 were rebuilt by replaying the recorded changes onto the preceding snapshot. The 3.x series is represented by its final snapshot (v3.2). Snapshots are kept exactly as they were, so version labels appear inside the page only from v4.2 onward. The filename carries the version for earlier ones. Commit dates show when this repository was created, not when each version was made.
