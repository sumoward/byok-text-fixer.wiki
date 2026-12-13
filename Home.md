# BYOK Text Fixer — Wiki

Welcome to the documentation Wiki for **BYOK Text Fixer**, a TypeScript Manifest V3 Chrome extension that fixes spelling, grammar, and punctuation **in place** in any text field with one hotkey (**Alt+Shift+F**)—using your own API key (OpenAI, Anthropic, Gemini, OpenAI-compatible endpoints) or a **local Ollama** model.

Part of Brian Ward's open learning lab at **[sumoward.github.io](https://sumoward.github.io)** — exploring multi-provider AI ergonomics directly in the browser with minimal permissions and zero middleman servers.

## Quick Navigation

- **[Setup and Build](Setup-and-Build)** — Building `dist/` with esbuild, loading unpacked, configuring Ollama/cloud providers, unit tests, and real-Chrome E2E tests
- **[Architecture](Architecture)** — On-demand content script injection, word-diff rich-text replacement, provider clients, and Mermaid diagram
- **[Usage and FAQ](Usage-and-FAQ)** — Modes & hotkeys, rich-text Undo behavior, Ollama CORS (`OLLAMA_ORIGINS`), permissions, and known limits

- **[AI & Agent Lessons Learned](AI-Lessons-Learned)** — Preserving rich-text formatting with word diffs, MV3 on-demand injection, and real-Chrome E2E tests

## What Was Explored Here

- Unifying **OpenAI, Anthropic, Google Gemini, OpenAI-compatible servers (LM Studio / Groq / OpenRouter / vLLM), and local Ollama** behind a clean BYOK Chrome service worker
- Injecting scripts strictly **on demand** (`activeTab` + `scripting`) with optional per-provider host permissions—no background page observers or overlays
- Preserving formatting (bold, links, mentions) in `contenteditable` editors via word-level diffing (`src/shared/diff.ts`) and `execCommand('insertText')`