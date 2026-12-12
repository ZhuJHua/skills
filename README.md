# Skills

A collection of reusable Agent Skills, installed and updated with the skills.sh CLI.

## Skills

| Skill | Description |
| --- | --- |
| [claude-codex-collab](skills/claude-codex-collab/SKILL.md) | Claude Code plans, Codex implements, and both independently review the same changes |
| [gemini-codex-collab](skills/gemini-codex-collab/SKILL.md) | Gemini in Antigravity plans, Codex implements, and both independently review the same changes |
| [flutter-riverpod-architecture](skills/flutter-riverpod-architecture/SKILL.md) | Riverpod 3 layered architecture, code generation, async state, and testing |

## Collaboration workflow

Use [codex-plugin-cc](https://github.com/ZhuJHua/codex-plugin-cc) with Claude Code or [codex-plugin-agy](https://github.com/ZhuJHua/codex-plugin-agy) with Antigravity. The plugins handle execution and permissions. Both collaboration skills prefer `gpt-6.3-astra` for Codex and adjust reasoning effort by task. Explicit user choices take precedence.

For a full collaboration, ask the host to plan, delegate implementation to Codex, and cross-review the result. The host checks the requirements and tests. A separate Codex review looks for failure cases without seeing the host's conclusions. The host reconciles findings and sends authorized fixes back to Codex. You can also request just a plan, implementation or review.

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
