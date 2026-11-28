# Gym Companion

A personal gym app for beginners and athletes, planned as three layers:

1. **Show Up**: check-ins, streaks, weekly goal, workout log, PRs *(v1, done)*
2. **Learn**: exercise library, form cues, substitutions, beginner routines *(planned)*
3. **Sport**: sport-specific plans, season-aware training, recovery tracking *(planned)*

## Show Up (v1)

A single-file web app (`index.html`) with no build step and no dependencies.

- One-tap daily check-in, tagged by workout type (Push, Pull, Legs, Upper, Lower, Full body, Cardio, Sport, Rest)
- Current and longest streak (rest days keep a streak alive but don't count as sessions)
- Weekly goal with progress bar
- 26-week calendar heatmap, colored by workout type; tap a day to log or edit it
- Optional exercise log (sets × reps × weight) with personal-record alerts and estimated 1RM (Epley)
- Badges, kg/lb setting, CSV export (one row per set)

### Run it

Open `index.html` in a browser. Entries are saved in that browser's local storage.
When opened as a claude.ai artifact, entries save to your claude.ai account instead.

### Data model

Each day is one record:

```json
{ "kind": "day", "date": "2026-11-28", "type": "push", "note": "",
  "exercises": [{ "name": "Bench Press", "sets": [{ "reps": 5, "weight": 80 }] }],
  "updatedAt": "2026-11-28T18:00:00.000Z" }
```
