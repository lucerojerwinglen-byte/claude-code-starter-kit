# Starter kit: Claude Code, vibe coding week

A small set of shortcuts ("skills") and notes that make Claude Code safer and easier to use.
You run a skill by typing `/` and its name in the Claude panel, for example `/start-feature`.

## Install (one step)

1. Open a project folder in VS Code and open the Claude panel.
2. Paste this sentence and press Enter:

> Install the starter kit from https://github.com/lucerojerwinglen-byte/claude-code-starter-kit : read its INSTALL.md and follow it. Tell me in plain words what you install.

3. Approve each step after reading the question. Close and reopen the Claude panel.
4. Type `/`. You should see the skills below.

## What is inside

| Skill | Type this | Use it when |
|---|---|---|
| grill-me | `/grill-me my idea is...` | You have an idea. Claude interviews you, one question at a time, until it is clear |
| grill-with-docs | `/grill-with-docs` | Same, and it also writes down the words and decisions as you go |
| start-feature | `/start-feature add a search box` | Before building anything. Claude asks a few questions, then writes a plan. Builds nothing until you say "go" |
| explain-change | `/explain-change` | Before you approve or save. Claude explains what changed in plain words |
| save-progress | `/save-progress` | At the end of each session. Saves a checkpoint and sends a copy to GitHub |
| frontend-design | "use frontend-design to build the list page" | Building or restyling a screen so it looks clean |
| impeccable | `/impeccable critique` or `/impeccable polish` | Reviewing a finished screen and fixing what looks off |
| emil-design-eng | "use emil-design-eng to polish this form" | Small finishing touches on buttons and forms |

Also here:

- `how-i-work.md`: the four-move habit (grill, plan, build and check, save). Read it first.
- `CLAUDE.md-template.md`: your project's house rules. Claude copies it in during install.
- `level-2-workflow.md`: how experienced builders work. For later, not this week.
- `INSTALL.md`: the instructions Claude follows. You do not need to read it.

## Who wrote what

The first three skills, the notes and the template come with this kit. The others are written by
other people and shared openly. They are installed from their own sources, so you get updates
and the authors get credit. Check each source's licence if you plan to share your work.

| Skill | Author | Source |
|---|---|---|
| grill-me, grill-with-docs (with grilling, domain-modeling) | Matt Pocock | https://github.com/mattpocock/skills |
| frontend-design | Anthropic | https://github.com/anthropics/skills |
| impeccable | Paul Bakaus | https://github.com/pbakaus/impeccable |
| emil-design-eng | Emil Kowalski | https://github.com/emilkowalski/skill |

## Tips

- Use **one design skill at a time**. Two at once can give mixed advice.
- If a skill does not appear when you type `/`, close and reopen the Claude panel.
- Skills are instructions, not magic: you still read and approve every change.
- Fake data only, all week.
