# How I work with Claude Code (the short version)

This is the habit behind everything in this kit. Four moves, always in this order.

| Move | What you do | Skill that helps |
|---|---|---|
| 1. Grill | Let Claude interview you about your idea, one question at a time, until it is clear | `/grill-me` |
| 2. Plan | Turn the answers into a short plan with "done when" checks. Nothing is built yet | `/start-feature` |
| 3. Build and check | Say "go". Approve each change after reading the question. Then **use the app** and tick your checks | plan mode, your checklist |
| 4. Save | Understand what changed, then save a checkpoint and send a copy to GitHub | `/explain-change`, `/save-progress` |

## Why this order

- **Grilling first** is cheap. Fixing a wrong idea after it is built is not.
- **A plan with checks** means you know what "done" looks like before Claude starts.
- **One small piece at a time.** A small working step beats a big broken one.
- **You check by using the app.** If a check fails, say what you saw, in plain words.
- **Saving often** gives you something to go back to when a change goes wrong.

## Three rules that never change

1. You approve every change. Read the question before you click Yes.
2. Fake data only, until your company says otherwise.
3. If you are unsure, say so and ask Claude to explain. Asking is the skill.

## When you want to polish how it looks

Use **one** design skill at a time: `frontend-design` to build or restyle a screen,
`impeccable` to critique and fix what looks off, `emil-design-eng` for small touches
on buttons and forms. Two at once can give mixed advice.

## Later, when this feels natural

`level-2-workflow.md` shows how experienced builders go further: tickets, tests first,
branches and helper agents. You do not need it this week.
