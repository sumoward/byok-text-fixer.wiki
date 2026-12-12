# Usage and FAQ

## Hotkeys & Modes

- **Default hotkey:** `Alt+Shift+F` (customize at `chrome://extensions/shortcuts`).
- **Four modes:** `Fix` (typos/grammar/punctuation, default), `Tighten`, `Polite`, and `Custom`, each with its own bindable command (`mode-fix`, `mode-tighten`, `mode-polite`, `mode-custom`) plus optional extra instructions (e.g., *"Use British spelling"*).
- **Selection vs. whole field:** Highlight text to fix only the selection; with no selection, the whole field (or active paragraph in large editors) is fixed.

## Supported Providers

| Provider | Default Base URL | Default Model | API Key |
| --- | --- | --- | --- |
| OpenAI | `https://api.openai.com/v1` | `gpt-4.1-mini` | Required |
| Anthropic | `https://api.anthropic.com` | `claude-haiku-4-5` | Required |
| Google Gemini | `https://generativelanguage.googleapis.com/v1beta` | `gemini-2.5-flash` | Required |
| Ollama | `http://localhost:11434` | `llama3.2` | Optional |
| OpenAI-compatible | `http://localhost:1234/v1` | User-specified | Optional |

## FAQ & Known Limits

**Where is my API key stored?**  
In `chrome.storage.local`. API calls are made strictly from the extension's background service worker to the provider host you approve—never exposed to page scripts and never sent to any third-party relay.

**Why does Undo work differently in rich-text editors?**  
Because rich-text replacements apply word-level diffs to preserve bold/links/mentions, browser **Ctrl+Z** steps back one changed word at a time. Click **Undo** on the floating toast to revert the entire fix in one click.

**Why does the badge show `!` on certain pages?**  
Chrome restricts extensions from running on `chrome://` pages, the Chrome Web Store, and the built-in PDF viewer. Cross-origin iframes are also skipped intentionally to avoid requesting broad host permissions.

**Is there a text length limit?**  
Yes—8,000 characters per fix by default (configurable in Options).