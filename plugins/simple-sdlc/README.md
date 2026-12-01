# Simple SDLC

A lighter, token-efficient version of [sdlc](../sdlc/README.md): give it an issue number and come back when it is ready to test in UAT.

## Installation

```
claude plugin marketplace add carlpaton/skills
claude plugin install simple-sdlc@carlpaton
```

## Setup

There is no setup step here. Run `/sdlc:setup` from the `sdlc` plugin once per project, which writes `docs/conventions/` and `CLAUDE.md`.

For UAT deploys, the project needs a pipeline that deploys a pull request to UAT, such as the one from [`/gha:deploy`](../gha/README.md). Without one, the PR is opened and nothing is deployed.

## Usage

```
/simple-sdlc:run 42
```

| Skill | What it does |
|-------|--------------|
| `/simple-sdlc:run <issue> [feedback]` | Runs the three steps in order, resumes where it stopped, and takes UAT feedback |
| `/simple-sdlc:plan <issue>` | Asks about unclear outcomes, then writes the spec and tasks to `docs/simple-sdlc/plan-<issue#>-<slug>.md` |
| `/simple-sdlc:build <issue>` | Implements the tasks with tests, committing locally |
| `/simple-sdlc:test-deploy <issue>` | Tests locally, opens the PR, confirms the UAT deploy and says what to test |

## When you are needed

1. **An outcome is unclear.** The questions come back to you, and you choose to answer them or send them to the issue for the client. Nothing is posted without your yes. After the client replies, run `run` again.
2. **UAT is ready.** If it passes, review and merge the PR, which with the `gha` pipeline deploys to prod. If it fails, run `/simple-sdlc:run 42 <what went wrong>`.

It also stops when blocked: three failed attempts to fix local tests or the pipeline, a problem only you can fix (a login or a missing secret), or an action that needs your approval.

To run unattended, your Claude Code permission settings must allow the commands it uses, or it will wait at permission prompts.

## Compared with sdlc

| | `sdlc` | `simple-sdlc` |
|---|---|---|
| Documents | Intent, spec, tasks, verification and release files | One plan file |
| Pull requests | Several per issue | One per issue |
| Approvals | At each step | None until the PR |
| Verification | Fresh-context verifier | Same session |
| GitHub tracking | Stage labels and task sub-issues | The issue and the PR |

Use `sdlc` when the work needs sign-off at each stage, or an independent check.
