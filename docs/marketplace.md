# Marketplace format

This starter uses a small JSON catalog so the repository can be extended without choosing a hosting platform or runtime.

## Root catalog

`marketplace.json` contains:

- `schemaVersion`: integer for the catalog format version.
- `name`: stable marketplace identifier.
- `description`: short summary.
- `plugins`: array of plugin references, each with a unique `id` and a repository-relative `path` to its manifest.

## Plugin manifest

Each plugin manifest (`plugins/<plugin-id>/plugin.json`) contains the plugin's `id`, display `name`, `version`, `description`, and a `skills` array. Each skill entry has a unique `id` and a repository-relative path to its `SKILL.md`.

The example files are the source of truth for the initial shape. Keep IDs unique and paths relative to the repository root. Update this document if the catalog format changes.

## Adding a plugin

1. Create a plugin directory and a `plugin.json` manifest.
2. Add or select skill directories under `skills/`.
3. List each skill in the plugin manifest.
4. Add the plugin manifest path to the root `marketplace.json`.
5. Check that JSON parses and all referenced files exist.
