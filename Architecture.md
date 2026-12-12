# Architecture

BYOK Text Fixer keeps API keys and network calls strictly inside the Manifest V3 service worker, injecting the content script into the active tab only when the user invokes a fix.

## Request & Replacement Flow

```mermaid
flowchart TD
    KEY["User presses Alt+Shift+F (or Popup button)"] --> BG["src/background/index.ts (MV3 Service Worker)"]
    BG -->|On-demand chrome.scripting| CONTENT["src/content/ (target.ts -> textmap.ts -> controller.ts)"]
    CONTENT -->|Selected text or field/paragraph| BG
    BG --> FIX["src/background/fix.ts + src/shared/prompts.ts"]
    FIX --> PROV["src/shared/providers.ts (OpenAI / Anthropic / Gemini / Ollama / OpenAI-Compatible)"]
    PROV -->|Cleaned output via parse.ts| BG
    BG -->|Word-level diff via diff.ts| CONTENT
    CONTENT -->|execCommand insertText + Undo Toast| PAGE["Focused Input / Textarea / Contenteditable"]
```

## Directory Layout

| Path | Responsibility |
| --- | --- |
| `src/background/index.ts`, `fix.ts` | MV3 service worker: keyboard command routing, on-demand content script injection, provider requests (keys never exposed to web pages) |
| `src/content/target.ts`, `textmap.ts`, `replace.ts`, `controller.ts`, `toast.ts` | Active-field detection (including open shadow roots and same-origin iframes), rich-text mapping, word-level replacement, native Undo support, and one-click Undo toast |
| `src/shared/providers.ts`, `prompts.ts`, `parse.ts`, `diff.ts`, `settings.ts`, `types.ts` | Provider API clients, mode prompts (`Fix`, `Tighten`, `Polite`, `Custom`), response cleanup, word-level diffing, and `chrome.storage.local` schema |
| `src/options/`, `src/popup/` | Provider/model/key setup UI (`Fetch models`, `Test connection`) and quick mode switcher popup |
| `static/` | `manifest.json` (MV3), SVG/PNG icons, shared `ui.css` |
| `scripts/build.mjs`, `icons.mjs` | `esbuild` bundler and icon build script |
| `test/` | 10 Vitest suites (`controller`, `diff`, `fix`, `parse`, `prompts`, `providers`, `replace`, `settings`, `target`, `textmap`) |
| `e2e/run.mjs` | Headed Playwright + `xdotool` real-shortcut integration suite |