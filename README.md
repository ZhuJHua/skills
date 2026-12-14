# Skills

A collection of reusable Agent Skills, installed and updated with the skills.sh CLI.

## Skills

| Skill | Description |
| --- | --- |
| [claude-codex-collab](skills/claude-codex-collab/SKILL.md) | Claude Code plans, Codex implements, and both independently review the same changes |
| [gemini-codex-collab](skills/gemini-codex-collab/SKILL.md) | Gemini in Antigravity plans, Codex implements, and both independently review the same changes |
| [claude-gemini-collab](skills/claude-gemini-collab/SKILL.md) | Claude Code plans, Gemini (via the agy plugin) implements, and both independently review, with Carbon or Neon and a thinking level chosen per phase |
| [flutter-riverpod-architecture](skills/flutter-riverpod-architecture/SKILL.md) | Riverpod 3 layered architecture, code generation, async state, and testing |

## Collaboration workflow

Use [codex-plugin-cc](https://github.com/ZhuJHua/codex-plugin-cc) with Claude Code or [codex-plugin-agy](https://github.com/ZhuJHua/codex-plugin-agy) with Antigravity. `claude-gemini-collab` uses [agy-plugin-cc](https://github.com/ZhuJHua/agy-plugin-cc) to reach Gemini from Claude Code, and picks Gemini 4 Neon or Carbon and a thinking level for each phase. The plugins handle execution and permissions. The two Codex collaboration skills prefer `gpt-6.3-astra` for Codex and adjust reasoning effort by task. Explicit user choices take precedence.

For full collaboration, Claude or Gemini plans and delegates to Codex. Small edits get a direct check, typical changes get acceptance and regression checks, and complex changes get deeper failure analysis. Ask for just a plan, implementation or review to limit the workflow.

With parallel cross-review agreed, the host launches a read-only Codex review in the background and independently checks the same stable changes against the original request. Each reviewer can challenge the plan. The host collects every result before sending verified, authorized fixes to the implementation thread. Missing evidence or a failed review leaves an explicit gap. Select `--wait` for sequential review.

Use plugin 1.1.6 or later for the explicit `inconclusive` verdict and `persistent` effort on supported models.

## Installation

```sh
# List the skills in this repository
npx skills add ZhuJHua/skills --list

# Install globally and select the skills and agents to use
npx skills add ZhuJHua/skills -g
```

For a project installation, run the same command from the target project and omit `-g`.

## Updates

```sh
# Check installed skills for updates
npx skills check

# Update all global skills
npx skills update -g

# Update a specific global skill
npx skills update <skill-name> -g
```

Maintainers update `skills/<skill-name>/` and push to the installation source branch. Users then fetch the changes with the update command. Installing from a GitHub source lets the CLI record that source and manage subsequent updates.

## Adding a Skill

Create a directory under `skills/` containing a `SKILL.md` with `name` and `description` frontmatter, plus any references, scripts, or assets the skill needs. Keep the directory and skill names stable for installation and updates by name.

References: [Repository layouts and discovery](https://github.com/vercel-labs/skills/blob/main/docs/creating-skills.md), [Installation and update commands](https://github.com/vercel-labs/skills/blob/main/docs/commands.md).
