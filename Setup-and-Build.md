# Setup and Build

## Build & Load Unpacked

Requires **Node.js** (CI uses Node 24) and **Chrome 116+**.

```sh
npm ci
npm run build   # bundles extension into dist/ via esbuild
```

1. Open `chrome://extensions` and enable **Developer mode**.
2. Click **Load unpacked** and select the generated `dist/` folder.
3. Configure your provider, model, and API key (if required) on the Options page, click **Save** (granting the optional host permission for only your chosen provider), and click **Test connection**.

## Local Ollama Setup

Ollama blocks browser-extension origins by default. Start Ollama with `OLLAMA_ORIGINS` allowed:

```sh
OLLAMA_ORIGINS="chrome-extension://*" ollama serve
```

On macOS desktop installs:
```sh
launchctl setenv OLLAMA_ORIGINS "chrome-extension://*"
```
Then restart Ollama.

## Development & Test Commands

```sh
npm run typecheck   # tsc --noEmit (strict TypeScript)
npm test            # Vitest unit tests (jsdom)
npm run build       # esbuild -> dist/
npm run watch       # rebuild on file changes
npm run check       # typecheck + test + build
```

### Real-Chrome End-to-End Test

`e2e/run.mjs` launches headed Chrome with `dist/`, connects to a mock OpenAI-compatible server, triggers real **Alt+Shift+F** keystrokes via `xdotool`, and verifies `<input>`, `<textarea>`, `contenteditable`, selection fixes, Ctrl+Z, toast Undo, and formatting preservation. Requires an X display, `xdotool`, and Chromium / Chrome for Testing:

```sh
CHROME_PATH=/path/to/chrome-for-testing npm run e2e
```

## Continuous Integration

`.github/workflows/ci.yml` (**CI**) runs on pushes to `master` and pull requests on `ubuntu-latest` (Node 24):
- `npm ci` → `npm run typecheck` → `npm test` → `npm run build`
- Uploads `dist/` as the `byok-text-fixer-dist` artifact