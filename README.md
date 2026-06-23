# canary-mcp-bundle

A single Claude Code plugin that bundles a curated set of MCP servers, so
one install provisions all of them on any machine or in any project — a
portable "MCP hierarchy" you carry with you instead of re-adding servers
per project.

## What's bundled

| Server | Command | Purpose |
| ------ | ------- | ------- |
| `canary` | `canary-mcp` | canary test-automation MCP tools |
| `harness` | `harness-mcp` | harness engineering MCP tools |
| `playwright` | `npx @playwright/mcp@latest` | browser automation / E2E tooling |
| `context7` | `npx -y @upstash/context7-mcp` | up-to-date library docs / code examples |

All are local **stdio** servers launched from `PATH`, so the plugin is
fully relocatable — no absolute paths and no secrets baked in. The keys are
ordered by how often they're reached for; note that Claude Code loads every
server in the map at once, so the order is for readability, not runtime
priority.

## Prerequisites

The plugin only declares *how* to launch each server; the runtimes must
exist on the host:

- **`canary`** — `canary-mcp` must be installed and on `PATH`.
- **`harness`** — `harness-mcp` must be installed and on `PATH`.
- **`playwright`** — Node.js with `npx` available (the package is fetched
  on first run via `@playwright/mcp@latest`).
- **`context7`** — Node.js with `npx` available. Works keyless on the free
  tier; for higher rate limits add `"--api-key", "${CONTEXT7_API_KEY}"` to
  its `args` in [`.mcp.json`](.mcp.json) and export `CONTEXT7_API_KEY`.

## Companion plugins (not MCP servers)

Some tools you may want alongside this bundle are distributed as **Claude
Code plugins**, not MCP servers, so they can't live in `.mcp.json`. Install
them separately:

- **superpowers** — the obra/Jesse Vincent agentic skills framework:

  ```bash
  /plugin install superpowers@claude-plugins-official
  ```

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

## Security / supply-chain trust

`playwright` and `context7` launch via `npx` against the **`@latest`**
(unpinned) package. This is a deliberate choice for always-current tools,
and it carries a trust assumption: **each launch fetches and executes
whatever the npm registry currently serves** for those packages. A
compromised or malicious release would run locally with your privileges.

If you want deterministic, vetted installs instead, pin exact versions in
[`.mcp.json`](.mcp.json) and bump them intentionally:

```json
"playwright": { "command": "npx", "args": ["@playwright/mcp@0.0.76"] },
"context7":   { "command": "npx", "args": ["-y", "@upstash/context7-mcp@3.2.2"] }
```

`canary` and `harness` run from binaries already on your `PATH`, so their
trust boundary is your own machine setup, not the registry.

## Tool naming

Bundled tools are exposed as
`mcp__plugin_mcp-bundle_<server>__<tool>` — e.g.
`mcp__plugin_mcp-bundle_playwright__browser_navigate`.

## License

MIT
