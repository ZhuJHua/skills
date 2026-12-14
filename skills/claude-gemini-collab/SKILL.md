---
name: claude-gemini-collab
description: Coordinate Claude and Gemini (through the Antigravity CLI agy plugin) for delegated implementation and independent cross-review, choosing Gemini 4 Carbon or Neon and a thinking level per phase. Use for their joint workflow or a requested phase. Preserve plan-only, review-only and single-reviewer requests.
---

# Claude + Gemini collaboration

Claude plans and reconciles findings. Gemini implements and cross-reviews through the `agy@zhujhua-agy` plugin, which handles commands, permission tiers, job lifecycle and raw results. Keep required plugin output intact, and give Claude's conclusions separately.

Run only authorized phases. Stop after a plan or review when that is all the user requested. If the user asks for a standalone Gemini command, run that command and nothing more. For full collaboration, propose parallel Claude and Gemini reviews in the plan, including model, effort and scope. Run reviews only as requested or included in an accepted plan.

Call Gemini only through the plugin commands; if the plugin is unavailable or fails, report that instead of calling `agy` directly. The plugin runs the unmodified `agy -p`, which the Antigravity terms permit as a tool or subagent of another harness. Stay within paragraph 6 of those terms:

- Never read or reuse agy credentials.
- Never make agy a bare model backend for Claude's own loop. Delegate whole tasks or reviews, not individual reasoning steps.
- Use only the current user's own account, never one shared by several people.
- Keep calls proportional to the work, since each one spends the user's Antigravity quota.

Gemini receives the code it is given and can read any file in the repository, including ignored local files such as `.env`. On consumer plans Google may use those interactions to improve its products. Do not delegate work in a repository holding material the user has said must stay private.

## Choose the model and depth

Use Gemini 4 **Neon** or **Carbon** for every phase. Pass `--model` and `--effort` explicitly, because Antigravity's own default level can be lower than the API's. Honor explicit user choices, including local defaults. Run `/agy:setup` once to see which levels the account offers. Neon and Carbon need a paid Antigravity plan. If a selection is unavailable, explain why and agree on a replacement within Neon and Carbon, such as another level, before switching. Choose the model and effort separately for each phase, based on risk.

- **Neon** balances depth and efficiency. It makes precise multi-file edits and handles long-running agent work. Levels: `low`, `medium`, `high` (recommended default) and `xhigh`. Reserve `xhigh` for hard multi-step problems where `high` falls short, because it costs latency and can overthink.
- **Carbon** is the deepest reasoner: architecture, security-sensitive logic, concurrency and long-horizon consequences. It is slower and uses more tokens. Levels: `low`, `medium`, `high` only; it has no `xhigh`.

| Work | Claude plan and verification | Gemini implementation (`/agy:rescue --write`) | Gemini cross-review |
| --- | --- | --- | --- |
| Simple, mechanical | Brief scope and one direct check | `--model neon --effort low` | `--model neon --effort medium` |
| Standard feature or fix | Acceptance checks and main regression risk | `--model neon --effort medium` | `--model neon --effort high` |
| Complex, cross-module or hard to debug | Contracts, failure scenarios and integration checks | `--model neon --effort high` (`xhigh` if `high` already failed) | `--model carbon --effort high` |
| Consequential design, security, concurrency, data migration, even if the diff is small | Same, plus rollback and compatibility | `--model carbon --effort high` for long-horizon design work; otherwise `--model neon --effort high` | `--model carbon --effort high` |

For a read-only plan check or diagnosis (`/agy:rescue` without `--write`), use `--model carbon --effort medium`, or `high` when the decision is hard to reverse. Use `--model neon --effort high` for a quick root-cause investigation. Pairing a Carbon reviewer with a Neon implementer avoids having the same configuration check its own blind spots.

## Plan and delegate

- Before any write, record HEAD, the base and any pre-existing edits. Preserve unrelated work. If overlapping changes cannot be safely separated, pause that edit and report the conflict. Reuse agreed decisions. Skip routine plan review. For a requested check or a design-changing uncertainty, run a fresh read-only `/agy:rescue --fresh` focused on that assumption.
- For authorized implementation, a typical handoff is `/agy:rescue --fresh --write --model neon --effort medium`. Pass the original request, the agreed plan, the constraints and observable acceptance checks. Include relevant paths and confirmed decisions, and omit unrelated history. Put long material first and the instruction and output format last. Do not ask Gemini to "think step by step"; set depth with `--effort` instead.
- `--write` lets Gemini edit the workspace but gives it no shell, no MCP tools and no commits; its edits stay uncommitted in the working tree. It cannot run tests, so ask it for the exact verification commands, then run them in Claude. Forward `--auto` (commands in agy's sandbox) or `--full-access` only when the user explicitly selected it for that invocation. Never raise a tier to recover from a failure.
- Save the conversation ID the job reports. Keep one writer per worktree; the plugin refuses a second writer. For any job, exit 124 means it is still running: await that job before depending on it. If Gemini reports `BLOCKED` or `NEEDS_CONTEXT`, inspect the partial results and the workspace changes, then resolve the decision in Claude before resuming with `/agy:rescue --thread <id>`.
- After each write job, compare the plugin's `Workspace changes` list with Gemini's own report. Look at undeclared edits first. Treat an empty answer after denied actions as work not done.

## Independent cross-review

1. **Set the scope.** Wait for writes to finish. Compare the final branch and working tree with the recorded starting state. Use `--base <ref>` for committed branch work and `--scope working-tree` for local edits. Gemini's `--write` output is always uncommitted, so review it with `--scope working-tree` unless Claude committed it first; `--base` alone would miss it. If both matter, review them separately (the plugin rejects `--base` with `--scope working-tree`) and check their combined behavior in Claude. Flag uncertain attribution, and recheck any changes made during the review.
2. **Launch Gemini separately.** Parallelism controls scheduling only. Use `/agy:adversarial-review` only when requested or agreed; use `/agy:review` for a general correctness pass. For example, an agreed parallel adversarial review of a local feature can use `/agy:adversarial-review --background --model carbon --effort high --scope working-tree <focus>`. Adjust scope, model and effort to the table above. Keep each job ID. Give Gemini the original goal, expected behavior and risks as focus text, without Claude's conclusions. Ask it to challenge the plan itself and trace realistic failure paths. Never continue the implementation conversation for a review.
3. **Review in Claude.** While Gemini runs, inspect the same changes independently against the original request, even if the plan was followed exactly. Check user-visible behavior, scope, integration and test coverage. Record findings before reading Gemini's verdict. Keep the target stable until both reviews finish.
4. **Collect and reconcile.** Use `/agy:await <job-id>` for each pending job. On a timeout, wait again without resubmitting. Only a completed `approve` clears a review. Investigate `needs-attention` findings. Treat `inconclusive` as an evidence gap even when it lists partial concerns; resolve it and any invalid or failed review, or report them as gaps. Deduplicate findings, and settle disputes with code, a test or a reproduction. Keep supported defects even if only one reviewer found them. Gemini's line numbers and claims are evidence to check, not facts.

Without parallel authorization, or when `--wait` is selected, review in Claude first and then run the Gemini review in the foreground.

## Fix and close

Send authorized fixes to `/agy:rescue --thread <id> --write` with the selected model and effort, the verified findings and any changed constraints. Start fresh if no implementation conversation exists. Run the affected checks in Claude, and repeat the agreed reviews. Revisit the plan if two fix rounds still leave material issues. Raise effort one level, or move a review from Neon to Carbon, before changing the approach. Report the outcome, the checks actually run, each review's result and the remaining risks.

[Gemini 4 thinking levels](https://aistudio.google.com/docs/thinking) · [Prompting strategies](https://aistudio.google.com/docs/prompting-strategies) · [Antigravity models](https://antigravity.google/docs/models/) · [agy headless mode](https://antigravity.google/docs/cli/headless/) · [Antigravity terms](https://antigravity.google/terms)
