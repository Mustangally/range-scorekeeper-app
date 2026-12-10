# Range Day Scorekeeper

Score a range day with friends, phone in hand. The app works out Hit Factor for every shooter, ranks each stage, adds up a day total, and keeps a history so you can see yourself improve. It also has a stage library, a match library, a countdown timer, and an optional microphone shot recorder.

It works with no signal once it has loaded once.

**Open it here:** https://mustangally.github.io/range-scorekeeper-app/

---

## Get it on your phone

1. Open the address above in **Chrome**.
2. Open the Chrome menu and tap **Install app** (or **Add to Home screen**).
3. Open it once while online. After that it works offline.

> **Keep the web address the same.** Your data is stored under that address on that phone. Opening the app from a different address or a saved file starts you with empty data.

*Prefer a single file?* `index.html` also works on its own: open it in any browser. Opened from a file, the shot recorder is not available because the browser blocks microphone access.

---

## Run a range day in 5 steps

Open the page menu with the **☰ button** in the upper left. The pages go in order: **Setup → Score → Results → Log → Library → Data → Guide**.

### 1. Setup page: add shooters
Open **Setup** (the Match Setup page). Type each name under **Shooters** and tap **Add shooter**. Tap **Shooters** to open or close the list.

### 2. Setup page: add stages
Tap **Add stage**. This opens the stage screen. Give the stage a name and fill in only what applies:

| Field | What it does |
|---|---|
| Max rounds | Shots allowed. Extras can cost −5 each. |
| Time limit | When the shooter must stop. |
| Floor | Fastest time that will count. |
| If a shooter has several runs | Best run, last run, or all runs combined. |
| Progressive Hit Scoring (PHS) | Optional scoring mode worth up to 4 points per target (see below). |

Time can be typed as seconds (`95`) or minutes:seconds (`1:35.5`).

**Then tick the "Scored factors" you want.** Hits and time count by default. Subpar, misses, extra shots, floor and limit are all **off until you tick them**, and a limit or floor you type in does nothing if its box isn't ticked.

**Add your targets.** Tap **Add target** for each target. Each target has **Hits needed** (1 by default) and optional **Size** and **Distance** notes. **Copy** duplicates a target. With targets added, the app counts targets a shooter didn't hit as misses once a run is finalized.

Tap **Add stage**. New stages are saved to your **Stage library** automatically (untick *Save to the stage library* to skip it). When you build another stage later, open **Start from a library stage** to reuse one.

> **Shortcut:** open the **Library** page, name the match, and tap **Save match**. Next time, tap **Load** to bring back the whole setup in one go. You can sort saved stages and matches into your own categories there.

### 3. Score tab: enter results
1. Pick the stage from the dropdown.
2. If the stage has a time limit, use the on-screen **countdown timer**. It sounds an alarm when time is up. Tap **Play test alarm** on the Guide tab before the first shooter.
3. For each shooter enter **A hits**, **Subpar**, **Miss**, **Extra shots**, and **Time**.
4. The shooter's Hit Factor appears under their name as you type. Red warnings tell you if something is off, such as the wrong round count or a time over the limit.
5. For another go, tap **+** at the bottom right of a shooter's box. It adds a run for that shooter only. Their **Run 1 / Run 2** buttons let you go back, and **Run options** holds Omit, Finalize and Remove.

**Unhit targets count as misses automatically.** When a stage has **Targets** set, targets a shooter didn't hit are counted as misses once you finalize the run. A run is finalized when you tap **+** for that shooter, tick **Finalize run**, reveal the day total, or save to the log. You only enter **Miss** for shots that were fired and missed. On stages where a target needs more than one hit, tap **Hits by target** under a shooter to record the hits on each target.

Made a mess of a run or a drill? Tick **Omit this run from totals** or **Omit whole drill from day total**.

*Optional:* the **Shot recorder** listens through the microphone and logs each shot's time and split. Choose the shooter, tap **Start**, and shoot. Adjust **Sensitivity** until shots cross the line on the meter, and tap the **×** to delete false detections. **Start delay** (0 to 10 seconds) waits that long before a start beep, and **Randomize** picks a random wait between 1 second and the delay. Shot times are measured from the beep.

### 4. Results tab: see who won
- Each stage shows every shooter's points, time, Hit Factor, and stage score.
- The **day total is hidden** so standings don't change how people shoot mid-day. When all stages are done, tap **Reveal day total**.
- **Copy for Discord**, **Download Excel file**, or **Copy as CSV** to share the results.

### 5. Results tab: save it
Tap **Save to log** to record everyone's scores in the history. Then **Start new match** to clear shooters, stages and scores for the next day. Your library and log stay.

---

## How scoring works

| | Points |
|---|---|
| Top hit (A) | 5 |
| Subpar hit | 2 |
| Miss or unengaged target | −5 |
| Each shot over max rounds | −5 |

A stage can't score below 0.

- **Hit Factor (HF)** = points ÷ time
- **Stage score** = 100 × (your HF ÷ the stage winner's HF). The winner gets 100.
- **Day total** = all stage scores added up. Every stage is worth the same.

Worked example: Kevin scores 38 points in 9.5 s (HF 4.00 → **100**). Ryan scores 42 points in 12.0 s (HF 3.50 → **87.5**).

**Time options**
- **Time limit:** a run that goes over is scored as exactly the limit, and any target not hit by then counts as a miss. There is no extra time penalty.
- **Time floor:** a time faster than the floor is scored as the floor, which stops a lucky-fast run from skewing results.
- **Points only (PRS-style):** untick "Time counts" to score on hits made within the time limit.

**Progressive Hit Scoring (PHS):** a per-stage option worth up to 4 points per target. A first-round hit scores 3, second-round 2, third-round 1, and an optional follow-up adds 1. Shots after time expires score 0, and time doesn't count.

---

## Track your progress

The **Log** tab lists each shooter's Hit Factor for every drill, by date. It shows your **best**, and the **% change from first to latest**.

- Track **raw Hit Factor** over time. Stage scores (the 0–100 numbers) only compare shooters on the same day.
- Drills are matched **by name**, so keep names identical when you repeat a drill.

---

## Back up your data

Everything is stored **on your phone only**. Clearing browser data or uninstalling Chrome erases it.

1. Go to the **Data** tab.
2. Next to **Everything**, tap **Download** and keep the file somewhere safe (such as Google Drive).
3. To restore or combine data from another phone, use **Import**. Your library and history are merged, never overwritten, and you're asked before anything conflicts.

To share a match with friends, use **Share the match** (Setup tab) to send an outline of the drills and scoring, or **Export** a saved match (Library page) so they can import it.

---

## Quick tips

- Agree before the day starts on how many runs each shooter gets and which one counts.
- Don't post standings during the match. Post stage results first, then the day total.
- Test the timer alarm on the phone you'll use at the range, with the volume up and silent mode off.
- Export a backup after every range day.
- The **Guide** tab inside the app has a longer match-building walkthrough.

---

## For developers

**Updates.** After you push a change, open the installed app once while online, close it, and open it again. The first open fetches the update in the background, and the second open uses it.

**Files**
- `index.html` is always the latest version, and is the page GitHub Pages serves.
- `manifest.webmanifest`, `sw.js`, and `icons/` make it installable and offline-capable.
- `versions/range-scorekeeper-vX.Y.Z.html` is every release, one file each. Builds numbered v1.5 to v7.0 (the earlier numbering) are in `versions/legacy/`.
- Each release is also a git tag (`v1.0.0`, `v1.1.0`, and so on), so `git checkout v1.0.0` shows that version. The earlier numbering is kept as the tags `legacy-v1.5` to `legacy-v7.0`.
- [`CHANGELOG.md`](CHANGELOG.md) lists what changed in each version, newest first.

**Versioning rules** (`major.minor.patch`)
- **Major (X):** only when old backups or saved data would stop loading.
- **Minor (Y):** a new feature or screen, or a change in how something behaves or scores.
- **Patch (Z):** bug fixes, wording, and layout tweaks.

**About the history.** v1.0.0 is the first release under this numbering. Earlier builds were numbered v1.5 to v7.0 with a different scheme, and are kept for reference as `legacy-v…` tags and in `versions/legacy/`. Versions 1.0 to 1.4 of that older line were not preserved. Commit dates show when this repository was created, not when each version was made.
