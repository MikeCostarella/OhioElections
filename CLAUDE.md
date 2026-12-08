# OhioElections: agent instructions

Read this before changing anything in this repo. It applies to every coding agent and every
machine (lvp-01, lvp-02).

## What this is

What is on the ballot in each Ohio county (candidates, state issues, local levies, questions and liquor options) and how it came out, for voters and anyone following an election. Ballots come from the 88 county Boards of Elections; results come from the Boards and the Secretary of State's election-night feed.

- Live: https://mikecostarella.github.io/OhioElections/
- Category (Statehouse manifest): statewide-topic
- Working notes: `README.md` (routes, data layout), `CHANGES.md` (what each release did and why), `tools/ballots/README.md` (adding a county) and `tools/results/README.md` (election-night totals). Read those before touching data.

## Fleet standards

This app is held to `C:\projects\FleetStandards\STANDARDS.md`. Before handing work back, run:

```powershell
cd C:\projects\FleetStandards; python tools\fleet_check.py OhioElections
cd C:\projects\OhioElections\react-app; npx tsc --noEmit
cd C:\projects\OhioElections\react-app; npm run build
```

All three run in **PowerShell**. A required check that fails is a blocker, not a note.

## How Mike works (do these by default)

- Every command gets its `cd` and says whether it runs in **PowerShell** or **cmd**. He uses
  Windows PowerShell 5, so chain commands with `;`, never `&&`.
- Put changes straight into `C:\projects\OhioElections`. No zip deliveries.
- Hand back commit instructions **per repo**: which repo to select in Statehouse UI, the files changed
  and why, then a summary and a description, each in its own fenced code block.
- Leave Statehouse UI clean: 0 dirty, 0 flagged. Resolve stray changes and drop a Discard's stash.
- A new repo also needs: `git init -b main`, the Pages deploy workflow, link-preview tags, Pages
  switched on, and registration in the Statehouse manifest and MyWebSite.

## Fleet rules learned the hard way

From `C:\projects\Statehouse\design\how-this-fleet-goes-wrong.md`:

- **Values copied from another repo** (county name, base path, og:url, map center) compile and deploy
  green while describing the wrong place. After scaffolding from another app, grep for the source
  app's name.
- **Report before apply.** Sweeps print what they would change and only write with `--apply`.
- **Suspect the counter before believing the count.** Add the columns up and spot-check one repo per bucket.
- Scripts are pure ASCII. Write files UTF-8 without a BOM.
- Use `git --no-optional-locks status` from the device bridge.
- The bridge shell cannot delete. Move files to `_to_delete/` and say so.
- **After `device_commit_files` on a file that already existed, verify the device copy** (grep for a
  string only the new version has). A stale copy can be delivered and reported as written.
- **Desktop or taskbar icon:** use `C:\projects\FleetStandards\templates\desktop-launcher` and its
  three-step setup. Never improvise a launcher or tell him to pin the Desktop shortcut.
- **When a step he ran "did nothing", get facts with one reporting command** before giving another
  step. You cannot test PowerShell from the session; say so, and never call a script fixed until
  his output shows it.

## This repo's specifics

- **The app never calls a race.** Wording follows the status of the count: "Leading" / "Passing" while
  a county's file is unofficial, "Winner" / "Passed" only once it is official. Keep it that way.
- **Every contest and issue cites its source** (`sources`: the Board document or the SoS feed it came
  from). Do not add or change a race without one.
- **Candidates are listed alphabetically by last name**, on purpose: Ohio rotates ballot order by precinct.
- **`react-app/public/data/` is generated.** Ballots: one module per county in `tools/ballots/`, run by
  `python run.py` there. Results: `tools/results/` (`sos.py` first, then the Board modules). Do not edit
  the JSON by hand; change the module and re-run. Contest and issue ids are the join between ballots
  and results, so never renumber them.
- **`npm run check:data` must pass** (PowerShell: `cd C:\projects\OhioElections\react-app; npm run check:data`).
  The deploy workflow runs it before the build, so a data error blocks the deploy.
- **`.github/workflows/results.yml` commits results by itself** on election night (its schedule is
  commented out between elections). Pull before working during a count, or pushes will collide.
- **Routes are in the URL hash and other fleet apps link to them** (`#/<county>`, `#/<county>/<election>/ballot|results|reports`,
  `#/reports/<election>/<report>`; county slugs are the lower-case name with spaces removed, `vanwert`).
  Changing a route breaks OhioCounties and the Voters apps.
- **County is chosen, not located.** The menu's View section, a per-county section, My Ohio Pages and
  Links are in `src/components/MainMenu.tsx`; the My Ohio Pages list is the same 20 entries as every
  other statewide app (`C:\projects\FleetStandards\templates\ohio-pages.json`).
- A new election means a new dated file set (`state/<date>.json`, `county/<slug>/<date>.json`,
  `results/...`) and an entry in `elections.json`; nothing about 2026-11-03 is hard-coded in the app.
