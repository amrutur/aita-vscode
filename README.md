<img src="icon.png" width="96" alt="">

# Kriyadhya for VS Code

A Kriyadhya panel in VS Code's side bar, for students doing notebook assignments and instructors writing them. It works on the notebook open in the editor, unsaved changes included, and needs no kernel. (Kriyadhya was called AI-TA until December 2026.)

**For students,** on a lab downloaded from Kriyadhya (or from your course repository):

- **The tutor** for the question of the cell you select. It sees your answer as it is in the editor and gives hints, not answers.
- **Submit**, then your grade, the marks for each part and the feedback once released, and regrade requests.
- A line when your course repository has new files to `git pull`.

**For instructors,** on your own notebook:

- **Check lab** shows how Kriyadhya reads the notebook: format, questions, points, tutor hints and warnings.
- **Preview as student** opens what students would get beside your notebook, without solutions, rubrics or tests. Nothing is uploaded.
- **Upload** the notebook as an assignment in your Kriyadhya course. *Upload…* opens a filled-in form; *Upload now* uploads. The notebook remembers its course, so the next upload needs no choices.
- **The assistant** drafts questions, model answers and rubrics in the notebook's own format (nbgrader, Otter or Kriyadhya's), checks a question and its rubric (*Draft/Check with AI*), or reviews the whole lab. *Insert* puts drafted cells into the notebook.

You need an account on a Kriyadhya server, as a student or instructor of a course there.

## Install

**From the Visual Studio Marketplace** (recommended; it updates itself): in VS Code, open the *Extensions* view (*Ctrl+Shift+X*, or *Cmd+Shift+X* on a Mac), search for **Kriyadhya** (publisher *kriyadhya*) and choose *Install*. Or from a terminal:

```bash
code --install-extension kriyadhya.aita
```

**If you installed version 0.1.2 or earlier** from a `.vsix` file, uninstall that copy first (*Extensions* view → the extension → *Uninstall*), then reload the window (*Developer: Reload Window*). It has the old id `aita.aita`, so VS Code treats it as a different extension, and while it is loaded the Kriyadhya icon doesn't appear.

**From a file** (Cursor, VSCodium, or a computer without Marketplace access): download `aita-<version>.vsix` from the [latest release](https://github.com/amrutur/aita-vscode/releases/latest). In VS Code: *Extensions* view → the *…* menu at the top → *Install from VSIX…*, and choose the file, or `code --install-extension aita-0.1.7.vsix`. A copy installed this way doesn't update itself: install the newer `.vsix` the same way, then reload the window.

VS Code 1.90 or newer.

## Use

1. Open a notebook (`.ipynb`): a lab to work on it, or your own notebook to write an assignment.
2. Choose the Kriyadhya owl in the activity bar.
3. Choose *Sign in* (instructors enter the Kriyadhya address, such as `https://kriyadhya.ai`, first; a lab knows it). Your browser opens a page with a code; approve it there, and the panel continues by itself. The sign-in is kept in VS Code's secret storage for about 12 hours.
4. Students: ask the tutor, then *Submit*. Instructors: pick the course and press *Check lab*.

The setting `aita.server` sets the address so the panel doesn't ask.

## Checking a download

Each release lists the SHA-256 of its `.vsix`. To check yours: `sha256sum aita-0.1.7.vsix` (Linux), `shasum -a 256 aita-0.1.7.vsix` (macOS), or `Get-FileHash aita-0.1.7.vsix` (Windows PowerShell).

---

This repository holds releases only. Problems and questions: open an issue here.
