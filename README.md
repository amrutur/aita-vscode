<img src="icon.png" width="96" alt="">

# AI-TA for VS Code

An AI-TA panel in VS Code's side bar, for instructors writing notebook assignments. It works on the notebook open in the editor, unsaved changes included, and needs no kernel.

- **Check** how AI-TA reads the notebook: format, questions, points, tutor hints and warnings.
- **Preview as student** opens what students would get beside your notebook, without solutions, rubrics or tests. Nothing is uploaded.
- **Upload** the notebook as an assignment in your AI-TA course. *Upload…* opens a filled-in form; *Upload now* uploads. The notebook remembers its course, so the next upload needs no choices.
- **The assistant** drafts questions, model answers and rubrics in the notebook's own format (nbgrader, Otter or AI-TA's), reviews a question's rubric, or reviews the whole lab. *Insert* puts drafted cells into the notebook.

You need an instructor account on an AI-TA server. Students don't need this extension.

## Install

1. Download `aita-<version>.vsix` from the [latest release](https://github.com/amrutur/aita-vscode/releases/latest).
2. In VS Code: *Extensions* view → the *…* menu at the top → *Install from VSIX…*, and choose the file. Or from a terminal:
   ```bash
   code --install-extension aita-0.1.2.vsix
   ```

VS Code 1.90 or newer. The extension doesn't update itself: to update, install the newer `.vsix` the same way, then reload the window.

## Use

1. Open an instructor notebook (`.ipynb`).
2. Choose the AI-TA owl in the activity bar.
3. Enter your AI-TA address and choose *Sign in*. Your browser opens a page with a code; approve it there, and the panel continues by itself. The sign-in is kept in VS Code's secret storage for about 12 hours.
4. Pick the course and press *Check*.

The setting `aita.server` sets the address so the panel doesn't ask.

## Checking a download

Each release lists the SHA-256 of its `.vsix`. To check yours: `sha256sum aita-0.1.2.vsix` (Linux), `shasum -a 256 aita-0.1.2.vsix` (macOS), or `Get-FileHash aita-0.1.2.vsix` (Windows PowerShell).

---

This repository holds releases only. Problems and questions: open an issue here.
