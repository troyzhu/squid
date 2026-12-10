<!-- GENERATED — do not edit; run scripts/gen_codex.py -->

---
name: review-ci
description: After a feature PR is pushed and review-clean, the On-Call engineer watches CI; on failure it diagnoses the root cause, fixes it, pushes, and re-checks — up to 5 cycles. On green, the PR is validated and ready to merge. Output: a CI-validated feature PR. Trigger after /review passes, or say "/review-ci".
disable-model-invocation: false
argument-hint: <PR-number | branch>
---

# Review CI — validate the pushed PR's pipeline

Watch CI for the pushed feature PR and drive it to green. On failure, the On-Call engineer diagnoses the root cause and fixes it in the same run. By the time it knows the cause it has read the logs and reproduced the failure locally, so handing the fix to a fresh SWE would only make a second agent repeat that work before changing a line. Once CI is green, the PR is ready to merge.

You are the **orchestrator**: you launch On-Call, track the cycle count, and confirm green. The diff review already happened in `/review`.

Read `AGENTS.md` first.

**Input:** a pushed, review-clean feature PR.
**Output:** a CI-validated "ready to merge" PR (or `USER ACTION REQUIRED` if CI can't be made green within the cap).

---

## The On-Call loop (max 5 cycles)

```
Agent(
  subagent_type="squid:oncall-engineer",
  prompt="""Watch CI for the latest push on feat/{slug} (PR #{N}). {Working directory: {path}.} Read AGENTS.md first. Follow your role definition. This is cycle {n} of 5; make at most one fix in it. CI/CD only — the diff review already happened.
  If CI is green (every run for HEAD passed), report success. If it is still running, wait for it to finish (your role definition says how); a run that hasn't finished hasn't passed. If it is red, pull the failing logs (`gh run view --log-failed`), trace the failure to its task, reproduce it locally with the command CI ran, and fix the root cause (the bug, not the test; a regression test when the fix changes behavior), re-run the local suite, commit with a `Refs` trailer (the original task is already closed), push, and watch the new runs. If they are still red, report that rather than fixing again; the next cycle takes it from there.
  If the fix needs an architectural decision or is a task's worth of new work, don't make it: file a fix task and hand it back.
  Report what failed, the root cause, what you changed (or the fix task you filed), and the pipeline's final status."""
)
```

- **Green** (at first look, or after On-Call's fix) → done. The PR is validated and ready to merge.
- **Still red after a fix** → start the next cycle; the new failure, or the fix that didn't hold, is that cycle's job.
- **Fix task handed back** → run it through `/implement-task` (the Tester verifies it there), then push the branch yourself (`git -C {path} push`), since `/implement-task` commits but doesn't push, and start the next cycle. Without the push, the next cycle finds no CI run for the new HEAD.
- **Red (infra / flake)** → On-Call files a new infra task and reports it; surface it to the human. Infra failures don't count against the cap, because another cycle can't repair a runner outage.
- **Still running after N minutes** → wait another cycle, or surface it to the human if the run looks stuck.

### Cap: 5 cycles per PR

If CI is still red after 5 cycles, stop, surface `USER ACTION REQUIRED` with the last failing log, and end.

---

## Output

A CI-validated, ready-to-merge feature PR. Hand back to `/implement-night` (which runs the self-improve gate + final hand-off), or — if run standalone — report that CI is green and the PR is ready.

---

## Notes

- **On-Call diagnoses and fixes.** It owns pipeline health and already holds the failing log and a local reproduction, so CI repairs are its own. A fix that needs a design decision, or is real new work, goes back through `/implement-task` as a task, where the Tester verifies it.
- **Self-improve isn't here.** It runs in `/implement-night`'s tail after this skill returns. Running `/review-ci` standalone just validates CI.
- **Infra failures don't count** against the 5-cycle cap — file a separate infra task and surface it.
