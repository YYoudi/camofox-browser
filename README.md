# CamoFox Browser Server — File Upload Fork

> Fork of [redf0x1/camofox-browser](https://github.com/redf0x1/camofox-browser) with **file upload support** for AI agents.

## Why This Fork?

The original CamoFox Browser Server has no mechanism to upload files to web pages. When an AI agent (like Hermes, Claude, etc.) needs to fill an `<input type="file">` or click an upload button, it's stuck — the native OS file picker dialog is outside the browser DOM and unreachable from automation.

This fork adds a `POST /tabs/:tabId/upload` endpoint that uses Playwright's `setInputFiles()` and `expectFileChooser()` APIs to bypass the OS file picker entirely. The native dialog **never opens**.

### The Problem

```
Agent controls page DOM → ✅
Agent triggers <input type="file"> click → OS file picker opens
Agent controls OS file picker → ❌ (out of scope)
```

### The Solution

Playwright intercepts the file chooser event before it reaches the OS:

```text
Agent → POST /tabs/:tabId/upload → Playwright setInputFiles()
                                          ↕
                                   OS file picker NEVER opens
```

## What Changed

### Server-side (this repo)

| File | Change |
|------|--------|
| `src/services/tab.ts` | Added `uploadFilesTab()` — handles `<input type="file">` (direct) and upload buttons (filechooser interception) |
| `src/routes/core.ts` | Added `POST /tabs/:tabId/upload` endpoint |
| `src/routes/openclaw.ts` | Added `upload` action kind to `POST /act` |

### Client-side (Hermes agent)

The Hermes agent (`tools/browser_camofox.py`) already had a `camofox_upload()` function calling this endpoint — it just needed the server to implement it. Additional changes in Hermes:

- `tools/browser_tool.py` — Added `browser_upload` tool schema + function + registry
- `toolsets.py` — Added `browser_upload` to all browser toolsets

## New Endpoint

### `POST /tabs/:tabId/upload`

Upload files to a file input element on the page.

**Parameters:**

| Param | Type | Required | Description |
|-------|------|----------|-------------|
| `userId` | string | yes | User/session ID |
| `ref` | string | no* | Element ref from snapshot (e.g. `e3`) |
| `selector` | string | no* | CSS selector (default: `input[type='file']`) |
| `filePath` | string | no** | Absolute path to a single file |
| `filePaths` | string[] | no** | Absolute paths to multiple files |
| `fileData` | string | no** | Base64-encoded file content (for remote servers) |
| `fileName` | string | no | Filename when using `fileData` |

*One of `ref` or `selector` is required.
**One of `filePath`, `filePaths`, or `fileData`+`fileName` is required.

**Example:**

```bash
# Upload by ref (recommended — get ref from snapshot first)
curl -X POST "http://localhost:9377/tabs/<tabId>/upload" \
  -H 'Content-Type: application/json' \
  -d '{"userId":"agent1","ref":"e2","filePath":"/tmp/document.pdf"}'

# Upload by selector
curl -X POST "http://localhost:9377/tabs/<tabId>/upload" \
  -H 'Content-Type: application/json' \
  -d '{"userId":"agent1","selector":"#file-upload","filePath":"/tmp/report.pdf"}'

# Upload multiple files
curl -X POST "http://localhost:9377/tabs/<tabId>/upload" \
  -H 'Content-Type: application/json' \
  -d '{"userId":"agent1","ref":"e3","filePaths":["/tmp/a.pdf","/tmp/b.pdf"]}'

# Upload via base64 (for remote servers where filesystem isn't shared)
curl -X POST "http://localhost:9377/tabs/<tabId>/upload" \
  -H 'Content-Type: application/json' \
  -d '{"userId":"agent1","ref":"e2","fileData":"SGVsbG8gV29ybGQ=","fileName":"hello.txt"}'
```

**How it works:**

1. If the target element is `<input type="file">` → uses `locator.setInputFiles()` directly (no click needed)
2. If the target is a button/trigger → intercepts the `filechooser` event via `page.waitForEvent('filechooser')`, then `fileChooser.setFiles()` — the OS dialog never opens

### OpenClaw `upload` action

The `POST /act` endpoint now accepts `kind: "upload"`:

```json
{
  "kind": "upload",
  "targetId": "tab-uuid",
  "userId": "agent1",
  "ref": "e2",
  "filePath": "/tmp/document.pdf"
}
```

## Testing

Verified end-to-end on `https://the-internet.herokuapp.com/upload`:

```text
1. POST /tabs → create tab on upload page
2. GET  /tabs/:id/snapshot → identifies "Choose File" button as [e2]
3. POST /tabs/:id/upload {ref: "e2", filePath: "/tmp/test.txt"} → {"ok": true, "filesCount": 1}
4. POST /tabs/:id/click {ref: "e3"} → click "Upload" button
5. GET  /tabs/:id/snapshot → page shows "File Uploaded!" with filename
```

Also tested via Hermes agent CLI:

```bash
hermes chat -q "Ouvre https://the-internet.herokuapp.com/upload, cree un fichier /tmp/test.txt, upload-le via browser_upload, clique Upload" --yolo
# → Upload successful, page confirms "File Uploaded!"
```

## Upstream

This fork is based on [redf0x1/camofox-browser](https://github.com/redf0x1/camofox-browser) v2.2.1. All original features and documentation remain intact — see the original README below.

---

# Original README

# CamoFox Browser Server

> Anti-detection browser server for AI agents — TypeScript REST API wrapping the [Camoufox](https://github.com/daijro/camoufox) stealth browser engine

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![TypeScript](https://img.shields.io/badge/TypeScript-strict-blue)](tsconfig.json)
[![Node](https://img.shields.io/badge/Node-20%2B-green)](package.json)
[![npm](https://img.shields.io/npm/v/camofox-browser)](https://www.npmjs.com/package/camofox-browser)
