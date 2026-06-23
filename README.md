# canary-mcp-bundle

A single Claude Code plugin that bundles a curated set of MCP servers, so
one install provisions all of them on any machine or in any project — a
portable "MCP hierarchy" you carry with you instead of re-adding servers
per project.

## What's bundled

| Server | Command | Purpose |
| ------ | ------- | ------- |
| `harness` | `harness-mcp` | harness engineering MCP tools |
| `playwright` | `npx @playwright/mcp@latest` | browser automation / E2E tooling |

Both are local **stdio** servers launched from `PATH`, so the plugin is
fully relocatable — no absolute paths and no secrets baked in.

## Prerequisites

The plugin only declares *how* to launch each server; the runtimes must
exist on the host:

- **`harness`** — `harness-mcp` must be installed and on `PATH`.
- **`playwright`** — Node.js with `npx` available (the package is fetched
  on first run via `@playwright/mcp@latest`).

## Install

This repo is both a plugin **and** a single-plugin marketplace.

```bash
# 1. Register the marketplace (local path or, once pushed, the GitHub repo)
/plugin marketplace add bri-stevenski/canary-mcp-bundle
#   or for local dev:
/plugin marketplace add /Users/bs/Github/canary-mcp-bundle

# 2. Install the plugin
/plugin install mcp-bundle@canary-mcp-bundle
```

After install, the servers start automatically. Verify with:

```bash
/mcp
```

You should see `mcp-bundle:harness` and `mcp-bundle:playwright` connected.
If you enable the plugin mid-session, run `/reload-plugins` to connect
them without restarting.

## Adding or removing servers

Edit [`.mcp.json`](.mcp.json) (the `mcpServers` map), bump `version` in
both [`.claude-plugin/plugin.json`](.claude-plugin/plugin.json) and
[`.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json), then
reinstall or `/reload-plugins`.

> **Not bundleable here:** claude.ai connectors (Gmail, Calendar,
> Atlassian, Notion, …) are OAuth connectors managed by claude.ai, and
> servers already provided by other plugins (e.g. `github`, `supabase`)
> should not be re-declared.

## Tool naming

Bundled tools are exposed as
`mcp__plugin_mcp-bundle_<server>__<tool>` — e.g.
`mcp__plugin_mcp-bundle_playwright__browser_navigate`.

## License

MIT
