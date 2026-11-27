---
name: ch-manage-skills
description: Manage the global agent skills stored in ~/.agents/skills. When invoked as /ch-manage-skills, the parameters of the command are the user's instructions — execute them against the skills in ~/.agents/skills.
---

# ch-manage-skills

Manage the global agent skills stored in `~/.agents/skills/`.

## Behavior

When invoked as `/ch-manage-skills <instructions>`, treat everything after the command name as instructions from the user about managing the global agent skills in `~/.agents/skills/` (e.g. list them, show a skill's content, create, edit, rename, enable/disable, commit changes, add a remote and push). Execute those instructions using the available tools: read and edit files under `~/.agents/skills/`, run git commands in the `~/.agents/skills` repository, and read `~/.vibe/config.toml` for `enabled_skills` / `disabled_skills` when enabling or disabling skills.
