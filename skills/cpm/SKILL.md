---
name: cpm
description: Use when the user instructs "cpm" or asks to commit, push and merge the current task. Finalize existing changes through a pull request and, if the repo has an established release process, complete the release, without further confirmation. Mentioning or discussing the skill does not activate it.
---

# CPM — Commit, Push, Merge

Finish the current task's changes. Invoking CPM authorizes committing,
pushing, opening or updating a PR, merging it, and completing the repo's
established release process if it has one. Authorization covers this task
only. Follow the repository's own rules, including its configured Git forge
CLI or MCP tool when the repo does not use GitHub/`gh`.

## Workflow

1. Read the repository instructions and inspect the branch, working tree,
   diff and existing PR. Include only changes belonging to the current task.
   Preserve unrelated work.
2. Use the existing feature branch, or create one if on the default branch.
   Check the final diff for mistakes and secrets.
3. Run the checks appropriate to the changes and all checks required by
   the repository. Fix failures caused by this task within its scope.
4. Stage explicit paths and commit with a short, imperative English subject,
   unless the repository specifies another convention. If already committed,
   continue without creating an empty commit.
5. Push the branch. Update its existing PR or create one using the repository's
   template. Describe the final changes and validation. If the task
   implements an issue, add `Closes #<number>`.
6. Merge after required checks and reviews pass. Default to squash merge
   and delete the branch, unless the repository specifies otherwise.
   Before merging, check for ongoing user tests. Record the owner, tracked
   instance, tested revision, checkout and cleanup trigger. If testing is
   open, delete only the remote branch after merge. Avoid combined cleanup
   (including `gh pr merge --delete-branch`) that can remove or switch the
   local branch. Verify the tested revision and server again after merge.
   If the harness cannot wait for checks and the repo has auto-merge,
   enable it and report the merge as pending. Apply the same test protection
   when the merge completes.
7. Complete the release, if the repo expects one. Inspect the repo's release
   documentation, workflows and recent releases to determine its versioning
   and release process. Proceed only after the PR has merged.
   - If CI creates the release, verify that the triggered workflow and
     release artifacts complete successfully.
   - If a release is triggered by a tag, push the tag after merge and verify
     that the triggered release workflow completes.
   - If a separate release PR is required, follow that process and merge it
     only after its required checks and reviews pass.
   - If the process requires a manual release, create it in English using the
     repo's version, tag and release-note conventions.
   - Check for an existing release first; do not create duplicates. Verify
     that the release targets the merged commit.
   - If the repo has no releases or release process, skip this step. If a
     release is expected but its version or procedure is unclear, stop and
     ask instead of guessing. If release automation fails, report it; do not
     bypass it with a manual release.
8. While user testing is open, leave its server, local branch and checkout
   intact. Report who will clean up when the user finishes. Once testing
   ends, have the owner stop only this task's temporary servers by verified
   task ID, PID or container name and confirm shutdown before cleanup.
   Return to the default branch, update it and remove the local feature
   branch when this can be done without disturbing unrelated work. If you
   are in a linked git worktree where the default branch is already checked
   out elsewhere, detach at `origin/<default>` (or leave the checkout clean)
   and remove the local feature branch instead of failing on checkout.
9. Report the PR URL, merge status, release URL or status and validation.
   Clearly identify anything still pending.

If the repository explicitly permits direct pushes for this workflow,
follow that convention instead of creating a PR.
If there is no remote or no CLI/tool for the configured forge (`gh` on
GitHub, or the tool documented by the repo), stop after the local commit
and say so.

## Boundaries

- Do not implement new features, publish packages or deploy. Releases
  following the repo's established process are authorized.
- Do not include unrelated changes or secrets.
- Do not force-push, rewrite pushed history, skip hooks or signing, weaken
  checks, or bypass branch protection or required reviews (no admin merge).
- Never make checks pass by disabling, skipping or deleting tests, or by
  weakening CI or lint config.
- A permission prompt or denial from the harness is the user's decision.
  Do not work around it; report it.
- Resolve straightforward conflicts within the task's scope. Stop if
  resolution requires a product decision or risks unrelated work.
- If checks, permissions, reviews or missing tools block progress, report
  the concrete blocker and completed steps. Never claim a pending merge
  has completed.
