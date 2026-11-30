# Millennium Progress Tracker

A compact Millennium plugin for marking game progress in the desktop Steam Library. Set a status from Steam's game context menu or from a cover badge. Open **Progress Tracker** below Library search to review tracked games.

- **Progress and planning** — Mark games Backlog, Playing, Completed, Mastered, On Hold, or Dropped. Set an optional priority and choose a game to play first.
- **Play Roadmap** — Queue games on a Library Home shelf. Set a story or 100% achievement goal for each game. In a game’s Plan, turn on **Show on Play Roadmap** and leave its position blank to add it to the end.
- **Status suggestions** — Review optional suggestions based on Steam playtime, achievements, and inactivity.
- **Tracker tools** — Export CSV, save or merge a JSON backup, or enable automatic Steam collections for your statuses. Collection sync is optional and only manages collections created by MPT.
- **Storage** — Progress is stored locally in Steam. JSON backups include statuses, priorities, play order, and roadmap plans.

## Install

Place `com.mpt.progress.star` in `Steam/millennium/plugins`. Enable **Millennium Progress Tracker** in Millennium settings and restart Steam. The current version is 0.7.1. The plugin targets desktop Steam with Millennium 3.4 or newer.

## Build from source

Install Bun, then run:

```sh
bun install --frozen-lockfile
bun run build
```

Starlight writes the package to `dist/com.mpt.progress.star`. Steam client updates can affect the right-click integration and artwork detection.


## Contributors

- **Aloi6** — Project owner
- **OpenAI Codex** — AI-assisted development and testing
