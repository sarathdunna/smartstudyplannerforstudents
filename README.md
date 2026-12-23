# Smart Study Planner

A responsive web app that helps students organize their study tasks and manage their schedule.

**Live demo:** https://sarathdunna.github.io/smartstudyplannerforstudents/

## The problem

Students often struggle to manage many study tasks at once, balance priorities and keep track of deadlines. Many planning tools are either too simple or lack reminders, progress tracking and a clear view of the week ahead, which leads to stress and inefficient study habits.

## Features

- **Task management:** create, edit, complete and delete tasks with a due date, time, priority (High, Medium, Low) and notes.
- **Reminders:** a browser notification when a task becomes due (allow notifications when the browser asks).
- **Progress tracking:** total, completed, pending and high-priority task counts.
- **7-day timeline:** the coming week laid out by day and priority.
- **Stats:** a chart of tasks due over the last 7 days, plus a study tip.
- **Stopwatch:** time your study sessions.
- **Saved automatically:** tasks are stored in the browser's local storage, so they are still there after a refresh.

## Benefit

Better time management, less stress and more productive study sessions: students stay in control of their schedule.

## Tech

- HTML5, CSS3 and plain JavaScript (no frameworks or build step)
- Mobile-responsive layout
- Hosted on GitHub Pages

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python -m http.server 5500
```

Then visit http://localhost:5500.

## Files

| File | Description |
|---|---|
| `index.html` | Page structure |
| `style.css` | Styles and responsive layout |
| `script.js` | Tasks, reminders, timeline, chart and stopwatch |
| `SMART STUDY PLANNER 1.pptx` | Project presentation |

## Licence

MIT. See [LICENSE](LICENSE).
