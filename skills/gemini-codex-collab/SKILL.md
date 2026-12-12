---
name: gemini-codex-collab
description: Coordinate Gemini and Codex in Antigravity when the user requests their joint workflow or a phase of it. Gemini plans, Codex implements, and both review independently. Honor requests for a single phase or a single reviewer.
---

# Gemini + Codex collaboration

The Antigravity [Codex plugin](https://github.com/ZhuJHua/codex-plugin-agy) owns invocation, permissions, waiting and result delivery. The examples below specify desired controls. Let the plugin encode them for its entry point. Keep raw plugin output intact where required. Give Gemini's conclusions separately.

Run only the requested phases. A request for a plan ends with the plan. A review-only request ends with findings. A direct Codex-only command stays with Codex. For full collaboration, propose independent Gemini and Codex adversarial reviews in the plan, including the Codex model and effort. Run each review only as requested or covered by the accepted workflow. A standalone plugin command keeps its own defaults.

## Codex preferences

Prefer `--model gpt-6.3-astra` for every Codex phase. Choose effort by difficulty and risk, even for small diffs. Pass the selections from the requested workflow or accepted plan. Explicit user choices, including local defaults, take priority. If unavailable, report the limitation and get agreement before changing the selection.

| Work | Effort |
| --- | --- |
| Quick read-only check or mechanical edit with a clear test | `low` |
| Routine implementation, bounded fix or small cross-review | `medium` |
| Uncertain diagnosis, cross-module change or substantive cross-review | `high` |
| Interacting failure modes requiring extended analysis, such as concurrent retries during rollback | `xhigh` |

Reserve `persistent` for explicitly selected long-running work with a clear stopping condition and compatible plugin (1.1.6+) and model. Keep the default wait behavior unless the user requests background execution.

## Plan in Gemini

Inspect relevant code and existing changes. Define the intended behavior, scope, constraints, acceptance checks and main failure risk. Reuse an agreed plan. Keep simple tasks brief.

Skip routine Codex plan review. When requested or when a specific unresolved assumption could change the design, use a fresh read-only `codex-rescue --fresh` with the selected model and effort to check that assumption against evidence. Gemini resolves the design. Planning and diagnosis grant no write access.

## Delegate implementation to Codex

For authorized changes, use `codex-rescue --fresh --write --model gpt-6.3-astra --effort medium` for a typical new task. Adjust the controls above for the actual task. Pass the original request and agreed plan, including acceptance checks. Ask Codex to implement, run relevant checks and report blockers. Keep one writer per worktree. Forward `--network` or `--full-access` only when explicitly selected for this invocation.

Save the implementation thread ID. For any plugin job, exit 124 means it is still running. Use `codex-await <job-id>` for its terminal result. Check partial changes on failure before retrying. Wait for writes to finish before review.

## Cross-review the same changes

1. **Set the target.** Identify the task's diff against the starting state. Use `--scope working-tree` for uncommitted work or `--base <ref>` for branch changes. If both matter, use separate calls and check their combined behavior in Gemini. Exclude unrelated edits from conclusions. If the diff changes during review, recheck the affected parts.
2. **Gemini reviews first.** Independently inspect the diff against the request and acceptance criteria. Check user-visible behavior, scope, integration and missing tests. Verify the riskiest claim with a targeted check when feasible. Record findings before reading Codex's verdict.
3. **Codex reviews independently.** Use a separate read-only `codex-adversarial-review --model gpt-6.3-astra --effort high --scope working-tree` for a typical substantive local change. Adjust scope and effort as above. Give expected behavior and risk, withholding Gemini's verdict. Ask for concrete triggers, affected paths and consequences. Never resume the implementation thread for review.
4. **Gemini reconciles.** Merge duplicates and investigate disagreement using code, tests or a minimal reproduction. Keep a verified finding even if only one reviewer reports it. Separate unresolved concerns from verified defects and discard unreachable scenarios. If either review is missing or limited, state what remains unchecked.

For native review or a general Codex review without authorization for adversarial review, use `codex-review --model gpt-6.3-astra` with the appropriate scope. Native review accepts neither focus text nor `--effort`. A configured `review_model` can override the session model. If that conflicts with a strict model or effort requirement, resolve the conflict before dispatch.

## Fix and close

Route authorized fixes to the original implementation thread with `codex-rescue --thread <id> --write`, the selected model and effort, and only the verified findings and changed constraints. If no implementation thread exists, start a fresh authorized fix task. Repeat affected checks and the agreed reviews on the changed behavior. If two fix rounds leave material issues, revisit the plan and report remaining blockers before further retries. Report the outcome, checks actually run, each requested review and remaining risks.

See OpenAI's [model guide](https://learn.chatgpt.com/docs/models?surface=cli), [Codex best practices](https://learn.chatgpt.com/guides/best-practices) and [review configuration](https://learn.chatgpt.com/docs/config-file/config-reference#review_model).
