# Markdown Editor V4 (AI Powered)

A modern, fast and feature-rich Markdown editor built on Electron. Work with local files and projects, and use AI to help you write and edit text.

## Features

-   **Full Markdown**: GFM, tables, task lists.
-   **Math and diagrams**: formulas rendered with **KaTeX**, diagrams with **Mermaid**.
-   **Project management**: tree-style Explorer for working with folders.
-   **Tabs**: work with several files at once.
-   **Reading position memory**: the scroll position is saved and restored per file, across tab switches and app restarts. It works even when the editor panel is hidden (the position is taken from the preview pane).
-   **Autosave with limited backups**: a backup copy (`*.backup-…`) is made only when the file actually changed, and at most N recent copies are kept per file (3 by default, set with `autoSaveBackupLimit`) so the disk doesn't fill up.
-   **AI integration (V4)**:
    -   **AI Chat**: a side panel for discussing your text.
    -   **Inline Assistant**: select text and ask for improvements (Rewrite, Explain, Summarize) right in the editor.
    -   Local LLMs via **Ollama** or **LM Studio** (OpenAI-compatible API).
-   **Git auto-versioning**: automatic commits on save (if the folder is a Git repository).
-   **Export**: save notes as **PDF** and **HTML**.
-   **Zen Mode**: distraction-free focus mode (F11).
-   **UI customization**: hide the sidebar, editor or preview to set up your ideal workspace.
-   **Flexible settings**: quick provider switching with the server address set automatically (port 11434 for Ollama, 1234 for LM Studio).

The interface language is English.

## Installation and running

### Prerequisites
1.  [Node.js](https://nodejs.org/) (LTS recommended).
2.  (Optional) [Ollama](https://ollama.com/) or [LM Studio](https://lmstudio.ai/) for local AI.

### Steps
1.  Clone or download the repository.
2.  Open a terminal in the project folder.
3.  Install dependencies:
    ```bash
    npm install
    ```
4.  Start the app:
    ```bash
    npm start
    ```

> **Running on Linux:** if dependencies were installed on Windows, `node_modules` contains the Windows build of Electron and `npm start` fails with `Syntax error: end of file unexpected`. Options:
>
> - reinstall Electron for Linux: `npm install electron@29.4.6` (this breaks the Windows setup, if you need it);
> - or run the source with the unpacked Linux Electron from the cache:
>
>   ```bash
>   unzip -q ~/.cache/electron/electron-v29.4.6-linux-x64.zip -d /tmp/electron-linux
>   ELECTRON_ENABLE_LOGGING=1 /tmp/electron-linux/electron . --no-sandbox --enable-logging
>   ```

## Building and packaging

### Unpacked build (for testing)

A quick build without an installer. The result is a ready-to-run folder with an `.exe`.

```bash
npm run pack
```

Output: `dist/win-unpacked/Markdown Editor V3.exe` — run it directly, or copy it to a USB stick or another PC.

### Windows installer (NSIS)

A full installer for distribution, with automatic installation, shortcuts and an uninstaller.

```bash
npm run dist
```

Output: `dist/Markdown Editor V3 Setup 3.0.0.exe`

### Linux build (.AppImage, .deb)

```bash
npx electron-builder --linux
```

Output in `dist/`:

-   `linux-unpacked/md-editor` — unpacked binary, run with: `./dist/linux-unpacked/md-editor --no-sandbox`
-   `Markdown Editor V3-3.0.0.AppImage` — portable (`chmod +x`, then run)
-   `md-editor_3.0.0_amd64.deb` — install with: `sudo dpkg -i dist/md-editor_3.0.0_amd64.deb`

> electron-builder downloads the Linux Electron into its cache (`~/.cache/electron`) by itself, so the Windows build in `node_modules` doesn't interfere with building for Linux.

### Other platforms

By default `electron-builder` builds for the current OS. For other targets:

```bash
# macOS (.dmg)
npx electron-builder --mac

# Linux (.AppImage, .deb)
npx electron-builder --linux
```

> **Note:** cross-compiling (for example, building the macOS version on Windows) has limitations. For reliable results, build on the target OS.

### Build settings

The configuration is in `package.json` → `build`:

| Setting | Value |
|----------|----------|
| `appId` | `com.mdeditor.local` |
| `productName` | `Markdown Editor V3` |
| `directories.output` | `dist` |
| `win.target` | `nsis` |

## Keyboard shortcuts

-   `Ctrl + O`: Open file.
-   `Ctrl + Shift + O`: Open project folder.
-   `Ctrl + S`: Save the current file.
-   `Ctrl + F`: Search the text.
-   `Ctrl + B`: Make the selection bold.
-   `Ctrl + I`: Make the selection italic.
-   `F11`: Toggle Zen Mode (focus mode).
-   `Ctrl + E`: Show/hide the editor.
-   `Ctrl + Shift + B`: Show/hide the sidebar.
-   `Ctrl + Shift + P`: Show/hide the preview.
-   `Esc`: Close dialogs (AI settings).

## AI setup

The editor supports two ways to connect a local AI:

### Option A: Ollama (default)
1.  Make sure **Ollama** is running.
2.  In the app, open AI settings (⚙️).
3.  Choose the **Ollama** provider. The server address is set to `http://localhost:11434` automatically.

### Option B: LM Studio
1.  Start **LM Studio** and enable the Local Server.
2.  In the app, open AI settings (⚙️).
3.  Choose the **LM Studio / Compatible** provider. The server address changes to `http://localhost:1234` automatically.

### Common steps
1.  After choosing a provider, click **Test Connection & Fetch Models**.
2.  Pick a model from the list.
3.  Click **Save & Close**.

## Tech stack

-   **Core**: Electron, Node.js.
-   **Frontend**: Vanilla JS, CSS (glassmorphism design).
-   **Libraries**:
    -   `markdown-it` (rendering)
    -   `highlight.js` (code highlighting)
    -   `mermaid` (diagrams)
    -   `simple-git` (Git integration)
    -   `katex` (math)

---
Built for efficient work with text and code.
