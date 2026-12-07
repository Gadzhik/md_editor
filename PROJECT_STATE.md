# PROJECT_STATE — Markdown Editor V4

The project's living log. Add dated entries at the BOTTOM; don't rewrite the past.
Both OSes (Windows/Kubuntu) write here. The source of truth for status.

---

## State snapshot (as of 2026-06-30, Windows)

- **Stage:** V4 (AI-powered), a working app with iterative improvements. Latest
  commits: zoom feature completed (added `zoomService.js` + toolbar buttons);
  docs on reading-position persistence, backup limit, Linux build/run;
  per-file reading position for tabs + capped autosave backups.
- **Stack:** Electron (29.4.6), Node 22.x, KaTeX, Mermaid. AI via Ollama/LM Studio.
  Branch `main`, clean working tree.
- **Done:** GFM/tables/task lists, project Explorer, tabs, KaTeX+Mermaid,
  per-file reading position, autosave with a backup limit, AI chat +
  inline assistant (Rewrite/Explain/Summarize), Git auto-versioning, PDF/HTML
  export, Zen Mode, zoom, UI customization (hiding panels), Ollama/LM Studio
  switching with automatic port.

## Current front

- Whatever the owner assigns. (There is no explicit roadmap file — the front is
  set by tasks.)

## Cross-OS notes

- **Main point:** Electron native binaries are OS-specific. On the first run on
  Kubuntu, delete `node_modules` and run `npm install`, or reinstall Electron for
  Linux (see the pitfall in CLAUDE.md).
- Continuity goes through git. Don't carry over `node_modules/` or `dist/`.

---

<!-- Add new entries below: ## YYYY-MM-DD (OS) — what was done -->

## 2026-12-07 (Windows) — English docs, session retention

- README, CLAUDE.md, PROJECT_STATE.md and the session-start prompts translated to
  English; English is now the default language for docs and README. The app UI
  was already fully English (no Russian strings in the code).
- README: the nonexistent `npm run dist:linux` replaced with
  `npx electron-builder --linux`.
- Why the old dialogs were missing: Claude Code deletes local session transcripts
  older than 30 days by default, and sessions are tied to the project path (the
  repo moved from `C:\ai_dev\md_editor` to `%USERPROFILE%\ai_dev\md_editor`).
  On this machine `cleanupPeriodDays` is now 3650 in `~/.claude/settings.json`
  (a per-machine setting — set it on Kubuntu too).
- Considered and cancelled by the owner: making the app the default for .md/.pdf
  and adding an Explorer context-menu entry. All that code was rolled back;
  nothing was registered.
