---
name: hodl
description: Autonomous ship mode that stops before the merge. Use when the user writes the word "hodl" as an instruction in their prompt, usually at the end. Do everything yolo does (implement, test, commit, push, open the PR, wait for green checks) but never merge, never enable auto-merge and never release; hand over a ready-to-merge PR. If "hodl" is clearly not an instruction (e.g. it is being discussed as a term), ask once before proceeding.
---

# HODL — yolo, but hold before the merge

The user wrote "hodl". That pre-authorizes this one task from implementation
through a pushed branch and an open PR with green checks. It does **not**
authorize merging or releasing; the user merges. The authorization ends with
this task.

Adapted from the `full-stop` idea in
[t3dotgg/tstack](https://github.com/t3dotgg/tstack).

## Flow

1. Load the `yolo` skill and follow its steps 1-5 (repo rules, branch,
   implement, test the change, full local checks), including its rule for
   choosing between options without asking.
2. Load the `cpm` skill and follow its steps 1-5 (inspect, branch, checks,
   commit, push, open or update the PR).
3. Wait for the PR's required checks. Fix failures caused by this task
   within its scope and push again. If the harness cannot wait, report the
   checks as pending.
4. **Stop.** Leave the PR open and the branch in place. Skip `cpm` steps 6-8
   (merge, release, branch cleanup); stop temporary dev servers only if the
   user does not need them for testing.
5. Report: PR URL, check status, what you tested, anything unverified, and
   the options you chose for the user. Say plainly that the PR waits for the
   user's merge.

## Boundaries

- Never merge, enable auto-merge, add to a merge queue, push to the default
  branch, create a tag or release, or delegate any of these.
- All `yolo` and `cpm` boundaries and stop conditions apply. Wherever another
  skill or rule says how to act under `yolo` (pick the recommended option,
  stay read-only, keep its gates), act the same under `hodl`.
- A later "merge" or "cpm" from the user is a new instruction; only then
  finish with `cpm`.
