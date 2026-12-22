# Agent Skills Marketplace

A starter repository for publishing agent plugins to VS Code's Agent Customizations marketplace. It uses the Claude Code marketplace layout, which VS Code supports for plugin marketplaces.

## What's here

- `.claude-plugin/marketplace.json` — the marketplace catalog and its plugin entries.
- `plugins/` — plugin packages and their metadata.
- `docs/` — authoring and publishing guidance.

## Try the example

The sample plugin is listed in the marketplace catalog and includes the `hello-world` skill. Read [the authoring guide](docs/authoring-skills.md) to create another skill, then [the marketplace guide](docs/marketplace.md) to add a plugin to the catalog.

To add this repository in VS Code, open the Agent Customizations editor, choose **Browse** → **Configure Marketplaces** → **Add Marketplace**, and enter this repository's Git URL. The marketplace index must remain at `.claude-plugin/marketplace.json` in the repository root.

This repository does not include a website, API, package manager, or automated validation yet.
