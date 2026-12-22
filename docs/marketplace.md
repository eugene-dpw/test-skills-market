# Marketplace format

This repository follows the Claude Code plugin marketplace layout, which VS Code supports when adding a repository as an agent plugin marketplace.

## Required layout

```text
.claude-plugin/
	marketplace.json          # Marketplace catalog (required location)
plugins/
	example-plugin/
		.claude-plugin/
			plugin.json           # Plugin metadata
		skills/
			hello-world/
				SKILL.md
```

The marketplace index must be at `.claude-plugin/marketplace.json` relative to the repository root. A root-level `marketplace.json` with custom fields such as `schemaVersion`, `id`, and `path` is not a recognized VS Code marketplace catalog.

## Marketplace catalog

The catalog requires `name`, `owner.name`, and `plugins`. Each plugin entry requires a `name` and `source`. For an in-repository plugin, `source` is a relative path from the repository root and must start with `./` (for example, `./plugins/example-plugin`). Optional entry metadata includes `version` and `description`.

## Plugin package

Each plugin is a self-contained directory. Its optional metadata manifest belongs at `.claude-plugin/plugin.json` inside that plugin directory. Put skills under the plugin's `skills/<skill-name>/SKILL.md` path; the skill is discovered from the standard folder layout and does not need a custom `skills` array in the manifest.

## Adding a plugin

1. Create `plugins/<plugin-id>/.claude-plugin/plugin.json` with a kebab-case `name` matching the marketplace entry.
2. Put skill directories under `plugins/<plugin-id>/skills/`.
3. Add a `name`, `source`, and useful description to `.claude-plugin/marketplace.json`.
4. Ensure the entry's `source` points to the plugin directory and uses forward slashes.
5. Validate the marketplace in VS Code and, if available, with `claude plugin validate .`.
