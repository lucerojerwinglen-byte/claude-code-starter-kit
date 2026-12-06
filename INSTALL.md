# INSTALL: instructions for Claude

You are Claude Code. The person who gave you this file is not a programmer. Install this
starter kit for them, step by step, in plain words. Ask permission as normal; never skip it.

## What to do

1. **Get this kit.** If you were given a GitHub link, run `git clone --depth 1 <link>` into a
   temporary folder (if git is missing, download the repo's ZIP instead) and work from there.
   Otherwise the folder containing this file is the kit; unzip it first if it is a `.zip`.
   Tell the person where it is. Delete the temporary folder at the end.
2. **Install the three plain-words skills** from the `skills/` folder into the person's
   user-level skills folder, so they work in every project:
   - Windows: `%USERPROFILE%\.claude\skills\`
   - Mac/Linux: `~/.claude/skills/`
   Copy each folder (`start-feature`, `explain-change`, `save-progress`) whole.
   If a skill with the same name already exists, do not overwrite it: ask first.
3. **Install the skills written by other people** from their own sources (see the table).
   Try `npx skills add <repo>` first. If Node.js is not installed or that fails, use
   `git clone --depth 1 <repo url>` into a temporary folder and copy the skill folders named
   below into the same user-level skills folder, then delete the temporary folder.
   Do not edit these skills.

   | Skill(s) | Source | Why |
   |---|---|---|
   | `grill-me`, `grill-with-docs`, plus the two they use: `grilling` and `domain-modeling` | https://github.com/mattpocock/skills (Matt Pocock) | Claude interviews you about your idea, one question at a time |
   | `frontend-design` | https://github.com/anthropics/skills (Anthropic) | Cleaner, more intentional screens |
   | `impeccable` | https://github.com/pbakaus/impeccable (Paul Bakaus) | Critique and polish a finished screen |
   | `emil-design-eng` | https://github.com/emilkowalski/skill (Emil Kowalski) | Small finishing touches on forms and buttons |

   If a source has changed its layout and you cannot find a skill, say so plainly and move on.
   Do not guess at a different source.
4. **Copy `CLAUDE.md-template.md`** into the person's current project folder as `CLAUDE.md`,
   but only if the project has no `CLAUDE.md` yet. If it has one, show the person the
   template and ask what to do.
5. **Tell the person to close and reopen the Claude panel**, then type `/` and look for:
   `start-feature`, `explain-change`, `save-progress`, `grill-me`, `grill-with-docs`,
   `frontend-design`, `impeccable`, `emil-design-eng`.
6. **Report in plain words**: a short list of what was installed, what was skipped and why,
   and the one thing they should do next ("read how-i-work.md").

## Rules

- Never delete or change anything outside the skills folder and the project's `CLAUDE.md`.
- Never run a command you have not first told the person about.
- Fake data only. Do not read or upload any real work files.
