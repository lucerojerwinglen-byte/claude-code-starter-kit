# Level 2: how an experienced builder works with Claude Code

Read this after your first month, once the daily loop (describe, approve, run, test, save)
feels natural. Nothing here is needed for your first system.

## 1. Work in small, named pieces ("tickets")

A **ticket** is one small change with a clear finish line, written down before any building.

> Ticket 4: Search items by name. Done when: I type "glo" and only Gloves shows.

One ticket at a time. Finish it, prove it works, save it, then start the next.
`/start-feature` is the beginner version of writing a ticket.

## 2. Tests first

Before Claude builds, it writes a test for the ticket's finish line and shows it **failing**.
Then it builds until the test passes. A test that was never red might not be checking anything.

Never let Claude weaken or delete a test to make it pass. If a test seems wrong, ask why first.

## 3. Branches and pull requests

- A **branch** is a separate copy of your project's history where you try a change without
  touching the working version (called `main`).
- A **pull request** (PR) is a page on GitHub showing everything the branch changed, so you
  can review it before it joins `main`.
- The habit: one branch per ticket or group of tickets; review the PR; then merge.
  Never push straight to `main`.

## 4. A team of helpers

Claude Code can hand parts of a job to **subagents**: helpers with one job each and their own
instructions. A setup that works well for experienced builders:

| Helper | Job |
|---|---|
| Lead (the main session) | Plans the work, hands out jobs, checks every result, the only one who talks to you |
| Designer | Builds a clickable preview before anything is built |
| Test-writer | Writes the failing tests first |
| Builder | Writes the code that makes the tests pass |
| Reviewer | A second pair of eyes that didn't write the code; checks tests and code, plus security for logins, personal data or payments |
| Explainer | Writes the plain-words summary you read at the end |

You are asked twice per batch of work: once to approve the plan, once to approve the result.
See the Claude Code docs on subagents: https://code.claude.com/docs/en/sub-agents

## 5. Safety nets that don't rely on memory

- **Permission rules** in Claude Code's settings can block risky commands outright
  (for example, pushing to `main`), whatever anyone types.
- **Automatic tests on GitHub** (called CI) run the tests on every pull request.
- **Saved notes:** decisions and lessons go into files in the project (like CLAUDE.md), so the
  next session starts knowing them.

## 6. Other skills worth trying later

All free and open source. Install from the source, as in the README.

| Skill | Author | What it does |
|---|---|---|
| grilling / grill-me | Matt Pocock (github.com/mattpocock/skills) | Claude interviews you about a plan, one question at a time, until it's clear |
| tdd | Matt Pocock | Test-first building, step by step |
| diagnosing-bugs | Matt Pocock | A careful loop for hard bugs |
| code-review | Matt Pocock | Reviews a set of changes before you merge them |

## When to bring in a developer

Before you add logins for other people, put the system online, handle money, or store other
people's personal data. Claude can help build these, but the security choices need someone
who can judge them.
