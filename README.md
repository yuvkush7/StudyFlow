# StudyFlow

A lightweight desktop study-time tracker built with Electron. Track study sessions by subject, set daily goals, and visualize progress on a calendar.

![Home](docs/screenshots/home.png)

## Features

- **Study Timer** — per-subject timers with start/stop/save, overlapping sessions are never double-counted
- **Daily Goals** — set a goal from 30 min up to 16 hours per day; per-date overrides are stored so changing tomorrow's goal never rewrites yesterday's history
- **Calendar** — Month / Week / Year views with per-day study totals, completion checkmarks, and color-coded intensity
- **Subject Breakdown** — see how time is split across subjects with percentages
- **Timetable** — plan study blocks, mark them complete, track planned vs. done
- **Notes** — quick notes per day, saved automatically
- **Quick Stats** — current/longest streak, this month total, daily average, best day, total sessions
- **Lightweight** — no background processes, loads only the selected period, SQLite-backed (no polling)

## Screenshots

### Home / Dashboard
![Home](docs/screenshots/home.png)

### Calendar
![Calendar](docs/screenshots/calendar.png)

### Notes
![Notes](docs/screenshots/notes.png)

### Timetable
![Timetable](docs/screenshots/timetable.png)

### Goals
![Goals](docs/screenshots/goals.png)

## How It Works

### Study Timer
1. Pick a subject from the dropdown (or add a new one).
2. Click **Start** to begin a session. The timer counts up.
3. Click **Stop and save** to record the session. Time is added to that subject and to today's total.
4. Sessions are stored in SQLite (`%APPDATA%\StudyFlow\studyflow.db`).

### Daily Goals
- Default goal is set on the **Goals** page (chips from 30 min to 16 h).
- Per-date overrides are saved to the `daily_goals` table. Changing a future date's goal does not affect past days.
- The calendar shows a ✓ on days where the goal was met.
- The home ring shows progress toward today's goal.

### Calendar Views
- **Month** — 6×7 grid (42 cells) with per-day study time and intensity level (0–4).
- **Week** — 7-day strip with totals.
- **Year** — 12-month overview, 365 cells, click any day to jump to that month.

### Data Storage
- All data lives in a single SQLite database at `%APPDATA%\StudyFlow\studyflow.db`.
- Tables: `subjects`, `totals`, `sessions`, `notes`, `blocks`, `daily_goals`, `meta`.
- No cloud, no accounts, no telemetry.

## Download

Grab the latest release from the [Releases page](https://github.com/yuvkush7/StudyFlow/releases).

- **`StudyFlow-1.0.0-Setup.exe`** (98 MB) — installer, creates Start-menu + desktop shortcuts
- **`StudyFlow-1.0.0-portable.exe`** (90 MB) — single file, no install

## Run from Source

```bash
cd study-tracker
npm install
npm start        # run the app
npm run smoke    # run smoke tests
npm run dist     # build installer exe
```

## Tech Stack

- Electron 38
- Node.js built-in SQLite (`node:sqlite`)
- Vanilla HTML/CSS/JS (no framework, no charting library)

## License

MIT