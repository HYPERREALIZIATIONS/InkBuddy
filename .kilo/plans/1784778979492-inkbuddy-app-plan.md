# InkBuddy Implementation Plan

## Overview
Build InkBuddy, a polished Electron + React desktop app that provides a shared whiteboard canvas for visual thinking with AI. The app runs locally, proxies AI calls through an embedded server, and supports Claude, Codex, and generic API backends with optional local AI via Ollama.

## Tech Stack
- **Shell**: Electron (mature canvas ecosystem, reliable cross-platform packaging)
- **UI**: React + Vite (fast HMR, minimal config)
- **Canvas**: Fabric.js (superior freehand drawing, object manipulation, JSON serialization)
- **Styles**: Tailwind CSS (polished UI with minimal custom CSS)
- **Local Server**: Express.js (embedded in Electron main process, proxies all AI calls)
- **Persistence**: electron-store + local JSON config
- **Packaging**: electron-builder
- **Local AI**: Ollama (first-class support alongside cloud APIs)

## Project Structure
```
inkbuddy/
├── package.json
├── electron-builder.yml
├── vite.config.js
├── tailwind.config.js
├── postcss.config.js
├── src/
│   ├── main/
│   │   ├── index.js          # Electron entry
│   │   ├── server.js         # Express local API proxy
│   │   └── store.js          # electron-store config wrapper
│   ├── renderer/
│   │   ├── index.html
│   │   ├── src/
│   │   │   ├── main.jsx
│   │   │   ├── App.jsx
│   │   │   ├── components/
│   │   │   │   ├── Canvas.jsx
│   │   │   │   ├── Toolbar.jsx
│   │   │   │   ├── Sidebar.jsx
│   │   │   │   ├── SetupWizard.jsx
│   │   │   │   └── Logo.jsx
│   │   │   ├── hooks/
│   │   │   │   └── useCanvasAI.js
│   │   │   └── utils/
│   │   │       ├── canvasExport.js
│   │   │       └── debounce.js
│   │   └── package.json
│   └── assets/
│       ├── logo.svg
│       └── icons/
├── inkbuddy.config.json      # User-editable config
└── plans/                    # Local project plans
```

## Core Features

### 1. Canvas Engine (Fabric.js)
- Freehand drawing with pressure-sensitive brush (if supported)
- Text tool (for equations and notes)
- Shape tools (rectangles, arrows, circles)
- Sticky-note / idea clouds
- Pan, zoom, infinite-feeling canvas
- Undo/redo stack
- Export canvas as PNG + JSON (sent to AI together)

### 2. AI Integration
- **Providers**: Claude, Codex, OpenAI-compatible generic API
- **Local AI**: Ollama (auto-detected at localhost:11434, or configurable)
- **Reasoning Levels**:
  - Quick: Fast model, low max tokens, minimal system prompt
  - Balanced: Default settings (Claude Sonnet / GPT-4o / equivalent)
  - Deep: Extended thinking, higher max tokens, more detailed system instructions
- **Auto AI Mode**: Toggle that triggers AI analysis on explicit user action (not continuous monitoring), or after a configurable stroke threshold
- AI sees: Screenshot of canvas + structured JSON of objects + user text query

### 3. Setup Wizard
- Runs on first launch if no config exists
- Asks for:
  - Default AI provider (Claude / Codex / Generic / Local Only)
  - API key (masked, stored in electron-store)
  - Base URL for generic API
  - Default reasoning level
  - Auto AI preference
- Stores in electron-store; also writes `inkbuddy.config.json` for transparency

### 4. Debug & Logging
- Debug folder at `~/.inkbuddy/logs/`
- Each request saves: timestamp, provider, model, canvas snapshot (PNG+JSON), prompt, response, duration
- Rotate/size-limited (keep last 50 by default)
- Toggle from settings

### 5. Local Config (`inkbuddy.config.json`)
- Merged with electron-store defaults
- Sane defaults: Generic provider, balanced reasoning, debug enabled
- Can be edited by hand while app is closed

### 6. Logo
- Custom SVG: Quill nib merged with neural-network node pattern
- Dark theme friendly, used in toolbar and setup screen

## Data Flow
1. User draws/writes on Fabric.js canvas
2. Clicks "Ask AI" or triggers Auto AI
3. Renderer captures canvas as PNG + JSON, bundles with user text
4. Request sent to local Express server (port 31415 by default)
5. Main process server adds API key, routes to provider (Claude/Codex/Generic/Ollama)
6. Response streamed back to renderer
7. Debug payload saved to logs folder
8. AI response rendered in sidebar panel

## Server API Endpoints
- `POST /api/chat` - Main AI chat with canvas context
- `GET /api/providers` - List available providers
- `GET /api/health` - Health check
- `POST /api/config` - Update config (requires auth from renderer)

## Key Implementation Constraints
- Startup time must be fast: pre-warm the Express server on Electron ready event
- No external bundled assets beyond startup (download fonts/icons lazily if needed)
- Keep renderer and main process communication minimal (use contextBridge + ipcRenderer)
- Store API keys only in main process memory and electron-store (not in web accessible storage)

## Rollout / Migration
1. Scaffold project, install deps
2. Build canvas component with core tools
3. Build Express proxy with one provider (Generic/OpenAI-compatible)
4. Add Claude + Codex providers
5. Add Ollama local AI support
6. Build Setup Wizard
7. Add Auto AI + reasoning levels
8. Add debug logging
9. Polish UI, add logo, test packaging

## Open Questions (mark out of scope)
- Collaborative/shared whiteboard features: Out of scope for v1 (single user local app)
- Cloud sync: Out of scope
- Plugin system: Out of scope
