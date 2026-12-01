---
name: run
description: Simple SDLC orchestrator. Take a GitHub issue through plan, build and test-deploy with as little human input as possible, stopping when it is ready to test in UAT. Also resumes an interrupted run and fixes problems found in UAT. Use when given an issue number to deliver end to end.
argument-hint: <issue-number> [UAT feedback]
---

# Run

Deliver an issue to UAT. The first word of `$ARGUMENTS` is the issue number. Any text after it is feedback. Follow [../_shared/common.md](../_shared/common.md).

Run each step by invoking its skill with the issue number. Go straight from one step to the next without asking for confirmation. Ignore each step's "next command" message and do not report between steps beyond a line of progress.

## Where to start

Check these in order and use the first that matches.

| State | Do |
|-------|----|
| The PR is merged | Say the work is done and stop |
| The PR is closed unmerged | Ask what to do |
| There is feedback | See Feedback |
| No plan file, or `waiting` | `simple-sdlc:plan`, then `simple-sdlc:build`, then `simple-sdlc:test-deploy` |
| `ready` | `simple-sdlc:build`, then `simple-sdlc:test-deploy` |
| `built` | `simple-sdlc:test-deploy` |
| `pushed`, with no open PR, local commits not pushed, or checks not passing | `simple-sdlc:test-deploy` |
| `pushed`, checks passing | If the issue has new comments, treat them as feedback. Otherwise repeat the test-deploy hand-over |

## Feedback

1. Reproduce or locate the problem. If the expected outcome is unclear, ask.
2. Add it to the same plan file as unticked tasks, updating the spec if an outcome changed, and set `status: ready`. Commit.
3. Run `simple-sdlc:build`, then `simple-sdlc:test-deploy`, on the same branch and PR.

If the plan is still `waiting`, pass the feedback to `simple-sdlc:plan` as answers.

## When to stop

Only these:

1. An outcome is unclear (see Questions in the common rules).
2. It is ready to test in UAT.
3. It is blocked: the retry limit is reached, a prerequisite fails, only the user can fix something, or an action needs their approval under the safety rules.
