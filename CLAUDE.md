# B&B CO. HQ: guide for Claude

Business app for B&B CO., a lawn and property services business in Toronto. The owner isn't a programmer, so explain changes in plain language and keep them small and safe.

## How it's built
- **Hosting:** GitHub Pages, from the `main` branch, root folder. Live at https://sachadolejsi.github.io/bnb-hq/. Merging to `main` publishes within about a minute.
- **No build step.** Plain HTML, CSS and JavaScript. No npm, no framework, no bundler. Keep it that way unless the owner agrees otherwise.
- **`index.html`** holds the whole app: styles in `<style>`, markup, then one big inline `<script>` wrapped in an IIFE. Sections are marked with comments like `// ---------- JOBS ----------`.
- **`firebase-shim.js`** (ES module) connects the app to Firebase: Google sign-in through Auth, and Firestore with an offline cache. It exposes `window.claude.use(name)`:
  - `use('db')` gives a small document API: `db.doc('coll/id').set/update/delete/get/onSnapshot` and `db.collection('coll').limit(n).onSnapshot`. Paths are relative. The shim prefixes them with `businesses/bnb/`.
  - `use('downloads')` gives `save({filename, data})`, which triggers a browser download.
  - `use('assets')` handles receipts: photos are shrunk to JPEG and stored as data URLs in `businesses/bnb/receipts/{id}`.
  - The app was first built as a Claude artifact. The shim keeps that API so the app code didn't need rewriting. Don't call Firebase directly from `index.html`; add to the shim instead.
- **`sw.js`** is the service worker. The app shell is network-first; libraries and fonts are cached. **Bump `CACHE` (for example `bnb-hq-v2`) whenever `sw.js` logic or the cached file list changes.**
- **`manifest.webmanifest`** and **`icons/`** make it installable (PWA).
- Libraries come from CDNs: jsPDF from cdnjs (invoice and quote PDFs), Firebase 10.12.2 from gstatic, Google Fonts.

## Data model (Firestore, under `businesses/bnb/`)
- `clients/{id}`: name, address, phone, email, frequency (weekly | biweekly | monthly | oncall | none), mowPrice, frontPrice, mowMinutes, pay (each | monthend | plan), bwGroup (A | B), route, active, notes, nextPrice, importedMows, importedMowRevenue, day, exceptions (see Schedule below), history (see below)
- `clients.history`: past-season lawn totals that have no dates, e.g. `{"2025": {mows, revenue, frequency, mowPrice, frontPrice, importBatch}}`. They count only for that year (Overview, client stats, tax summary, the year list), using `histEntries` / `historyByClient` / `historyRevenue`. Not in the monthly chart or CSV exports. Note that `importedMows` / `importedMowRevenue` are **2026** numbers; don't use them for other years.
- `weeks/{YYYY-MM-DD Monday}`: entries {clientId: {amount, paid, date, name, address, front, invoiceId}}, carry [ids], moved [ids]. One doc per week holds all mows.
- `jobs/{id}`: date (date completed; empty = not done yet), clientId, clientName, address, service, amount, hours, paid, kind (project | sub | mow-import), invoiceId, notes, scheduledDate, startTime, durationHours, assignedCrew (see Schedule below)
- `quotes/{id}` and `invoices/{id}`: number (Q-0001 / INV-0001), date, due or validDays, clientId, clientName, address, items [{desc, qty, rate}], taxRate, status, notes, campaign, refs (invoices: the mows and jobs they cover)
- `expenses/{id}`: date, category, description, amount, receipt, receiptType
- `crew/{id}` and `shifts/{id}`: workers and logged hours. Paying a worker creates a Labour expense.
- `weekplans/{Monday}`: days {clientId: dow 0=Mon..6=Sun}, focus
- `settings/business`: business details, taxRate, goals, weeklyGoal, targetRate, calc (quote calculator rates), pin (hashed passcode: hash, salt, mins = lock after this many minutes away, 0 = every time), seasonStart / seasonEnd (mowing season as `MM-DD`; missing means the defaults 05-01 and 10-31; blank means all year)
- Passcode timing: the last-use time is kept in the browser's `localStorage` (`bnb.lastActive`), so closing and reopening the app within `mins` doesn't ask again.
- `receipts/{id}`: data (data URL), type
- Week groups: a week is "A" when the number of whole weeks from 2026-01-05 to its Monday is even.

## Schedule data model
Helpers live in the `// ---------- SCHEDULE (data layer) ----------` section of `index.html`.
- **Jobs.** `scheduledDate` (`YYYY-MM-DD`; empty or missing = unscheduled), `startTime` (`HH:MM`, optional), `durationHours` (number or null), `assignedCrew` (array of `crew` ids; missing = []).
- **Done vs. not done.** A job is done when it has a completed `date` (`jobDone(j)`). Jobs that aren't done are left out of revenue, unpaid totals, CSV exports and pricing stats, and are listed under "Not done yet" on the Jobs page. A job on an invoice must stay done. Every job made before scheduling existed has a `date`, so it counts as done.
- **Recurring lawns.** Weekly and bi-weekly clients have `day` (0=Mon..6=Sun, the same numbering as `weekplans`). There is **no record per week**. Visits are calculated with `lawnOccurrences(client, from, to)`: weekly means every week on `day`; bi-weekly means only weeks whose group matches `bwGroup`. Monthly, on-call, inactive clients, and clients with no `day` (or bi-weekly with no group) get no calculated visits. Regular visits only fall inside the mowing season (`inSeason(date)`, from `settings.seasonStart`/`seasonEnd`; a season can wrap past New Year). A visit moved from inside the season to a date outside it still shows. The Lawns tab ignores the season.
- **Exceptions.** Only changes are stored, on the client: `exceptions: [{ date, skip: true } | { date, to }]`, where `date` is the regular visit date being skipped or moved. A moved visit appears in the range that contains `to`. When `day`, `frequency` or `bwGroup` changes, the client form drops exceptions that no longer fall on a regular date. Missing = no exceptions.
- **Everything at once.** `scheduleBetween(from, to)` returns lawn visits plus jobs with a `scheduledDate`.
- **Schedule tab** (`// ---------- SCHEDULE (view) ----------`): a calendar-style week built on `scheduleBetween`. Timed jobs sit in an hour grid. Untimed jobs, and one "Lawn mowing" bar per mowing day, sit in an all-day row. At 960px and below it becomes a list by day. Tapping a job opens `jobInfoDialog` (details, with Edit). Tapping "Lawn mowing" opens `lawnDayDialog` (that day's lawns). From there, **→** on a lawn or **Push all to next day** (`pushLawns`) saves a move on each client that isn't mowed yet (`exceptions: { date: regular date, to: next day }`). Pushing an already moved visit just moves its `to` on, and an in-dialog Undo restores the clients. This is the only part of the Schedule that writes data. Tapping an empty slot or "+ Schedule a job" opens the job form as not done, with the date and time filled in. Day hours are job `durationHours` plus lawn `mowMinutes`, and a day over `SCHED_FULL_HOURS` (8) is flagged. Apart from those pushes, the view writes nothing. On phones it's in the More menu.
- **Not merged yet.** The older per-week tools (`weekplans` days from "Plan days", and `weeks.moved` / `carry` from rain moves) don't read or write the new fields yet, and `lawnOccurrences` ignores them. The schedule screens are where they should be brought together.

## Import 2025 (temporary)
- Settings → Import 2025 (`// ---------- IMPORT 2025 (temporary) ----------` in `index.html`) reads the owner's cleaned 2025 .xlsx in the browser with SheetJS 0.20.3 from cdn.sheetjs.com (loaded only on that screen, pinned with an SRI hash).
- Everything it creates is tagged `importBatch: "2025-sheet"` (and `history.2025.importBatch`), and "Undo import" removes exactly those. It refuses to run twice.
- To remove it: delete that section and the "Import 2025" panel in `VIEWS.settings`. Keep `client.history` and the code that reports it.
- Never commit the spreadsheet or a backup. `.gitignore` blocks `*.xlsx`, `*.xls`, `*.csv` and `*backup*.json`.

## Security
- Firestore rules live in the Firebase console, not in this repo. Only members listed in `businesses/bnb.members` can read or write. Never weaken rules, and never put client data in this repo. It's **public**.
- The Firebase web config in `firebase-shim.js` is meant to be public. Never add service-account keys or other secrets.

## Working rules
- Make small, focused changes. Explain what changed and how to check it in the app.
- Preserve existing data shapes. When adding a field, handle old records that don't have it.
- Test before pushing: open `index.html` with a local server and check there are no console errors. Mock Firebase if needed.
- The owner prefers a short summary first, then detail. Tell them directly if an idea is risky.
