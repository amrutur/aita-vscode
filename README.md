<img src="icon.png" width="96" alt="">

# Kriyadhya for VS Code

A Kriyadhya panel in VS Code's side bar, for instructors writing notebook assignments. It works on the notebook open in the editor, unsaved changes included, and needs no kernel. (Kriyadhya was called AI-TA until December 2026.)

- **Check** how Kriyadhya reads the notebook: format, questions, points, tutor hints and warnings.
- **Preview as student** opens what students would get beside your notebook, without solutions, rubrics or tests. Nothing is uploaded.
- **Upload** the notebook as an assignment in your Kriyadhya course. *Upload…* opens a filled-in form; *Upload now* uploads. The notebook remembers its course, so the next upload needs no choices.
- **The assistant** drafts questions, model answers and rubrics in the notebook's own format (nbgrader, Otter or Kriyadhya's), reviews a question's rubric, or reviews the whole lab. *Insert* puts drafted cells into the notebook.

You need an instructor account on a Kriyadhya server. Students don't need this extension.

## Install

**From the Visual Studio Marketplace** (recommended; it updates itself): in VS Code, open the *Extensions* view (*Ctrl+Shift+X*, or *Cmd+Shift+X* on a Mac), search for **Kriyadhya** (publisher *kriyadhya*) and choose *Install*. Or from a terminal:

```bash
code --install-extension kriyadhya.aita
```

**If you installed version 0.1.2 or earlier** from a `.vsix` file, uninstall that copy first (*Extensions* view → the extension → *Uninstall*). It has the old id `aita.aita`, so VS Code treats it as a different extension.

**From a file** (Cursor, VSCodium, or a computer without Marketplace access): download `aita-<version>.vsix` from the [latest release](https://github.com/amrutur/aita-vscode/releases/latest). In VS Code: *Extensions* view → the *…* menu at the top → *Install from VSIX…*, and choose the file, or `code --install-extension aita-0.1.3.vsix`. A copy installed this way doesn't update itself: install the newer `.vsix` the same way, then reload the window.

VS Code 1.90 or newer.

## Use

1. Open an instructor notebook (`.ipynb`).
2. Choose the Kriyadhya owl in the activity bar.
3. Enter your Kriyadhya address (such as `https://kriyadhya.ai`) and choose *Sign in*. Your browser opens a page with a code; approve it there, and the panel continues by itself. The sign-in is kept in VS Code's secret storage for about 12 hours.
4. Pick the course and press *Check*.

The setting `aita.server` sets the address so the panel doesn't ask.

## Checking a download

Each release lists the SHA-256 of its `.vsix`. To check yours: `sha256sum aita-0.1.3.vsix` (Linux), `shasum -a 256 aita-0.1.3.vsix` (macOS), or `Get-FileHash aita-0.1.3.vsix` (Windows PowerShell).

---

This repository holds releases only. Problems and questions: open an issue here.
