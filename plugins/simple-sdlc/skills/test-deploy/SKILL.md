---
name: test-deploy
description: Simple SDLC step 3. Test an issue's built changes locally, open or update its one pull request, confirm the pipeline deployed it to UAT, and say what to test. Use when given an issue number that has been built.
argument-hint: <issue-number>
---

# Test and deploy

Get the work for issue `$ARGUMENTS` into UAT, ready for the user to test. Follow [../_shared/common.md](../_shared/common.md).

Fix failures yourself, with up to **3 attempts** for local tests and 3 for the pipeline. After that, stop and report what fails, what was tried and the output. Stop straight away for what only the user can fix, such as an expired login or a missing secret.

## Steps

1. Find the plan file. If tasks are unticked, tell the user to run `/simple-sdlc:build <issue#>`.
2. Fetch and merge the default branch into the branch, resolving conflicts. A PR with conflicts may get no pipeline run.
3. **Test locally.** Run the full build, lint and test commands from `CLAUDE.md` and `docs/conventions/testing.md`. Where practical, start the app and try the acceptance criteria that tests do not cover. Tick each criterion only when there is evidence it passes. Note the ones that can only be checked in UAT.
4. Fill in UAT checks in the plan: short steps and expected results. Set `status: pushed` and commit.
5. **Open the PR.** Push the branch. If it has no open PR, create one to the default branch with `Closes #<issue#>`, a short summary, how it was tested, and the UAT checks. Otherwise the push updates the existing PR; update its description if it is out of date.
6. **Watch the pipeline** for the pushed commit: `gh pr checks <pr> --watch --fail-fast`, run in the background if it may be slow. Checks can take a moment to appear. If one fails, read the failed log, fix, test locally, and push again.
7. **Confirm UAT.** Check that the UAT deploy job ran and succeeded for the latest commit; a skipped job is not a deploy. Run any post-deploy checks for UAT in `docs/conventions/deployment.md`. If no workflow deploys the PR to UAT, say plainly that **nothing was deployed**. Do not deploy by hand.
8. **Hand over.** If a push notification tool is available, send one. Reply with:
   - the PR link, and the UAT URL if known
   - the UAT checks
   - anything not verified
   - what next: if UAT passes, the user reviews and merges the PR. If not, run `/simple-sdlc:run <issue#> <what went wrong>`.

   UAT may be shared, so mention that a push to another open PR can replace this deploy.
