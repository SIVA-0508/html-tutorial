## Purpose
This repo is minimal: a single static HTML page. These instructions orient AI coding agents to be immediately useful when making small site changes, adding assets, or scaffolding a simple front-end.

## Big picture
- Single-page static site: entry file is `new.html` at the repo root.
- No build system, no package manifests, no tests detected.
- Preferred workflow is lightweight edits and simple PRs (no bundler nor CI presumption).

## Key files & places to edit
- `new.html` — main and only discovered source file. Add content, inline styles, or link assets from an `assets/` directory.

## How to run / validate locally
- Open `new.html` directly in a browser for quick checks.
- For a simple local server (recommended for relative paths), run:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000/new.html
```

## Project-specific conventions (discoverable)
- Keep markup simple and self-contained: prefer inline `<style>` or `assets/` files rather than introducing a build tool.
- If adding JS or CSS, create an `assets/` folder at repo root and reference by relative path from `new.html`.
- Use clear, small commits. Branch names: `feature/<short-desc>` or `fix/<short-desc>`.

## Change guidance for AI agents
- Make minimal, focused edits to `new.html`. When larger work is needed (multiple files), create an `assets/` subfolder and update `new.html` to reference it.
- Do not add heavy toolchain (webpack, node_modules) without explicit maintainer approval.
- Include a short PR description and a one-line summary in the first commit message (imperative tense).

## Examples
- To add a stylesheet, create `assets/style.css` and add `<link rel="stylesheet" href="assets/style.css">` inside `<head>` of `new.html`.
- To serve images, put them in `assets/images/` and reference `assets/images/<name>` in `new.html`.

## When unclear
- If you need to introduce a build system, tests, or CI, open an issue and wait for maintainer confirmation before significant changes.

---
Please review these notes and tell me if you'd like more detail (e.g., preferred HTML style, commit templates, or PR checklist).
