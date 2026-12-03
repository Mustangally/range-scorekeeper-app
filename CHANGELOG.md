# Changelog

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
