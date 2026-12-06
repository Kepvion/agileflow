# AgileFlow — Kanban & Sprint Management Board

Sprint management interface featuring drag-and-drop transitions, search and priority filtering, live column counters, and resilient LocalStorage persistence.

## Features

- **Drag-and-Drop Columns:** Move tickets smoothly across Backlog, In Progress, Review, and Completed via native HTML5 Drag and Drop.
- **Search & Priority Filtering:** Filter tickets in real time by keyword or priority level without mutating saved board metrics.
- **Resilient Local Persistence:** Safely parses and stores sprint state in LocalStorage with fallback error handling.
- **Accessible Ticket Modal:** Keyboard `Escape` and backdrop dismiss support with strict input validation.

## Usage

Open `index.html` in any modern browser or serve statically:

```bash
npx serve .
```
