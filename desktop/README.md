# ChudGPT Desktop

> **ChudGPT terminology:** In ChudGPT's project terminology, AI stands for Artificial Idiot. It does not mean Artificial Intelligence, and the project is not presented as SI.

ChudGPT Desktop is a native client for the ChudGPT model families. It is an Electron, React, and TypeScript application—not a wrapper around the website. The native main process owns API networking, file dialogs, local storage, window controls, safe external links, and startup integration; the isolated renderer implements the desktop interface.

## Features

- Frameless, resizable, high-DPI desktop window with native minimize, maximize, and close controls
- Persistent multi-chat library with one API `session_id` per conversation
- An in-composer selector for all 14 published ChudGPT profiles: Public, Music, ten main-family models, and Plato/Plato Mini
- Each conversation retains its selected model; switching models starts a separate chat
- Instant local search across titles and messages
- New, switch, rename, delete, and clear-all chat workflows
- Markdown, multiline answers, selectable text, fenced code blocks, and copy actions
- Stop/cancel requests, duplicate-send prevention, timeouts, status checks, and offline-safe error messages
- Local JSON export/import with validation and a 10 MB import safety limit
- Twenty-three themes (the original three plus twenty new choices), from Synthwave Arcade and Galaxy Brain to Retro Terminal and Maximum CHUD
- Custom interface scale, glow, density, chat width, sidebar width, composer text size, and reduced-animation controls
- Optional performance mode, configurable server-status polling, and bounded message rendering for long conversations
- Keyboard shortcuts: `Ctrl+N`, `Ctrl+K`, `Ctrl+,`, and `Ctrl+L`
- First-launch explanation and experimental-model warning
- No analytics, tracking, accounts, API keys, or code execution

Chats remain in Electron's local application-data store. Only messages sent for generation leave the computer and go to the selected model's API at `https://chudgpt-public.vercel.app` or `https://chudgpt-xi.vercel.app`. Plato sends a bounded selection of the current conversation's turns and does not use server sessions.

## Architecture

```text
desktop/
├── electron/       Native main process and context-isolated preload bridge
├── src/
│   ├── components/ Reusable interface components
│   ├── lib/        API and validated persistence helpers
│   └── App.tsx     Application state and workflows
├── assets/         ChudGPT application icons
└── release/        Generated packages (ignored by Git)
```

The renderer has no Node.js access. API requests cross a narrow IPC bridge and are performed by the main process. External navigation is denied unless the exact address is in the allowlist. Model-generated code is rendered strictly as text and is never executed.

## Development

Requirements: Node.js 22.12 or newer and npm 10 or newer. The release workflow uses Node.js 22.

```powershell
cd desktop
npm install
npm run dev
```

Verification:

```powershell
npm run format:check
npm run lint
npm run typecheck
npm test
npm run build
```

## Production packages

Windows (locally supported):

```powershell
npm run package:win
```

This produces an NSIS installer and portable executable under `desktop/release/`.

Apple Silicon macOS (locally supported):

```bash
npm run package:mac
```

This runs the full production build and produces an arm64 `.dmg` and `.zip` under `desktop/release/`. Local builds remain unsigned until Apple Developer signing and notarization credentials are configured.

Tagged releases use `.github/workflows/desktop-release.yml` to build independently on native runners:

- Windows: NSIS `.exe` installer and portable `.exe`
- macOS: `.dmg` and `.zip`
- Linux: portable `.AppImage`

macOS artifacts are unsigned unless Apple signing/notarization credentials are configured. Windows packages are unsigned unless a code-signing certificate is configured. Linux packages do not require signing for local installation.

Release tags use the form `desktop-v<version>`.

## Availability and privacy

The app is a client, not a bundled model. The owner-hosted inference service must be online. If it is unavailable, existing local chats remain intact and the interface offers a clear error rather than freezing.

**ChudGPT-Public is an experimental small language model. Responses may be inaccurate, inconsistent, or incorrect. Do not rely on it for important decisions.**

Supported release targets are Windows 10/11 x64, recent macOS releases on the architecture produced by the native GitHub runner, and common x64 Linux distributions capable of running AppImage or Debian packages.
