---
name: build
description: Simple SDLC step 2. Implement the tasks in an issue's simple-sdlc plan file, with tests. Use when given an issue number whose plan is ready.
argument-hint: <issue-number>
---

# Build

Implement the plan for issue `$ARGUMENTS`. Follow [../_shared/common.md](../_shared/common.md).

## Steps

1. Find the plan file. If there is none, or it is `waiting`, tell the user to run `/simple-sdlc:plan <issue#>`.
2. Do the unticked tasks in order. For each: write the code and the tests it names, following the conventions, run the relevant tests, tick the task, and commit. Keep to the plan.
3. If the design does not work, fix the plan, note why under Decisions and answers, and carry on. If the fix would change an outcome or the scope, ask first.
4. When all tasks are ticked, set `status: built` and commit. Do not push.

Reply with a short summary and say that `/simple-sdlc:test-deploy <issue#>` is next.
