# Lily & Teddy Planner

Phone-friendly nanny checklist and weekly plan. The page lives here on GitHub Pages; the data lives in a private Google Sheet (via Google Apps Script). No data is stored in this repo.

## Files
- `index.html` – the planner page (Today, Week plan, Past days, Ideas), including the daily game on the Today tab
- `config.js` – the Google Apps Script web app URL (the only setting)
- `.nojekyll` – tells GitHub Pages to serve files as-is

## Updating
Replace `index.html` with a new version. Leave `config.js` alone unless the Apps Script URL changes.
Start from the copy of `index.html` in this repository, not an older one saved elsewhere: since Dec 7, 2026 it has a
"Family HQ" button at the top (`a.hq`) that goes back to the family home page, https://calvinproulx-ai.github.io/family-hq/.
Keep that button, and raise `BUILD` in `index.html` with every change so open phones reload.
The Google side (`Code.gs`) lives in the sheet: Extensions → Apps Script. After changing it, use
Deploy → Manage deployments → Edit → Version: New version, so the URL stays the same.

## The daily game (Today tab, since build 2026-12-08a)
The Today tab opens with a trail: one stop for every item on that day's checklist, a traveler who walks it, and the week's medals.
It is there to make filling in the day fun for the nanny, and it is built so that it never changes what she reports.

- **Any honest answer checks a stop in.** "As planned", "Different" and "Skipped" all count the same. Do not change this to
  reward "As planned": the game must never be a reason to say something went to plan when it didn't.
- **A gold star is for the detail**: the chip under an answer (how much was eaten, how it went), what happened instead, or why
  something was skipped. Quiet time gets its star with its one tap.
- Extra treats never count. Extras she adds ("Add learning", and so on) are bonus stickers outside the count.
- When every stop is in, the traveler reaches the finish and **Save today** lights up. The finish screen ("Day complete!")
  comes only after the save has reached the sheet, so the game also reminds her to save. When the last working day of a week
  is saved complete, it is "Week complete!" with the trophy.
- The week row shows a medal for each saved, complete day (tap one to open that day), the trophy filling up, and the run of
  days in a row. A day marked off in the plan is stepped over.
- The traveler, the stickers and the finish follow the week's theme (penguin and igloo in a North Pole week, T. rex and
  volcano in a dinosaur week, and so on; a teddy bear and a house when there is no theme). All drawings are original.
- A small strip stays at the top while she scrolls the list, with a Save chip whenever something is not saved yet.
- Devices set to reduce motion get the same game with nothing moving.

**Nothing new is saved.** Every score is worked out in the page from the day's report and the week's plan, the same records as
before (`questStops` and `questScore` in `index.html` hold the rules). The Google side did not change.

Also fixed in 2026-12-08a: once a day had been saved, later taps that were not saved yet were thrown away whenever the page
refreshed from the sheet (on coming back to the page, and every two minutes). The page now leaves unsaved answers alone.

If the game's code ever fails, the checklist and Save keep working: the page calls the game inside a guard.
