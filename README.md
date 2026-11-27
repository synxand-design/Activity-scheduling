# Activity Scheduler

A small, no-build scheduling web app: recurring activities, a daily and weekly view, a month calendar, a timer, manual time logging, insights (adherence, streaks, planned vs logged), a profile page, and a user login. All data is stored locally in the browser (`localStorage`) — there is no server.

## How to run

Open `index.html` in Chrome, Edge or Firefox (double-click it). No installation needed.

Optional local server:

```bash
cd activity-scheduler
python3 -m http.server 8000
# then open http://localhost:8000
```

## Folder structure

```
activity-scheduler/
├── index.html          # page shell: sidebar, tabs, script/style links
├── README.md
├── css/
│   └── styles.css      # all styling (layout, components, calendar, profile, login)
└── js/
    ├── utils.js        # constants (days, categories, colours) + date/format helpers
    ├── data.js         # localStorage load/save + sample data generator
    ├── engine.js       # scheduling engine: recurrence, adherence, streaks, planned vs actual
    ├── views.js        # HTML builders for Today, Week, Activities, Log time, Insights
    ├── extras.js       # Calendar, My profile and Admin screens + their click/submit handlers
    ├── auth.js         # sign-up, login, logout, per-user data, signed-in box in the sidebar
    └── app.js          # render loop, timer bar, click/form handlers, start-up
```

Scripts are plain (non-module) files that share one global `AS` namespace, so the app works straight from `file://`. **Load order in `index.html` matters:** `utils → data → engine → views → extras → auth → app`.

## Features

- **Login / sign-up / log out** – every account gets its own activities, logs and profile
- **Today** – scheduled occurrences, flexible weekly targets, start/stop timer, one-tap logging
- **Calendar** – month grid, pick a day to see and tick off its schedule
- **Week** – 7-day table, tap an occurrence to mark done / undo, previous/next week
- **Activities** – create / edit / delete with rules: fixed days, every day, or flexible N-per-week
- **Log time** – add past entries with an optional note
- **Insights** – 28-day adherence, day streak, planned vs logged chart, time by category
- **My profile** – editable details with a completion bar
- **Admin** – layout preview only (see below)

## Important: login is a demo, not real security

Accounts and password hashes live in this browser's `localStorage`. That is fine for trying the app on one computer, but:

- Anyone with access to the browser can read or change the data, and accounts do not sync between devices.
- The **Admin** area is a design preview. It does not check any password, and the Admin tab is hidden for signed-in users.
- Never put a real admin email or password into these files — everything in `js/` is readable by anyone who opens the site.

Real accounts, an admin who can see other users' schedules, and role checks need a backend such as Supabase (Auth + a `profiles` table with a `role` column + row-level security).

## Where to change things

| I want to…                         | Edit                          |
|------------------------------------|-------------------------------|
| Change colours / theme             | `css/styles.css` (`:root` variables) |
| Add a category                     | `js/utils.js` (`CATS`, `CCOL`) |
| Change how adherence/streak works  | `js/engine.js`                |
| Change a screen's layout           | `js/views.js` (or `js/extras.js` for Calendar / Profile / Admin) |
| Change login / sign-up behaviour   | `js/auth.js`                  |
| Add a button / event handler       | `js/app.js`                   |
| Reset all data                     | Clear site data in the browser (keys start with `asm.`) |
