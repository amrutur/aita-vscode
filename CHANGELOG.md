# Changelog

## 0.1.7

- The note above a project step says students may write the code with their own AI agent, as the course allows, and the tutor helps them plan, understand the code and judge their results.
- The student tutor appears when a lab is open in the window but isn't the active editor (after a window reload, say). Before, a student saw "You don't teach a course…" until they clicked into the notebook. That message now also says whether no notebook is open or the open one isn't a course lab.

## 0.1.6

- **The student tutor.** On a lab downloaded from Kriyadhya, the panel is the student's: the tutor for the question of the selected cell, with replies streamed; Submit; the grade with marks per part, feedback and regrade requests; and a line when the course repository has files to `git pull`. It reads the notebook as it is in the editor, unsaved changes included.
- Instructors who teach no course are told to open a lab notebook for the tutor.

## 0.1.5

- One assistant button, *Draft/Check with AI*, in place of *Draft/Check a question* and *Draft/Check the rubric*. You can name a question in the box ("Check the rubric of Q3") instead of selecting it.

## 0.1.4

- The assistant has two buttons, *Draft/Check a question* and *Draft/Check the rubric*. With an instruction they draft cells after the selected cell; with the box empty, or a question such as "is this clear?", they review the selected cell's question or its rubric. *Check rubric* and its list are gone.
- *Check lab*, *Preview as student* and *Upload…* are at the bottom of the panel, as the last steps.
- "Calling the tutor… (this can take a minute)" shows while the assistant works.
- When the tutor answers in words instead of cells, the answer is shown rather than the error "The assistant wrote no cells".

## 0.1.3

- Renamed Kriyadhya (formerly AI-TA) in the panel, the activity bar and the commands.
- On the Visual Studio Marketplace, from the publisher `kriyadhya` (extension `kriyadhya.aita`). If you installed 0.1.2 or earlier from a `.vsix` file, uninstall that copy first: it has the old id `aita.aita`.

## 0.1.2

- *Review the lab*: the assistant reviews the whole notebook, narrative included.
- *Check* shows how many tutor hints (`##Hint1`, `##Hint2`, …) each question has.
- The AI-TA owl: a round one-colour owl on the activity bar, and the colour icon on the Marketplace.

## 0.1.1

- The assistant comes first. The course sits at the top with Check, Preview as student and Upload…; the upload form opens only on Upload…, filled in, with a line saying what will happen, and *Upload now* replaces the dialog.

## 0.1.0

- The instructor panel in the side bar: Check, Preview as student, Upload, and the assistant with Insert.
- Sign-in in the browser; the token is kept in VS Code's secret storage.
