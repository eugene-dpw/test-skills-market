# Agent Plugins 1.0 package format

This guide describes the portable plugin package standard. Agent Plugins 1.0 defines how one plugin and its components are packaged; it does not define a marketplace catalog, registry, or repository layout.

## Package structure

Each plugin is an independent directory with one root-level `plugin.json` manifest. Skills are discovered from `skills/`.

```text
example-plugin/
  plugin.json
  skills/
    hello-world/
      SKILL.md
```

The manifest declares the canonical Agent Plugins schema identifier and a valid plugin name. Keep each plugin package self-contained.

## Components

Agent Plugins 1.0 defines portable skills and MCP server configuration. Skills use the Agent Skills format and live under `skills/<skill-name>/SKILL.md`. MCP configuration, when needed, lives in the root `mcp.json`. Client-specific functionality belongs under a reverse-domain extension namespace as defined by the standard.

## Multiple packages

Treat every plugin as a separate package directory with its own root `plugin.json`. The standard does not define nested plugin discovery. A directory containing another `plugin.json` inside a package is just package content unless a client-specific system separately registers it.

## Marketplace and registry formats

Agent Plugins 1.0 does not standardize how repositories list, search, or resolve packages. Those catalogs are defined separately by the registry or service that provides discovery.

## Adding a package here

1. Create a package directory under `plugins/`.
2. Add a root `plugin.json` that follows the Agent Plugins 1.0 manifest schema.
3. Add skills under `skills/` and optional MCP configuration at `mcp.json`.
4. Validate against the Agent Plugins 1.0 schema and test with each client you intend to support.
