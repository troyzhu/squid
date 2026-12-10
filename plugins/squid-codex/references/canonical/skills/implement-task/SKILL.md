<!-- GENERATED — do not edit; run scripts/gen_codex.py -->

---
name: implement-task
description: Implement one task — or work through a whole list of tasks / an approved Tasks Plan — via the inner SWE↔Tester loop, committing each task once it passes. Autonomous: SWE implements, Tester runs the suite + e2e adversarial pass, retry up to 5×, commit on PASS, move to the next task. Use when you have one or more GROOMED tasks ready to build, or say "/implement-task". To plan a feature first use /plan; for the full end-to-end pipeline use /implement-night.
disable-model-invocation: false
argument-hint: <task-ref | "task description" | plan-ref | list of task-refs>
---

# Implement Task — inner SWE↔Tester loop (1 or N tasks)

Take a task (or a list of tasks / an approved Tasks Plan) and drive each one through the inner **SWE → Tester** loop, committing each task once it passes. This is the implementation core that `/implement-night` runs; you can also run it standalone, on demand.

`$ARGUMENTS` is one of: a single task ref (`NNN-slug` / `#N`), a free-form task description, the feature's pending task files (`tasks/<NNN>-*.md`, `status: pending`), or several refs. If empty, ask the human what to implement.

You are the **orchestrator**. Each task's implementation goes to a fresh SWE agent and its verification to a fresh Tester, for two reasons: a feature's worth of implementation would fill your context long before the last task, and a Tester's verdict is worth having only because the Tester didn't write the code it judges. Your part is to keep the run moving — resolve the task list, launch those agents, check each verdict, and commit each task that passes. Work that needs no context of its own you do directly: reading a diff or a log to spot-check a verdict, flipping a task's `status:`, making the commit. An agent spawned for a one-line action first re-reads the task and the repo, which costs more than the action.

Read `AGENTS.md` first to confirm the active **tracker mode** (`file` or `gh`) and the project's stack + test commands.

**Where this runs:** in whatever working tree it's invoked in. When `/implement-night` invokes it, it runs in the feature worktree `/plan` created: pass `Working directory: {path}` to every agent, and run your own git commands there too (`git -C {path} …`), because your shell may still be in the main checkout, where a commit would land on `main`. Standalone, it runs on your current branch. It doesn't create branches or worktrees — that's `/plan`'s job.

**Rules:**

- **Check the Tester's evidence before accepting a PASS.** Each acceptance criterion marked PASS should cite real evidence (test name, file:line, command output), and the e2e section should show break paths actually attempted. Re-launch with concrete feedback if not.
- **One SWE per task.** Bundling tasks into one agent call blurs which change belongs to which commit and lets one task's context crowd the next.
- **Commit each task on PASS; don't push.** Pushing opens the PR to review, which is `/review`'s job once every task is committed.

---

## Step 1 — Resolve the task list

Build an ordered list of tasks from `$ARGUMENTS`:

- **Tracker ref(s)** (`NNN-slug` / `#N`) → load each task's `tasks/<NNN>-<slug>.md`.
- **Approved Tasks Plan** → the feature's `tasks/<NNN>-*.md` files with `status: pending`, in `NNN` order (gh mode: the feature's open issues).
- **Free-form description** → a single ephemeral task; don't create a task file unless the human asks.
- **Empty** → ask the human what to implement.

Surface the resolved task list back in one short block before starting.

---

## Step 2 — Per task, in order: SWE → Tester → commit

For each task in the list, run the loop:

### 2a. SWE implements

```
Agent(
  subagent_type="squid:software-engineer",
  prompt="""Implement task {ID}. Read AGENTS.md first. Follow your role definition.
  {Working directory: {path}  — include this line only when orchestrated by /implement-night.}
  Stay on the current branch: each task becomes one commit on this shared feature branch, so don't create a per-task branch (no `feat/{ID}-…`).
  In file mode, set this task's `tasks/<NNN>-<slug>.md` frontmatter `status: in-progress` before you start.
  Write code AND tests. Run the project's format-fix + lint-fix + pre-commit + unit-tests until clean.
  Don't commit — the Tester verifies the uncommitted work first, and the orchestrator commits on PASS. Append a SWE log entry (or include it in your final message for ephemeral tasks)."""
)
```

### 2b. Tester verifies

```
Agent(
  subagent_type="squid:tester",
  prompt="""QA task {ID}. Read AGENTS.md first. Follow your role definition — your headline duty is the e2e adversarial pass.
  {Working directory: {path}.}
  SWE summary: {hand-off message}.
  Run pre-commit + unit-tests + integration-tests, then the e2e adversarial pass (happy path + 2–3 realistic break paths).
  Verify every acceptance criterion with evidence. Append a Tester log entry. Verdict: PASS or FAIL."""
)
```

### 2c. Handle the verdict — `Fails?`

Spot-check the report before accepting it.

- **FAIL** (or a PASS whose evidence doesn't hold up) → send the SWE concrete feedback and re-run 2b on the same task. If your harness can continue the SWE agent that built the task (for example with `SendMessage`), send the feedback there, since that agent already holds the task's context; otherwise launch a fresh one:
  ```
  Agent(
    subagent_type="squid:software-engineer",
    prompt="QA failed on task {ID} — fix attempt {n} of 5. {Working directory: {path}.} Concrete feedback: {failed ACs + break-path failures + fixes}. The full QA report is the latest [Tester] entry in the task's ## Log. Apply the fixes, re-run the local QA loop, append a log entry. Don't commit."
  )
  ```
- **BLOCKED — architectural fork** (from the SWE) → launch the Product Architect on it (its "Architectural-fork escalation" entry point). It records the decision in an ADR and adds a note to the blocked task saying what to build now. Then resume that same task: continue its SWE, or launch a fresh one, to finish against the decision, and verify it as usual. Its partial work stays in the tree because it belongs to this task, so the task, its ADR, and that work land in one commit.
- **BLOCKED — environment** (from either agent) → see "Environment blockers" below.
- **PASS (verified)** → go to 2d.

**Retry cap: 5 Tester FAILs per task.** On the fifth FAIL, mark the task blocked, surface `USER ACTION REQUIRED` with the failing AC and the last Tester report, and stop the run: later tasks build on this one, so continuing would stack work on a broken base. The counter resets for each new task. Telling the SWE which attempt it's on (above) lets it plan: by the fourth attempt, an AC that keeps failing may be wrong rather than unimplemented, and the SWE should say so.

**Environment blockers.** An unattended run has nobody to ask why `make integration-tests` can't reach its database, so agents report a broken environment instead of failing the task: a line starting `BLOCKED — environment:` that names what is broken (a missing credential, a service that won't start, a `make` target the project doesn't define, a tool that fails without an error message). Retrying can't fix that, so it doesn't count against the FAIL cap: mark the task blocked, record the agent's line in the task's `## Log`, surface `USER ACTION REQUIRED` with it, and stop. *Good:* `BLOCKED — environment: make integration-tests needs Postgres on localhost:5432; nothing is listening.` *Bad:* a FAIL that blames the code for a database that never started, which sends the SWE to "fix" working code and burns a retry on the same wall.

### 2d. Commit the task (on PASS only)

Commit it yourself: the work is already verified, and a commit needs only the changed files and the task ID, not a fresh agent's context.

- Stage the task's files by name (`git status` in the task's working tree lists them). Never use `git add -A` or `git add .`, which sweep in scratch files.
- Message: a Conventional Commits subject (`feat:` / `fix:` / `refactor:` / …, short and imperative), a blank line, then `Closes #N` (gh mode) or `Closes-task: NNN-slug` (file mode). The task reference is how On-Call later traces a CI failure to its task. When the `commit-commands` plugin is enabled, use its commit skill to write the message.
- File mode: the same commit sets the task's frontmatter `status: done` and moves its file from `tasks/` into `tasks/done/`. Use `git mv` for a tracked file. A task file written during the run and never committed, such as a rollup from `/review`, is untracked and `git mv` refuses it: `mv` it and `git add` the new path.
- Don't push.

### 2e. `Finished tasks?`

- **More tasks remain** → next task (back to 2a). The Tester FAIL counter resets.
- **All tasks done** → stop. Output: code + tests, one commit per task on the current branch.

---

## Output

Code + tests, **committed per task** (no push). Report a short summary: tasks done, the commit subject + ref for each, any task that hit the retry cap, and any environment blocker an agent reported (quote its line). When invoked by `/implement-night`, hand this summary back so it can proceed to `/review`.

---

## Notes

- **Autonomous, not supervised.** This commits each task itself after the Tester passes — it does not stop for a human to commit. The human gates live in `/plan` (plan approval) and at the end of `/implement-night` (merge).
- **No push, no PR, no acceptance here.** `/review` pushes, creates/updates the PR, and runs PA acceptance + PR-Reviewer. `/review-ci` watches CI. Keep this skill to implement → verify → commit.
- **Rollup / fix tasks** handed in by `/review` or `/review-ci` (or by a human) are just more tasks — feed them in and the same loop applies.
