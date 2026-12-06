---
name: start-feature
description: Before building anything new, ask me a few plain questions one at a time until we agree on exactly what to build, then write a short plan. Builds nothing.
argument-hint: "What you want to add or change, in your own words"
disable-model-invocation: true
---

I want to add or change: $ARGUMENTS

I am not a programmer. Before you build anything, help me decide exactly what I want.

1. Read CLAUDE.md and look at the project so you know what already exists.
2. Ask me **one question at a time** (at most 5 in total). For each question:
   - use plain words, no jargon (if you must use a technical word, explain it);
   - give a small example with real-looking values;
   - say which answer you recommend and why, in one sentence.
3. If a fact can be found by looking at the project, look it up instead of asking me.
4. If what I asked for is too big for one feature, say so and suggest a smaller first step.
5. When we agree, write a short plan:
   - **What it does:** 1 to 2 sentences.
   - **Done when:** 2 to 4 checks I can try myself ("I type X, press Save, I see Y").
   - **Steps:** a short numbered list.
   - **Not included:** what we are leaving for later.

Do not change any files. Wait for me to say "go".
