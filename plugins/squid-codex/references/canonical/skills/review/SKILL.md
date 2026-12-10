<!-- GENERATED — do not edit; run scripts/gen_codex.py -->

---
name: review
description: Push the committed feature branch, create or update its PR, then run Product Architect acceptance and PR-Reviewer on the pushed PR (sequentially). Each gate retries up to 3×; on failure each writes ONE rollup task to route back to /implement-task. Output: a clean feature PR with no blockers, or a rollup task. Trigger after a feature's tasks are implemented and committed, or say "/review".
disable-model-invocation: false
argument-hint: <feature-title | plan-ref>
---

# Review — push, PA acceptance, PR review

Take the committed feature branch and turn it into a clean, pushed feature PR — or a rollup task describing what to fix. Both gates run on the **pushed PR**, sequentially: Product Architect (PA) acceptance first, then PR-Reviewer.

You are the **orchestrator**: you push the branch and open the PR yourself, then launch the two reviewers and route a failed gate back as one rollup task. The reviews go to separate agents because a verdict is worth having only from an agent that didn't write the code and reads the diff with a clean context.

Read `AGENTS.md` first (tracker mode and project conventions; the Severity Rule lives in the PR Reviewer's role definition).

**Input:** a feature branch whose tasks are implemented and committed (the worktree when orchestrated by `/implement-night`; the current branch when run standalone).
**Output:** a pushed feature PR with **NO blockers** (Nits appended to the PR description), OR **ONE rollup task** routed back to `/implement-task`.

**Rules:**

- **Check the evidence behind an ACCEPT or NO BLOCKERS.** The verdict should cite the acceptance criteria and files it checked; re-launch with feedback if the evidence is thin.
- **One rollup task per failed gate**, not one ticket per issue, so the SWE fixes everything flagged in one coordinated pass and the gate re-runs once.
- **The human merges**; this skill never does.

---

## Step 1 — Push + create/update the PR

Do this yourself: pushing and opening a PR need the branch name and the task list, not a separate agent's context. Under `/implement-night` your shell may still be in the main checkout while the branch lives in the feature worktree, so point each command at the branch, not at your cwd: `git -C {path}` for git, and the branch name for `gh`. The branch is `feat/{slug}` under `/implement-night`; standalone, it's the current branch.

- Push the branch by name: `git -C {path} push -u origin {branch}` the first time, `git -C {path} push` after. (`HEAD` would name whatever your cwd has checked out, which in the main checkout is `main`.)
- If the branch has no PR yet (`gh pr view {branch}` fails), open one with `gh pr create --head {branch}`; otherwise update it with `gh pr edit {branch}`. The description summarizes the feature and lists each task by ID. Keep it current on every re-run, since both reviewers and the human merger read it.

Capture the PR number for the gates below.

---

## Step 2 — PA acceptance (Any product issues?)

```
Agent(
  subagent_type="squid:product-architect",
  prompt="""Acceptance review for feature {title} on PR #{N}. Read AGENTS.md first. Follow your acceptance-review role.
  {Working directory: {path}.}
  Walk the feature from the user's perspective against the Tasks Plan's acceptance criteria. Verdict: ACCEPT or REJECT. On REJECT, write one rollup task capturing all product issues, not one ticket per issue."""
)
```

Spot-check: an ACCEPT must cite concrete evidence matching the ACs, not just "ACCEPTED".

- **ACCEPT (verified)** → Step 3.
- **REJECT** → the PA filed one rollup task. **Return it** — the caller routes it back through `/implement-task`, then re-runs `/review`.
- **Cap: PA REJECT max 3 per feature.** On the 4th would-be REJECT, stop and surface `USER ACTION REQUIRED`.

---

## Step 3 — PR-Reviewer (Any Blockers?)

```
Agent(
  subagent_type="squid:pr-reviewer",
  prompt="""Review PR #{N} (branch feat/{slug}). Read AGENTS.md first. Follow your role definition.
  {Working directory: {path}.}
  Read the entire diff (`git diff $(git merge-base HEAD origin/main)...HEAD`). Walk every review dimension, including the Simplicity / anti-over-engineering pass. Tag each finding Blocker or Nit per the Severity Rule in your role definition. Produce one rollup task if there are Blockers; else report NO BLOCKERS and append the Nits to the PR description.
  Don't read CI status (that's /review-ci), comment on the PR, or merge."""
)
```

- **NO BLOCKERS** → done. Nits are already on the PR description. Output: the clean pushed PR (#{N}).
- **Blockers** → the PR-Reviewer filed one rollup task (Blockers + Nits). **Return it** — routes back through `/implement-task`, then re-run `/review`.
- **Cap: PR-Reviewer max 3 per feature.** On the 4th would-be Blockers verdict, stop and surface `USER ACTION REQUIRED`.

---

## Output

- **Pass** → "Feature PR #{N} clean (no blockers)." Hand to `/review-ci` (or the human) for CI validation.
- **Fail** → one rollup task. The caller (`/implement-night`) routes it back through `/implement-task`, then re-invokes `/review`.

---

## Notes

- **Post-push, sequential.** Both gates review the *pushed PR*; PA goes first (is it the right product?), then PR-Reviewer (is the code clean, correct, and simple?). CI is the *next* skill (`/review-ci`), not run in parallel here.
- **Rollups go back to implementation, not patched inline.** A rejected gate produces one coordinated "fix everything we flagged" task.
