# ✅ Taskr — To-Do List App

A minimal, dark-themed to-do list web app built with vanilla HTML, CSS, and JavaScript. No frameworks, no dependencies — just open and use.

## Features

- ✅ Add, complete, and delete tasks
- ✅ Filter by All / Active / Done
- ✅ Task stats (total, done, remaining)
- ✅ Dates shown on each task
- ✅ Persists tasks using **localStorage** (survives page refresh)
- ✅ Keyboard support — press `Enter` to add a task
- ✅ Fully responsive

## Preview

> Dark-themed UI with a clean card layout, animated task entries, and live stats in the header.

## Getting Started

No installation needed. Just open the file in your browser.

```bash
git clone https://github.com/YOUR-USERNAME/todo-list-app.git
cd todo-list-app
open index.html   # macOS
# or double-click index.html on Windows/Linux
```

That's it — the app runs entirely in the browser.

## Project Structure

```
todo-list-app/
├── index.html   # All HTML, CSS, and JS in one file
└── README.md
```

## How It Works

- Tasks are stored as a JSON array in `localStorage` under the key `taskr-tasks`
- Each task has an `id`, `text`, `done` flag, and `created` timestamp
- The UI re-renders on every state change — no virtual DOM needed
- Filtering is done in memory; no tasks are deleted when you switch filters

## Tech Stack

| Technology | Purpose |
|---|---|
| HTML5 | Structure |
| CSS3 | Styling & animations |
| Vanilla JavaScript | Logic & DOM manipulation |
| localStorage API | Data persistence |

## License

MIT License — free to use and modify.
