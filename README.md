# StudySprint — Smart Study Planner

StudySprint is a browser-based personal study planner and revision tracker built for the **IAIB 2026 — BUILD - Education** problem statement. It helps students log study sessions, monitor progress toward a weekly study-hours goal, identify subjects with low confidence, and get timely reminders for neglected subjects or weekly hour deficits.

## Features Included

### Mandatory Features
- **F1 — Add & Validate Entries:** Log study sessions with Date, Subject, Minutes Studied, and Confidence rating (1–5), with validation against missing fields, non-positive minutes, or future dates.
- **F2 — Saved History:** View logged sessions sorted newest-first, persisted in browser `localStorage` across page reloads and browser restarts without requiring a login or backend server.
- **F3 — Edit & Delete:** Edit or remove any saved study session, updating totals, charts, progress bars, and smart alerts immediately.
- **F4 — Filter & Search:** Search sessions by subject name and filter records using a start and end date range.
- **F5 — Goal & Dashboard:** Set a weekly study-hours target and view total hours studied in the last 7 days (including today and the previous 6 days), a study-time-per-subject chart, the weakest subject by lowest recorded confidence, and a weekly goal progress bar.
- **F6 — Smart Alerts:** Dynamic alerts that update as data changes, including date-based inactivity alerts (such as reminding when a subject has not been studied for 3 or more days) and weekly target deficit alerts.

### Optional Bonus Features
- **Focus Timer:** Built-in 25-minute countdown timer with Start, Pause, and Reset controls.
- **Exam Countdown:** Set an exam name and target date to track days remaining.

## Tools, Libraries & AI Disclosure

Per the contest rules, here are all tools and libraries used to build this project:
- **AI Tool:** Gemini (used for code generation, feature structuring, and documentation drafting)
- **Frontend / Styling:** HTML5, Vanilla JavaScript, Tailwind CSS (via CDN)
- **Data Visualization:** Chart.js (via CDN)
- **Analytics:** Google Analytics 4 (`gtag.js`, Measurement ID: `G-Z8ZFVCZ9G7`) for visitor and engagement metrics[span_0](start_span)[span_0](end_span)
- **Storage:** Browser `localStorage` (client-side only; no external database or backend)

## Privacy & Sample Data Note

- Only sample/fictional study data is included or used; no real personal details are stored.
- No passwords, API keys, or secrets are included in this repository.

## Screenshots

- `screenshots/desktop-dashboard.png`
- `screenshots/mobile-view.png`

## Live Demo & Submission Notes

- **Live Link:** https://syedasubiya4541-droid.github.io/StudySprint-/[span_1](start_span)[span_1](end_span)
- **Demo Video:** Add your 2–3 minute Unlisted YouTube or public Google Drive video link here
- **Author:** Syeda madeeha[span_2](start_span)[span_2](end_span)
