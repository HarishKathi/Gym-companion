# Gym Companion

A personal gym app for beginners and athletes, planned as three layers:

1. **Show Up**: check-ins, streaks, weekly goal, workout log, PRs *(v1, done)*
2. **Learn**: exercise library, form cues, substitutions, beginner routines *(planned)*
3. **Sport**: sport-specific plans, season-aware training, recovery tracking *(planned)*

## Show Up (v1)

A single-file web app (`index.html`) with no build step and no dependencies.
Dark theme by default (follows the phone's light/dark setting), with four tabs: **Today**, **History**, **Progress** and **Me**.

- One-tap daily check-in, tagged by workout type (Push, Pull, Legs, Upper, Lower, Full body, Cardio, Sport, Rest)
- Current and longest streak (rest days keep a streak alive but don't count as sessions)
- Weekly goal with progress bar
- 26-week calendar heatmap, colored by workout type; tap a day to log or edit it
- Optional exercise log (sets × reps × weight) with personal-record alerts and estimated 1RM (Epley)
- Badges, kg/lb setting, CSV export (one row per set)

### Install on your phone

The app is a Progressive Web App hosted on GitHub Pages:
**https://harishkathi.github.io/Gym-companion/**

- **Android (Chrome):** open the link and tap **Install** in the banner, or ⋮ menu → *Install app*.
- **iPhone (Safari):** open the link, tap **Share** → *Add to Home Screen*.

It gets its own icon, opens full-screen and works offline after the first visit.

### Your data

Entries are stored on the device (browser storage). Use **Settings → Download backup**
every couple of weeks; **Restore backup** loads a backup file on a new phone.
When opened as a claude.ai artifact, entries save to your claude.ai account instead.

### Files

| File | Purpose |
|---|---|
| `index.html` | The whole app (HTML, CSS, JS) |
| `manifest.webmanifest` | App name, icons, colors for installing |
| `sw.js` | Service worker for offline use; bump `VERSION` when you change files |
| `icons/` | App icons (regular, maskable, Apple touch) |

### Data model

Each day is one record:

```json
{ "kind": "day", "date": "2026-11-28", "type": "push", "note": "",
  "exercises": [{ "name": "Bench Press", "sets": [{ "reps": 5, "weight": 80 }] }],
  "updatedAt": "2026-11-28T18:00:00.000Z" }
```
