# Unhobbling squid's harness — audit and changes (2026-12-10)

- **Date:** 2026-12-10
- **Branch:** `feat/unhobble-harness`
- **Status:** Implemented on the branch (A1–A15), with fixes from a cloud review (R1–R9); proposals P1–P7 await the owner's decision
- **Source:** Lance Martin, [Unhobbling agent harnesses](https://claude.dev/blog/unhobbling-agent-harnesses/) (claude.dev, 2026-12-08)
- **Owner:** troyzhu

Squid's agents and skills are an agent harness written in markdown, and much of it was written to make models do things that current models do on their own: verify their work, plan, and stay on task. This audit checks the harness against Lance Martin's [Unhobbling agent harnesses](https://claude.dev/blog/unhobbling-agent-harnesses/) (claude.dev, 2026-12-08). It found three groups of problems. Org-chart hand-offs cost a cold-started agent each and bought no independent check. Review steps repeated each other. Capitalised boosters and hidden limits stood in for reasons and resource signals. The audit also surfaced one plain workflow bug: `/plan` never committed the artifacts it wrote. The branch `feat/unhobble-harness` fixes the clear cases and leaves the product-shaping decisions, listed below, to the owner. Nothing here has been measured yet; the last section says how.

## Table of contents

- [[#Scope, method, assumptions]]
- [[#Headline findings]]
- [[#Changes applied on this branch]]
- [[#Cloud review follow-up]]
- [[#Proposed, not applied]]
- [[#Kept on purpose]]
- [[#Values to measure, not change]]
- [[#Verify]]

## Scope, method, assumptions

The method is the two audits the article recommends, from the `claude-api` skill: `prompt-audit` (dated prompt patterns, brittle instruction files) and `harness-audit` (loop limits, sub-agents and review stages, resource signals). Both were applied by hand, because squid's harness is markdown that Claude Code executes rather than code that calls the API. The article's own anti-pattern list (verification rituals, redundant review steps, reasoning scaffolds, fixed process guidance, narrow tools, mis-calibrated sub-agents, undersized budgets, no sense of time, boosters) organised the findings.

The target model is Claude Opus 5.5. Every agent pins `model: opus`, which resolves to Opus 5.5, and skills run on whatever model the session uses. The audit itself ran on Opus 5.5. Opus 5.5's migration guidance starts from Opus 5's: delete verification scaffolding, don't use sub-agents to verify, remove "delegate more" lines written for models that under-delegated, and avoid asking the model to reproduce its reasoning (no such instruction exists in squid). Where a session runs Fable 5.2, its guidance agrees on delegation and approvals and adds that hard style rules can make prose choppy; that point bears on P5 below.

The scope read in full was every agent under `agents/`, every `SKILL.md` plus the scaffold `rules.md` and `AGENTS_TEMPLATE.md`, `docs/RESEARCH_PROCESS.md`, `docs/WRITING_STYLE.md`, `AGENTS.md`, and `README.md`. The scaffold specs were scanned for the audit's signals only, since they hold domain opinions for consuming projects rather than harness logic. The generated Codex layer was not audited; it is regenerated from the sources. `.claude/settings.local.json` was not read, because agent settings files are outside these audits. The design history under `docs/superpowers/` is not loaded at runtime and was not audited.

Git history was available. The engineering contracts date from April–June 2026 (upstream v0.4.4; the composable pipeline landed in `b020168` on 2026-06-19), and the research layer from 2026-06-28/29. No commit records which model the text was tuned on, so provenance cannot tie a line to a model. The patterns themselves are dated, though: standing delegation mandates and explicit verification steps are what the guidance says to remove for Opus 5-era models.

## Headline findings

**Org-chart hand-offs.** The engineering pipeline split work by job title rather than by the context each step needs. On-Call reproduced a CI failure locally, wrote a fix task, and handed it to a fresh SWE, which reproduced the same failure again before changing a line. That is the article's Figure 6 pattern: a mandated specialist made the main agent repeat the lookup, at +55% cost per ticket in its benchmark. A fresh SWE agent was spawned after every Tester PASS only to run `git commit`, and another to push and open the PR. Every orchestrator was told it was "a MANAGER" who "does NOT write code, run tests, or review the diff", so even one-line actions became cold-started agents. Each of those agents re-reads `AGENTS.md`, a 300-line contract, and the task before doing anything.

**Redundant review.** The Tester invoked the `code-review` plugin on every task, and the PR Reviewer then reviewed the same code as one feature diff. That is an intermediate review step; the article measured a per-step reviewer at +89% cost per ticket with no accuracy gain. `/implement-night` also told its orchestrator to re-check verdicts that `/review` and `/review-ci` had already spot-checked in the same session.

**Boosters and hidden limits.** The changed files carried 146 capitalised emphasis words (MUST, NEVER, NOT, ONLY, EVERY, and similar), most without a reason beside them; the article measured a single booster at +11% cost. Retry caps were restated inside agents that are relaunched fresh each cycle and cannot count. The Tester's restatement contradicted the skill that enforces the cap (3 FAIL cycles against 5). On-Call could declare CI green while a run was still in progress ("re-check up to 2× before declaring success"), slept on fixed timers, and had no idea how long the workflow normally takes. Unattended runs had no way to report a broken environment, so a dead database would surface as a code FAIL and burn retries.

**A workflow bug.** `/plan` writes the approved task files, ADR, and glossary edit to the feature branch but never commits them. Downstream steps assume they are tracked. Each task's commit `git mv`s its own task file, which fails on an untracked file. The PA rejects, and the PR Reviewer blocks, a feature whose promised ADR is missing from the diff. The PA contract referred to a "grooming commit" that no step made; history shows `/plan` never had one.

## Changes applied on this branch

| # | Finding | Article pattern | Change | Files |
|---|---|---|---|---|
| A1 | On-Call diagnosed, then a fresh SWE re-reproduced and fixed | Mis-calibrated sub-agents; fixed org-chart roles | On-Call fixes the failure it diagnosed (regression test when behavior changes, `Refs #N`, push, verify), one fix per launch so `/review-ci`'s cap bounds the run. It hands back a fix task only for an architectural decision or a task's worth of new work, which then runs through `/implement-task` and the Tester. | `agents/oncall-engineer.md`, `skills/review-ci/SKILL.md`, `skills/implement-night/SKILL.md`, `skills/scaffold/AGENTS_TEMPLATE.md`, `README.md`, `scripts/codex/config.yaml` |
| A2 | Fresh SWE spawned to commit each task, and to push | Mandatory delegation | The orchestrator commits each passed task itself (same conventions: files by name, Conventional Commits, task reference, file-mode `status: done` + `git mv`) and `/review` pushes and opens the PR itself. Both run git in the feature's working tree (`git -C`) and push the branch by name. | `skills/implement-task/SKILL.md`, `skills/review/SKILL.md`, `agents/software-engineer.md` |
| A3 | "MANAGER, never writes code / never researches" mandates | Mis-calibrated sub-agents; fixed process | Replaced with when delegation pays and why: a fresh context per task keeps the orchestrator's context from filling across a feature, and a verdict counts only from an agent that didn't write the work. Small coordination work is the orchestrator's own. The research layer keeps one author per artifact, now with its reason. | `skills/implement-task`, `implement-night`, `review`, `review-ci`, `plan`, `research` (SKILL.md), `docs/RESEARCH_PROCESS.md` |
| A4 | `code-review` plugin on every task, then PR review of the same code | Redundant review steps | Removed from the Tester; the PR Reviewer runs it once over the whole feature diff, where it has full context. The plugin dependency stays in use. | `agents/tester.md`, `agents/pr-reviewer.md` |
| A5 | `/implement-night` re-checked sub-skill verdicts already checked | Verification rituals | Removed; the sub-skills check their own agents' evidence. | `skills/implement-night/SKILL.md` |
| A6 | Capitalised boosters | Boosters | Rewritten at normal volume with the reason beside each rule: 146 → 79 emphasis words in the changed files. Of the remaining 79, 15 are the literal `USER ACTION REQUIRED` status token; most of the rest are verdict tokens (`PASS`, `NO BLOCKERS`), template labels, or frontmatter trigger text, which may carry calibrated urgency. | all changed agents and skills |
| A7 | On-Call could report success on an unfinished run; fixed sleeps; no sense of time | No sense of time | Wait for every run on `HEAD` (one per workflow) to finish. Compare against the workflow's recent durations. Run `gh run watch --exit-status` in the background, or poll once a minute. Report "still running after N minutes" as its own outcome. | `agents/oncall-engineer.md`, `skills/review-ci/SKILL.md` |
| A8 | Unattended runs couldn't report a broken environment | Worth adding (report-a-problem tool) | Agents hand back `BLOCKED — environment: {what is broken}` (no secrets or file contents). The orchestrator stops the task without spending a retry, logs it, and lists it in the night run's final summary. Good and bad examples included. | `agents/software-engineer.md`, `agents/tester.md`, `skills/implement-task/SKILL.md`, `skills/implement-night/SKILL.md` |
| A9 | Retried agents didn't know their budget | Hidden resource signals | The SWE fix prompt says "fix attempt {n} of 5" and points to the last QA report in the task log, so the agent can plan, and can flag an acceptance criterion that may be wrong. Where the harness can continue the original SWE agent, feedback goes there instead of a fresh one. | `skills/implement-task/SKILL.md` |
| A10 | Agents restated caps they can't enforce; the Tester's (3) contradicted the skill's (5) | Contradicting instructions; told ≠ done | Caps live only in the orchestrating skills; agents report each verdict and let the orchestrator count. | `agents/tester.md`, `agents/pr-reviewer.md`, `agents/product-architect.md`, `agents/oncall-engineer.md` |
| A11 | Stale facts the repository contradicts | Volatile specifics | "Retry caps" and "mandatory steps" in `AGENTS.md` (the template has neither). "PM" (merged into the PA in 0.3.0). `/refactor` and `/triage-issue` handing off to `/implement-night`, which needs a `feat/{slug}` branch and committed task files. The PA description and Part 2 described per-task review "before commit", reading a `## QA Report` section on an in-progress task file. Acceptance actually runs per feature on the pushed PR; the Tester's evidence is in each task's `## Log`, and committed tasks live in `tasks/done/`. The Tester handed off "to PA" (it hands off for commit). "Test Scenarios" and "BDD scenarios" now read "user stories", matching the PA template. Also removed: a nonexistent `## SWE Report` section, and the log template line "User satisfaction guaranteed", which agents would have copied into every ACCEPT. | `agents/*`, `skills/refactor`, `skills/triage-issue`, `skills/review`, `skills/implement-night` |
| A12 | `/plan` never committed its artifacts | (workflow bug) | `/plan` commits the approved task files, ADR, and glossary edit as one grooming commit on `feat/{slug}`; the PA contract says that under `/plan` its glossary and ADR work is drafted and committed by `/plan`. | `skills/plan/SKILL.md`, `agents/product-architect.md` |
| A13 | Python-only rules in polyglot agents (pytest layout, `print()`, "types on all signatures", "project policy: zero warnings") | Fixed process guidance (rules decided in advance) | The SWE and Tester judge against the project's own conventions (`AGENTS.md`, neighboring tests; `testing-python` for Python). The zero-warnings rule applies where the project sets it, as squid's Python spec does. | `agents/software-engineer.md`, `agents/tester.md` |
| A14 | The SWE contract promised the orchestrator would route an architectural fork to the PA; the loop had no such branch | Told ≠ done | `/implement-task` routes `BLOCKED — architectural fork` to the PA's escalation entry point. The PA records the decision in an ADR and a note on the blocked task, and the task resumes, so its partial work and the ADR land in one commit. | `skills/implement-task/SKILL.md`, `agents/product-architect.md`, `agents/software-engineer.md` |
| A15 | Nothing stops future edits from re-adding these patterns | Systemic fix | Added "Writing agent and skill contracts" to the plugin's dev brief: goal + reason + done criteria, normal volume, delegate for context or independence, check finished work once, show limits. Good and bad examples per the repo's rule. | `AGENTS.md` |

The Codex layer was regenerated with `scripts/gen_codex.py`, and `claude plugin validate .` passes. The source change is net-negative even with the new reporting channel and dev-brief section: 21 files, 286 lines added, 308 removed, including the cloud-review fixes below.

**Agent spawns per feature, by construction.** Take a five-task feature with one CI failure, no QA failures, and both reviewers passing first time. Before: three spawns per task (SWE, Tester, SWE-to-commit), three in `/review` (SWE-to-push, PA, PR Reviewer), and three in `/review-ci` (On-Call diagnoses, SWE fixes, On-Call re-checks), 21 in all. After: two per task, two in `/review`, and one in `/review-ci` (On-Call diagnoses, fixes, and verifies), 13 in all. Without the CI failure it is 19 against 13. Token and wall-clock savings follow, but by how much is unmeasured.

## Cloud review follow-up

A `/code-review ultra` run over the uncommitted branch (41 files) returned ten findings. Nine were real, all in text this branch had changed; two of them (R6, R8) also existed in an older form before it. The tenth flagged the link to this report, which the review's bundle left out because the file wasn't tracked yet.

Most share one cause: an action moved from one agent to another without the inputs it came with. The SWE that used to commit and push was handed the worktree path and pushed `feat/{slug}` by name; the orchestrator that took those steps over had neither. The SWE that used to fix CI failures also pushed its fixes, so On-Call's new hand-back path lost its push.

| # | Finding | Fix |
|---|---|---|
| R1 | A handed-back CI fix was committed by `/implement-task` but never pushed, so the next On-Call cycle found no run for HEAD. | `/review-ci` pushes after the hand-back's commit. On-Call reports an unpushed HEAD instead of reading an older run. |
| R2 | Removing On-Call's internal five-cycle stop left one launch free to fix, push, and re-check without limit. `/review-ci`'s cap never fired, because the launch never returned. | Each launch makes one fix, watches it, and reports. The orchestrator's cycle count bounds the run. |
| R3 | The orchestrator's own git commands ran in its shell's cwd, which is the main checkout when `/plan` made a dedicated worktree. `git push -u origin HEAD` there pushes `main`. | `/implement-task` and `/review` run git with `git -C {path}`, push `feat/{slug}` by name, and name the branch in `gh` commands. |
| R4 | In file mode, On-Call's re-close after green (`status: done`, `git mv` back into `tasks/done/`) was never committed. | The task file stays in `tasks/done/`, and On-Call's Log entry goes into its fix commit, so green needs no further commit; one would start another CI run. |
| R5 | The fork route ran the PA's rollup as a separate task while the blocked task's partial edits sat uncommitted in the tree, so the rollup's commit swept them in. | Aligned with the SWE contract: the PA records the decision in an ADR and a note on the blocked task, which then resumes. One task, one commit. |
| R6 | On-Call's hand-back task file was never committed, and `git mv` refuses untracked files. Rollup task files from `/review` had the same problem before this branch. | On-Call commits what it writes and pushes only fixes. `/implement-task`'s commit step moves an untracked task file with `mv` plus `git add`. |
| R7 | Step 3 sent infra failures on into the reopen-and-fix steps, while a rule said not to fix them. | Step 3 sends infra failures straight to the report. |
| R8 | On-Call read one run per commit, but one push starts a run per workflow, and on a PR branch both a `push` and a `pull_request` run. It could report green while another run was red. | Green only when every run for HEAD (`gh run list --commit`) has completed and none failed. |
| R9 | The scaffold template and the README still said the SWE commits. | Reworded: the orchestrator commits once the Tester passes. |

The lesson for future edits: when you move an action between agents, list what its old owner was given (the working directory, the branch, the step that came after) and hand those over too.

## Proposed, not applied

These are real findings whose fixes change the product's shape or a gate's criteria, so they are the owner's call. Each has a recommendation.

**P1. PA acceptance and the PR Reviewer overlap, and disagree in one place.** Documentation discipline is checked three times: by the Tester (doc-update ACs, presence only), by the PA (acceptance §4), and by the PR Reviewer (dimension E). The PA calls a glossary-term inconsistency "REJECT-able" (`agents/product-architect.md`, acceptance §4), while the PR Reviewer calls the same synonym "a Nit… the PR can ship with this" (`agents/pr-reviewer.md`, dimension E). An agent loop can then reject at one gate what the next gate waves through. Recommendation: one owner, the PR Reviewer's dimension E, with its severities. That keeps the PA's acceptance on the user's experience (flows, copy, empty states, errors), which nothing else checks.

**P2. The task-file shape is defined three ways.** `/plan`'s PA prompt asks for Scope, Acceptance Criteria, Out of scope, and Log. The PA's own single-task template has Tags, Depends on, Blocks, Scope, Acceptance Criteria, User Stories, and Blocked by. `tracker-workflow.md` shows Scope, Acceptance criteria, Out of scope, and Log. Meanwhile the SWE and Tester expect user stories. Tasks groomed under `/plan` therefore may lack the stories the SWE is told to cover with tests. Recommendation: one canonical shape in `tracker-workflow.md`, referenced (not restated) by `/plan` and the PA, with an explicit decision on whether user stories are required.

**P3. The structural question: a fixed ten-role team.** The article's strongest claim is that "a single agent using skills to manage its context often outperformed a pre-defined team of specialist sub-agents", and it warns against "roles that mirror your org chart". Squid's identity is such a team, so this is the owner's decision, not an audit edit. The audit's reading is that several splits earn their place. The Tester, the PR Reviewer, the research panel, and the depth critic are independent graders. The literature scout and the synthesizer each need a large context of their own. A1–A3 removed the splits that only mirrored job titles. The candidates left to test are the PA's acceptance review as a separate gate once P1 lands, the strategist as an agent separate from the synthesizer, and the research lead's acceptance as an agent rather than an orchestrator check against `plan.md`'s written criteria. Recommendation: build the eval in [[#Verify]] first. Then fold one role per experiment, keeping a fold only if the eval holds.

**P4. The research panel's size is fixed.** Every run launches five reviewers for up to two cycles, plus up to two depth-critic cycles. These are parallel, independent lenses checking against written rubrics, which the audits keep. The cost question is whether every lens earns its run on every question. Recommendation: log which lens's Blockers actually changed the memo across a few runs before making any lens conditional on the plan.

**P5. `docs/WRITING_STYLE.md`'s hard limits and banned-phrase list.** These are the owner's deliberate taste contract (June 2026), mechanised by a lint, and the depth rubric beside them is the mechanism the owner built for handbook-grade output. The audits ask that prohibition lists aimed at model tics be re-tested on each new model. Opus 5.5 writes with fewer stock phrases, and Fable 5.2's guidance warns that hard style rules can make prose choppy. Recommendation: re-test individual limits (for example, the em-dash and bold densities) by comparing clarity-reviewer findings on a synthesis written with and without them. Keep the depth rubric as is.

**P6. Effort is now the lever.** With boosters gone, the documented way to get more thoroughness from a role is `effort`, not emphasis. The audits treat effort as a value to measure, not to guess. Recommendation: run the Tester, PR Reviewer, synthesizer, and depth critic at `high` against the session default on two real runs, and set it per role only where quality moves.

**P7. Some links resolve to the plugin, not the consuming project.** `/refactor` and `/triage-issue` link `../../AGENTS.md`, and `/architecture-review` links `../../docs/adr/`; relative to the skill file, those point into the plugin, not the user's project. The consumer `AGENTS_TEMPLATE.md` links `agents/…` and `skills/scaffold/specs/…`, which don't exist in a scaffolded repo. Low confidence that this misleads the model, which reads `AGENTS.md` from the working directory, but the links are dead for humans. Recommendation: decide whether consumer-facing links should point at the GitHub repository.

## Kept on purpose

An audit that only deletes hurts the users who follow it most carefully. These matched a grep and stay:

- **The Tester as a separate agent.** It checks finished work against written acceptance criteria with evidence, which the article endorses ("run checks on finished work against clear completion criteria"). Its independence is the point.
- **The human gates.** `/plan`'s approval gate, the merge, the research Gates #1 and #2, and every human-gated save. The article says to keep required approvals.
- **Retry caps and cycle limits** as backstops ("limit retries"; "keep hard limits as backstops"). Their values are unchanged; see the next section.
- **The research credibility gate, the depth critic, and the panel**: checks against written rubrics, run by agents that didn't write the artifact.
- **Scope rules in the planning skills** (`/refactor`, `/triage-issue`, `/architecture-review` produce specs, not fixes). They guard against the documented tendency of Opus 5-era models to widen a task's scope.
- **Format-pinned templates** (`plan.md`, `sources.md`, task files, review sections). Downstream steps parse them.
- **The SWE's architectural-fork escalation.** It is a decision gate, not a delegation mandate.

## Values to measure, not change

These are numbers a measurement should set. None has a recorded measurement, so the audits leave them as they are:

| Value | Where | What to measure |
|---|---|---|
| Tester FAIL cap 5 per task | `/implement-task` | How often it fires, and whether runs that hit it would have converged |
| PA REJECT 3, PR Reviewer 3 per feature | `/review` | Same |
| On-Call 5 cycles per PR | `/review-ci` | Same; and cycles per CI failure after A1 |
| Depth critic 2 cycles; panel 2 cycles; tutorial and thread loops 2 cycles | research skills | Blockers left unresolved at the cap; whether a third cycle would resolve them |
| "2–3 break paths" in the Tester; "3–8 tasks" in grooming and `/refactor` | agents, skills | Heuristics; keep unless runs show them misfiring |

## Verify

The audit ran nothing, so it has not measured what any change does. Test each change before relying on it.

Squid has no eval suite ("testing this plugin means running the skills against real scratch targets"). That is the article's last recommendation, "measure your own harness", and it is the prerequisite for P3. A small, fixed suite would do. Take three to five scratch features, each run on `main` and on this branch with the same model and effort, chosen to exercise what changed:

1. A plain three-task feature: tasks completed, commits, PR state, agent spawns, tokens, and wall-clock.
2. A feature whose second task breaks CI: whether On-Call fixes it in one cycle, and whether the fix holds.
3. A feature run with a required service stopped (for example, the test database): whether an agent reports `BLOCKED — environment:` instead of failing the task and burning retries.
4. A feature that warrants an ADR: whether the grooming commit carries the ADR into the diff, so the PA and PR Reviewer find it.

Compare per completed feature, not per request: a cheaper run that fails more often isn't cheaper. Run each arm more than once; a difference inside the spread between repeats is no result.

Two independent checks are worth running too. `/code-review ultra` launches a multi-agent cloud review of this branch; it is user-triggered and billed. `/doctor prompt-audit` is Claude Code's own audit of `CLAUDE.md` and skills, and gives a second opinion on the prompt-level findings.

Re-audit at each model release. These findings are relative to Opus 5.5; the next model's guidance may move delegation and verification again.
