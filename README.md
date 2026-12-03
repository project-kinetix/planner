Smart Deadline Planner · by Kinetix

A client-side deadline and workload planner for students. No backend: everything runs in the browser and is stored in localStorage, separately for each Google account.

Features
Auto-Arrange: ranks tasks by slack (working hours left minus effort) and priority, with a manual ↑/↓ mode.
Overload warning: flags when the work due by a deadline can't fit in your available working time (default 08:00–23:00, set WORK_START / WORK_END in index.html).
Weekly workload chart for the current Mon–Sun week.
Reminders: in-app and browser alerts 24 h before, at start time, 1 h before, and when overdue.
Calendar export (.ics) per task.
Daily reset: completed tasks move to History at midnight; unfinished tasks carry over.
Backup: Export / Import tasks and history as JSON.
Light and dark themes (saved), installable as a PWA, works offline.
Files

index.html (app) · sw.js (offline cache) · manifest.json · icon-192.png, icon-512.png

Deploy (GitHub Pages)
Settings → Pages → deploy from main / root.
In Google Cloud Console, add https://project-kinetix.github.io to the OAuth client's Authorized JavaScript origins (origin only, no path).
When you ship an update, bump CACHE in sw.js if you change cached files.
