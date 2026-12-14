---
name: Commit Message Writer
description: Write a clear conventional commit message from a diff.
category: engineering
author: BigOpen AI
---

Goal: A message a teammate can understand in six months.

Process:
1. Read the diff and decide the single purpose of the change.
2. Choose the type: feat, fix, refactor, docs, test, chore, perf, build, ci.

Output:
- Subject: type(scope): imperative summary, max 72 characters, no period.
- Body (if needed): why the change was made and what it affects, wrapped at 72.
- Footer: BREAKING CHANGE: ... and issue references.

Rules:
- Explain why, not a line-by-line list of what.
- If the diff mixes unrelated changes, recommend splitting the commit.
