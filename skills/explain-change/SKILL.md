---
name: explain-change
description: Explain what changed in my project since the last save point, in plain words, before I approve or save it.
argument-hint: "(optional) a file or feature to focus on"
disable-model-invocation: true
---

Explain the changes in this project since the last commit (focus on $ARGUMENTS if given).
I am not a programmer: explain it in plain words.

For each meaningful change:
- **What changed**, in one plain sentence, with the file name.
- **What I will notice** when I use the app (a new button, a different list, nothing visible).
- **Why it was done this way**, and one other way you considered.
- **What could be affected** elsewhere in the app.

Then:
- How I can check this change myself by using the app, in one or two steps.
- If the project has automated tests, whether they pass right now. If it has none, say so.
- Anything you are unsure about.
- Whether anything touched my data file or added a new package. Say so clearly.

Use a small example with real-looking values for anything not obvious
("you add Sample A, 03 Mar to 05 Mar, so it shows in the waiting list").
Skip spacing and formatting changes. End with a **Summary** of 2 to 3 short sentences:
what changed, whether it works, and whether it is safe to save.
