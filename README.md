# The long climb

A habit tracker that runs in your browser. No account, no server code, no tracking.
Your log is stored only on the device you use it on. These files hold none of it.

Live at https://longclimb.jedhunt.co.uk (GitHub Pages, `main` branch).

## Put it on your iPhone

1. Open the address in Safari.
2. Tap Share, then Add to Home Screen.
3. Always open it from that icon. The icon and the Safari tab keep separate logs.

## Look after your log

Use Settings, Save backup file now and then, or Copy backup and paste it into Notes. Restore puts it back
on a new phone or browser. Deleting the Home Screen icon can delete the log.

## Updating from an earlier copy

Replace the old `index.html` in your repository with the new one. Quests on your phone stay.

## Change things

Everything is in `index.html`: colours are at the top of the style block, and the
exercise library is the `LIB` list, the weekly plan is the `PLAN` list. For a new year, change `YEAR`.

## What is inside

- Morning view before noon: a slider for each daily minimum. Today keeps the same sliders all day.
- Gym or Home for each day's workout, in the same push, pull, legs and callisthenics order.
- Yoga routines, shuffled each time, with pose figures drawn for this app.
- A bookshelf with covers, notes and progress. Book search and covers are from Open Library.
- Levels to 100. Level 100 needs all 365 days kept.

## Private account (Firebase)

The site opens on a Google sign-in screen. The values in `CLOUD` in `index.html` are public identifiers, not secrets. Access is controlled by the rules in the Firebase console, which allow the owner's Google account only (`firestore.rules` is a copy without the address).

Each device keeps its own copy for offline use, and changes sync when online. The address below must stay in the Google web client's authorised redirect URIs: `https://longclimb.jedhunt.co.uk/`
