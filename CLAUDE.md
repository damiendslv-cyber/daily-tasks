# Daily Tasks — notes for Claude

A mobile-first daily task tracker (installable web app / PWA). The owner uses it on iPhone and shares the Netlify link with other people. Netlify auto-deploys every push to `main` — there is no build step.

## Files
- `index.html` — the whole app: HTML, CSS and JavaScript in one file. Script is wrapped in `{ }` at the end of `<body>`.
- `sw.js` — service worker for offline use. Network-first, cache fallback. Cache name `daily-tasks-vN`.
- `manifest.json` — home-screen app name, colours, icons.
- `icon-180.png` (Apple touch icon), `icon-192.png`, `icon-512.png`.
- `xlsx.min.js` — SheetJS 0.18.5 (mini build), loaded on demand for Excel export. Don't replace with a CDN; it must work offline.
- `netlify.toml` — publish dir `.` and no-cache headers for `index.html` and `sw.js`.

## How the app works
- **Data lives only in each user's browser**: `localStorage` key `dailyTasks.v1` holds an object `{ id: task }`. There is no server or account. Never rename this key or change existing task fields in a way that breaks old data — real people have tasks saved. If a format change is needed, migrate old data on load.
- Task shape: `{ id, title, date:'YYYY-MM-DD', time:'HH:MM'|'' , pri:'0'|'1'|'2' (normal/high/medium), repeat:bool, doneDates:[dates], skip:[dates], created:ms, movedFrom?:date }`. Repeating tasks show on every day from `date` onward except `skip`; completion is per day via `doneDates`.
- Last backup time: `localStorage` key `dailyTasks.lastBackup`.
- Dates are local dates built with `key(new Date())` — never `toISOString()` (UTC shifts the day in Australia).
- Views: **Dashboard is the first/default page**; Tasks view is `#tasks`.
- Features to keep working: time-of-day greeting on the Dashboard; swipe right on a task to complete/undo and swipe left for Move/Delete (`toggleTask`, `deleteTask`, pointer handlers); strawberry burst `celebrate()` when a day becomes all done; compact add bar whose options open while adding (`#addBar.open`); add/edit/delete with undo; daily repeats; move a task to another day and time (`openMove`/`moveTask`); "move unfinished to today"; filters; dashboard widgets (today ring, streak, 30-day rate, week bars, 5-week activity calendar with date + done/total counts, priorities, habits, coming up); Export & backup (Excel .xlsx, CSV, full JSON backup, restore); 7-day backup reminder.
- Saving files uses the iPhone share sheet (`navigator.share` with a File), falling back to a download link.
- Any text from tasks must be escaped (`esc()`) or set with `textContent` — never inserted as raw HTML.

## Design
Strawberry red and white theme with an automatic strawberry dark mode (`@media (prefers-color-scheme:dark)` overrides the same variables — use variables like `--surf`, `--track`, `--ink`, never hard-coded light colours, so both modes keep working; test both). Colours are CSS variables in `:root` (strawberry `#e0244d`, deep berry `#b5103a`, blush `#fff0f3`, ink `#2a0f16`); the red header has a faint seed-dot pattern. Fonts: Space Grotesk (numbers/headings) + Inter. Mobile first: test at 390px wide; respect iPhone safe areas (`env(safe-area-inset-*)`); tap targets ≥ 44px; inputs 16px so iOS doesn't zoom.

## Making an update — every time
1. Make the change in `index.html` (and other files if needed).
2. **Bump the version** so phones pick up the update:
   - footer text `Version X.Y` in `index.html`
   - `CACHE='daily-tasks-vN'` in `sw.js` (increase N)
3. **Test before pushing**: open `index.html` in a headless browser at 390×844 (e.g. Playwright), check there are no console/page errors, and screenshot the Dashboard and Tasks views. Check that existing saved tasks still load (seed `localStorage` with a few tasks first).
4. Commit with a clear message and push to `main`. Netlify publishes in about a minute.
5. Tell the owner: on iPhone, close the app fully and reopen it while online (sometimes twice) to get the new version. If the icon or app name changed, they must delete the home-screen icon and add it again from Safari (tasks are not lost).

## Don'ts
- Don't add logins, servers, analytics or third-party scripts — the app is private and works offline.
- Don't commit secrets or anyone's task data.
- Don't change the Netlify publish settings or delete files other people's phones rely on (`sw.js`, `manifest.json`, icons) without a replacement.
