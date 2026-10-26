Inside your storage, every project gets its own folder:

```
Bird Cam/
├── Bird Cam – Dashboard.md        progress, next step, "pick up again", task tables
├── Bird Cam – Dashboard.html      only for local storage (open in a browser)
├── Bird Cam – Interview.md        questions and your answers
├── Bird Cam – Needs Analysis.md
├── Bird Cam – Plan.md
├── Bird Cam – Tool Check.md
├── Bird Cam – Ideas.md            created once you add an idea
├── Tasks/                         one note per phase with its checklist
│   ├── Phase 1 – Camera takes a photo.md
│   └── …
└── projekthelper-state.json       Vibewright's internal state – please don't edit
```

- **Obsidian with Dataview:** the dashboard uses live Dataview tables. Without Dataview, Vibewright writes static tables and refreshes them whenever something changes.
- **Kanban:** if your vault has a `Projekte-Kanban.md` with a `## Backlog` column, new projects are added there automatically.
- In German projects the names are German (`Bedarfsanalyse`, `Werkzeug-Check`, folder `Punkte`).

You can tick tasks directly in Obsidian too – Vibewright reads them back.

---
[← Tool check](EN-07-Tool-check) · [Contents](Home-English) · [Cockpit →](EN-09-Cockpit)
