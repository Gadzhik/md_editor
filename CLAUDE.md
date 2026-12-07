# CLAUDE.md — Markdown Editor V4 (cross-OS)

Auto-loaded by Claude Code on ANY OS in this repository. The entry point for
cross-OS continuity (Windows ↔ Kubuntu). Claude's personal auto-memory
(`~/.claude/.../memory`) is tied to the path and does NOT carry over between OSes.
Project state lives IN THE REPO — in `PROJECT_STATE.md`.

## ⚠️ Continuity rule (read first)

1. At the start of a session, read **`PROJECT_STATE.md`** — the living status log.
2. Add dated entries to it (don't rewrite). Both OSes write to the same file.
3. Continuity goes through git — anything uncommitted won't reach the other OS.

## What the project is

A **Markdown** editor on **Electron** (V4, AI-powered). Local files, projects
(tree-style Explorer), tabs. GFM, tables, task lists; **KaTeX** math, **Mermaid**
diagrams. Per-file reading position memory; autosave with a backup limit
(`autoSaveBackupLimit`, default 3). AI: chat and an inline assistant
(Rewrite/Explain/Summarize) via local LLMs — **Ollama** (port 11434) or
**LM Studio** (port 1234, OpenAI-compatible API). Git auto-versioning on save.
PDF/HTML export. Zen Mode (F11). More in `README.md`.

Files: `main.js` (Electron main process), `preload.js`, `renderer.js`, `js/`,
`style.css`, `index.html`.

## ⚠️ Cross-OS pitfall (Electron native)

If dependencies were installed on Windows, `node_modules` contains the Windows build
of Electron — on Linux `npm start` fails with `Syntax error: end of file unexpected`.
Fixes (from README):
- reinstall Electron for Linux: `npm install electron@29.4.6` (breaks the Windows
  setup, if you need it);
- OR run with the unpacked Linux Electron from the cache:
  ```bash
  unzip -q ~/.cache/electron/electron-v29.4.6-linux-x64.zip -d /tmp/electron-linux
  ELECTRON_ENABLE_LOGGING=1 /tmp/electron-linux/electron . --no-sandbox --enable-logging
  ```
Cleanest when switching OS: delete `node_modules` and run `npm install` again.

## Cross-OS: toolchain

| | Windows (current) | Kubuntu |
|---|---|---|
| Root | `%USERPROFILE%\ai_dev\md_editor` | wherever it is cloned (run Claude THERE) |
| Node | v22.21.0 | same major |
| Electron | 29.4.6 | reinstall for Linux (see above) |
| AI (optional) | Ollama :11434 / LM Studio :1234 | same, local |

`node_modules/` and `dist/` are OS-specific and don't belong in the repo.

## Scripts

- `npm start` — run the app
- `npm run pack` — unpacked build (testing)

## Working rules

- **Builds/installers only on explicit request.** Quick check — `npm start`.
- Additive changes. **Docs, README and the app UI are in English by default.**
  Default branch — `main`.

Full history and the current front — in **`PROJECT_STATE.md`**.
