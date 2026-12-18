# AgileFlow — Kanban & Sprint Management Board

Sprint management interface featuring drag-and-drop transitions, search and priority filtering, live column counters, and resilient LocalStorage persistence.

## Features

- **Drag-and-Drop + Touch Stage Controls:** Move tickets across Backlog, In Progress, Review, and Completed via drag-and-drop or `<` / `>` stage transition buttons.
- **Create, Edit & Reset Flows:** Add new tickets, edit existing ticket details, or reset to demo sprint tasks via an accessible `Escape`/backdrop modal.
- **Search & Priority Filtering:** Filter tickets in real time by keyword or priority level without mutating saved board metrics.
- **Resilient Local Persistence:** Safely parses and stores sprint state in LocalStorage with CDN-offline icon fallback handling.

## Usage

Open `index.html` in any modern browser or serve statically:

```bash
npx serve .
```
