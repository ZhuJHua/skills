---
name: gemini-codex-collab
description: Coordinate Gemini and Codex in Antigravity for delegated implementation and independent cross-review. Use for their joint workflow or a requested phase. Preserve plan-only, review-only and single-reviewer requests.
---

# Gemini + Codex collaboration

Gemini plans and reconciles findings. Codex implements. The Antigravity [Codex plugin](https://github.com/ZhuJHua/codex-plugin-agy) handles commands, permissions, job lifecycle and raw results. Keep required plugin output intact and give Gemini's conclusions separately.

Run only authorized phases. Stop after a plan or review when that is all the user requested. Keep a standalone Codex command with Codex. For full collaboration, propose parallel Gemini and Codex adversarial reviews in the plan, including model, effort and scope. Run reviews only as requested or included in an accepted plan.

## Choose the depth

Prefer `--model gpt-6.3-astra` for every Codex phase. Honor explicit choices, including local defaults. If a selection is unavailable, explain and agree on a replacement before switching. Choose effort separately for each phase by risk.

| Work | Plan and verification | Implementation | Codex cross-review |
| --- | --- | --- | --- |
| Simple, mechanical | Brief scope and one direct check | `low` or `medium` | `medium` |
| Standard feature or fix | Acceptance checks and main regression risk | `medium` | `high` |
| Complex or consequential, even a small diff | Contracts, failure scenarios and integration checks | `high` | `high` or `xhigh` for interacting risks |

Reserve `persistent` for explicitly selected long-running work with a stopping condition and compatible model and plugin (1.1.6+).

## Plan and delegate

- Before any write, record HEAD, the base and pre-existing edits. Preserve unrelated work. If overlapping changes cannot be safely separated, pause that edit and report the conflict. Reuse agreed decisions. Skip routine plan review. For a requested check or a design-changing uncertainty, use a fresh read-only `codex-rescue --fresh` focused on that assumption.
- For authorized implementation, a typical handoff is `codex-rescue --fresh --write --model gpt-6.3-astra --effort medium`. Pass the original request, agreed plan, constraints and observable acceptance checks. Include relevant paths and confirmed decisions. Omit unrelated history. Ask Codex to implement and verify.
- Save the implementation thread ID. Keep one writer per worktree. Forward `--network` or `--full-access` only when explicitly selected for that invocation. For any job, exit 124 means the worker is still running. Await that job before depending on it. If blocked, inspect partial results and resolve the reported decision in Gemini before resuming.

## Independent cross-review

1. **Set the scope.** Wait for writes to finish. Compare the final branch and working tree with the recorded starting state. Use `--base <ref>` for branch work and `--scope working-tree` for local edits. If both matter, review them separately and check their combined behavior in Gemini. Flag uncertain attribution and recheck changes made during review.
2. **Launch Codex separately.** Parallelism controls scheduling only. Use adversarial mode only when requested or agreed. For example, an agreed parallel adversarial review of a local feature can use `codex-adversarial-review --background --model gpt-6.3-astra --effort high --scope working-tree`. Adjust scope and effort. Keep each job ID. Give Codex the original goal, expected behavior and risks without Gemini's conclusions. Ask it to challenge the plan itself and trace realistic failure paths. Never reuse the implementation thread for review.
3. **Review in Gemini.** While Codex runs, inspect the same changes independently against the original request, even if the plan was followed exactly. Check user-visible behavior, scope, integration and test coverage. Record findings before reading Codex's verdict. Keep the target stable until both reviews finish.
4. **Collect and reconcile.** Use `codex-await <job-id>` for each pending job. Wait again on timeout without resubmitting. Only a completed `approve` clears an adversarial review. Investigate `needs-attention` findings. Resolve or report `inconclusive`, invalid or failed reviews as gaps. Deduplicate and verify disputes using code, a test or reproduction. Keep supported defects even if only one reviewer found them.

Without parallel authorization or when `--wait` is selected, review in Gemini first and run the Codex review in the foreground. For native or general review without an agreed adversarial pass, use `codex-review --model gpt-6.3-astra` with the target and the same wait or background choice. Native review accepts neither focus text nor `--effort`. Resolve conflicts with any `review_model` override before promising a particular model.

## Fix and close

Send authorized fixes to `codex-rescue --thread <id> --write` with the selected controls, verified findings and changed constraints. Start fresh if no implementation thread exists. Repeat affected checks and the agreed reviews. Revisit the plan if two fix rounds leave material issues. Report the outcome, actual checks, each review's result and remaining risks.

[Model guide](https://learn.chatgpt.com/docs/models?surface=cli) · [Codex best practices](https://learn.chatgpt.com/guides/best-practices) · [Review configuration](https://learn.chatgpt.com/docs/config-file/config-reference#review_model)
