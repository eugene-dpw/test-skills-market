# Authoring a skill

A skill is a focused set of instructions that helps an agent complete a particular kind of task. Each skill lives in its own directory under `skills/` and starts with a `SKILL.md` file.

## Recommended structure

```text
plugins/
  your-plugin/
    plugin.json             # Agent Plugins 1.0 package manifest
    skills/
      your-skill/
        SKILL.md
        references/   # optional supporting material
        scripts/      # optional helper scripts
```

Keep optional folders only when they are useful. A small skill can consist of just `SKILL.md`. Skills must be inside a plugin's `skills/` directory to be included when that plugin is installed from this marketplace.

## Writing guidance

- Start with a clear name and a short description of when to use the skill.
- State the task boundaries, expected inputs, and desired output.
- Write steps as concrete actions; avoid vague advice.
- Keep reference material close to the skill and link to it from `SKILL.md`.
- Use original content or material you have permission to publish.
- Never commit secrets, credentials, or private user data.

See [the example skill](../plugins/example-plugin/skills/hello-world/SKILL.md) for a minimal starting point.
