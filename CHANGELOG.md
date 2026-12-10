# Changelog

## v1.1.0: Per-shooter runs

- Each shooter now has their own runs. A + button in their box starts the next one, replacing Start next run.
- Starting a run with no scores entered now shows a warning you can override.
- Omit, Finalize and Remove run are now per shooter, under Run options.
- All collapsible boxes start collapsed.

## v1.0.0: Menu, Match Setup, stage screen, categorized library

First release under the current numbering (major.minor.patch). Earlier builds were numbered v1.5 to v7.0 and are kept below for history.

- Pages open from a menu button in the upper left instead of a tab strip. Setup is now the Match Setup page and shows only shooters (collapsible), the stage list, Add stage, and Share the match.
- Stage screen, opened by Add stage or Edit, holds all stage design. Build targets one at a time with Add target, each with hits needed and optional size and distance. Progressive Hit Scoring sits below the run-rule dropdown. Library stages are offered only when making a new stage.
- Library page for the stage library and the match library, with your own collapsible categories.
- The Score page shows stage notes on their own line.
- Editing a stage no longer overwrites its library copy unless you tick the box.
- Safeguards: damaged saved or imported data no longer breaks launch, and the Data tab has Erase all app data. A banner appears if saving fails. Duplicate shooter and stage names are blocked. Results warns about unfinalized runs and can finalize them. Merging asks what to do when the same run has different scores on two phones. Deleting a shooter removes their runs. Start next run needs scores first. Save to log clears results that were later removed. CSV exports are protected against spreadsheet formulas. The screen stays awake while a timer or the shot recorder runs, and the app reopens on the last page. Larger touch targets and labels for screen readers.

## Earlier builds (v1.5 to v7.0)

These used a different numbering scheme and are kept below, newest first.

## v7.0: Automatic unengaged misses, hits per target, shot recorder start delay

- Unengaged targets are now counted as misses automatically when a run is finalized. A run is finalized when you tap Start next run, tick Finalize run, reveal the day total, or save to the log. This applies to stages with Targets set and misses scored. You now enter Miss only for shots that were fired and missed.
- Targets and hits are split in Setup: Targets, plus Hits per target. Hits per target takes one number for every target (2) or a list for different targets (1,1,1,2), and a list sets the number of targets.
- Hits by target on the Score tab, shown only for stages where a target needs more than one hit. Per-target hits set A hits automatically and let the app find exactly which targets were left unhit. Entries over what a target needs are flagged and the run is not scored until fixed.
- Shot recorder now uses AudioWorklet, the replacement for the deprecated ScriptProcessorNode, so shot detection runs off the main thread.
- Shot recorder start delay: 0 to 10 seconds, with a 2,500 Hz start beep and a Randomize option (a random wait between 1 second and the delay). Shot times are measured from the beep, and the settings are remembered.
- Guide and README updated.

## v6.0: Installable web app and shot recorder

- Installable web app: added a web app manifest, an offline service worker, and icons. Served from GitHub Pages over HTTPS, the app can be installed from Chrome and works with no signal. The service worker serves the saved copy immediately and refreshes it in the background, so an update shows up on the second open after you push it. https://mustangally.github.io/range-scorekeeper-app/
- Repository layout: `range-scorekeeper.html` is now `index.html` (the page GitHub Pages serves), and `.nojekyll` is added. Versioned copies stay in `versions/`.
- Shot recorder (Score tab, optional): pick a shooter and press Start to record shots through the microphone, with each shot's time and split. Remove false detections with the x. Sensitivity slider with a level meter and a minimum split setting. Shots are saved with the shooter's run, do not change scoring, and need the app to be opened from its web address, not from a saved file.
- Guide updated for the shot recorder.

## v5.1: Match library, Progressive Hit Scoring name, louder alarm

- Match library: save the current match (stages, and optionally shooters) under a name and load it later. Loading into an empty match fills it in; otherwise choose add or replace.
- Saved matches can be exported and imported on their own, or as a whole match library, from the Match library list and the Data tab. Name conflicts ask whether to update, keep both, or skip. Everything exports and imports include the match library.
- The existing drill library is now labelled Stage library.
- Cadre scoring renamed Progressive Hit Scoring (PHS) everywhere it appears. Saved data is unaffected.
- Countdown timer alarm is now a 2,500 Hz tone at much higher volume, in line with common shot timers, still with vibration.

## v5.0: Countdown timer and entry validation (from the updated working copy)

- Stage time-limit countdown timer with alarm, test-alarm button, large display, and persistence across page reloads.
- Entry validation: a run is not scored until a bad entry is fixed.
- Changes to how the day total is revealed.
- Version label updated to v5.0.

## v4.2: Cadre scoring; version label added

- Cadre scoring option per stage: 4 points possible per target; first-round hit 3, second-round 2, third-round 1, optional follow-up +1; shots after the time limit score 0; time does not otherwise count.
- Version label added to the page title and heading.
- A microphone shot timer was tried during this period and removed before this release.

## v4.1: Scored-only info lines and settings-conflict prompts

- Drill info lines list only what is scored, not what is switched off.
- During a match merge, a drill with the same name but different settings asks whether to keep yours, use the imported settings, or keep both.
- History import skips duplicates even when two phones saved the same result under different match labels.

## v4.0: Scoring rule changes and match-day merging

- Removed the over-limit time penalty. A time limit now scores a run's time as the limit, and targets not hit by the limit count as misses.
- Time can be turned off per stage for PRS-style, points-only scoring (hits within the time limit).
- Importing a match can merge into the current match: shooters and drills match by name, differing runs are added, and runs with identical scores ask whether to merge, add separately, or drop.
- Larger, scrollable tab bar for phones.

## v3.2: Large rewrite: editing, omitting, import/export, Guide (final snapshot of the 3.x series)

- Edit stages in a match and drills in the library.
- One run on screen at a time, with a single Start next run button for all shooters and run buttons to go back. Whole-match run count replaces per-shooter runs.
- Omit a run, or a whole drill, from the day total.
- Per-stage scored-factor toggles (subpar, misses, extra shots, floor, limit), off by default. Targets renamed Targets/Hits.
- Data tab: export and import match setup, drill library, score history, or everything, as text or file. Library and history merge on import; drills with the same name but different settings ask whether to update, keep both, or skip.
- Exports include drill name, parameters, notes, and penalties applied.
- Share the match: plain-text outline of drills and scoring.
- Guide tab with the match-building rules.
- Requests persistent browser storage; in-page confirmation dialogs.

## v2.1: Add runs from the Score page, All runs combined

- Add run and Remove last run buttons on the Score page.
- New setting: all runs combined (total points / total time).

## v2.0: Multiple runs, drill library, improvement tracking

- Multiple runs per shooter on a stage, with a setting for which run counts (best or last).
- Drill library: save drills and add them to a later match without rebuilding them.
- Log tab shows each shooter's change from first to latest and from the previous entry on a drill.

## v1.5: First preserved snapshot (earlier 1.0 to 1.4 builds were not saved)

- Tabs: Setup, Score, Results, Log.
- Setup: shooters, and stages with name, max rounds, targets, time limit, time floor, penalty percentage, and notes.
- Score: A hits, subpar hits, misses, extra shots, and time (seconds or m:ss).
- Scoring: Hit Factor (points / time), stage score as a percentage of the stage winner, time floor, over-limit time penalty, extra-shot and miss penalties.
- Results: per-stage tables, day total hidden until revealed, Copy for Discord, CSV export.
- Log: Save to log, drill history, clear log, start new match.
