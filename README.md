# moneywiseiaib1
MoneyWise – Pocket Money & Savings Tracker (IAIB 2026)
A browser-based tracker for students: log pocket money and expenses, see where money goes, and save towards a goal with a target date. No login, no backend. Data stays in your browser (localStorage).

Features
Mandatory (F1–F6)

F1 Add entry: date, money in/out, category, amount (₹), note. Rejects blanks, zero/negative amounts, impossible or future dates.
F2 Saved history: newest first, kept after refresh or reopening the browser.
F3 Edit and delete: dashboard, charts, progress and alerts update instantly.
F4 Search, category/type filter and date range.
F5 Goal and dashboard: received, spent, balance, category donut chart, 7-day and 6-month bar charts, goal progress bar.
F6 Smart alerts: "Save ₹X a day to reach your goal in N days", "Food & snacks make up N% of your spending", inactivity, week-over-week change, budget warnings.
Bonus: monthly budget, no-spend streak, badges and milestones, rule-based money coach (uses only your own data), dark mode, JSON/CSV export, JSON import, sample data, cross-tab sync.

Notes
Goal progress = current balance ÷ target. "This week" = last 7 days including today.
Private/incognito windows keep data only until that window closes (browser rule). Use Export JSON to keep a backup.
Use only fictional data.
Run
Open index.html in any browser, or host the folder on GitHub Pages (Settings → Pages → Deploy from branch → main / root).

Tools used
Plain HTML, CSS and JavaScript (no libraries, no API keys). Built with help from Claude (Anthropic AI assistant). Charts are hand-drawn SVG.
