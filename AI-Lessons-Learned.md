# AI & Agent Lessons Learned (BYOK Text Fixer)

This page records what we learned about working with AI and autonomous coding agents while building **BYOK Text Fixer** (`sumoward/byok-text-fixer`).

## How AI & Agents Interacted with Chrome MV3 & Rich-Text Editors

- **Word-level diffing (`src/shared/diff.ts`) solves `contenteditable` destruction:** Naively replacing `innerText` wipes bolding, links, and mentions in Gmail, Slack, or Notion. Computing minimal word diffs and applying edits via `execCommand('insertText')` preserved formatting and native Undo — and the diff algorithm itself was 100% unit-testable.
- **On-demand injection (`activeTab` + `scripting`) simplifies permissions:** Injecting only when the user presses `Alt+Shift+F` avoided persistent background content scripts, reduced site conflicts, and kept Chrome Web Store permission justifications clean.
- **Multi-provider BYOK needs uniform error handling:** Unifying OpenAI, Anthropic, Gemini, OpenAI-compatible servers, and local Ollama (including `OLLAMA_ORIGINS` CORS quirks) behind a single service-worker interface made provider switching predictable.

## Verification Boundaries

- **Unit tests + real-Chrome E2E:** Pure diffing and provider payload builders run fast in unit tests, while real `contenteditable` cursor restoration and MV3 hotkey dispatch benefited hugely from automated real-Chrome E2E tests.

## Practical Takeaways

- **Test rich-text edits in a real browser:** `jsdom` does not faithfully emulate `Selection`, `Range`, or `execCommand('insertText')` behavior.
- **Document local-LLM CORS setup upfront:** Surfacing `OLLAMA_ORIGINS` directly in docs and error messages saves users and agents from mysterious `403` failures.
- **Prefer `activeTab` over broad `<all_urls>` host permissions:** Tighter permissions mean fewer security surprises and cleaner extension reviews.
