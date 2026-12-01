---
name: plan
description: Simple SDLC step 1. Turn a GitHub issue into one plan file holding the spec and the tasks, asking the user about anything unclear. Use when given an issue number to plan the simple way.
argument-hint: <issue-number>
---

# Plan

Turn issue `$ARGUMENTS` into a plan that is ready to build. Follow [../_shared/common.md](../_shared/common.md).

## Steps

1. Read the issue and its comments (`gh issue view <n> --comments`) and any linked sources.
2. Look for an existing plan file (see common rules). If there is one, update it from the answers and any new comments instead of starting again. If nothing is new and it is not `waiting`, say so and stop. Otherwise create the branch from the up-to-date default branch.
3. Read `CLAUDE.md`, `docs/conventions/`, any relevant `docs/decisions/`, and the code the issue touches.
4. Find what is unclear about the outcomes: behaviour, scope, edge cases, what counts as done. Ask using the Questions section of the common rules. If the issue is too big for one reviewable PR, ask how to cut it down.
5. Write the plan using [template.md](template.md):
   - **Spec:** requirements with testable acceptance criteria, and what is out of scope. Do not widen the issue's scope.
   - **Design:** only the approach and the decisions that matter, following the conventions.
   - **Tasks:** an ordered checklist. Each task names the area it changes, the requirements it covers and the tests to write. Every requirement has a task and every task has a requirement.
6. Set `status: ready` once no question about outcomes is open, then commit. Do not push or open a PR.

No approval of the plan is needed. It is reviewed in the PR. Reply with a short summary and say that `/simple-sdlc:build <issue#>` is next.
