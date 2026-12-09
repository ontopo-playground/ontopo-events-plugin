# Ontopo Events plugin

Run a venue's planned events from your AI agent: find what waits for the venue, build the order, send the offer, write to the customer on WhatsApp, record payments and close the event.

The plugin bundles:

- **The Ontopo Events MCP server** (hosted): `https://events-production-30814bbe.up.railway.app/mcp`
- **The `events-coordinator` skill**: the rules the backend enforces and which tool fits which job, so the agent gets it right the first time.
- **`/events-test`** (Claude Code): walks through every tool and reports what worked.

Access is invite only. The first time a tool is used, the agent opens the Events app in your browser: sign in, read what it asks for and choose **Connect**. The agent then works as you, with your role. "Connected agents" in the app's user menu shows it and disconnects it.

## Claude Code

```
/plugin marketplace add ontopo-playground/ontopo-events-plugin
/plugin install ontopo-events@ontopo-playground
```

Then run `/mcp`, choose `ontopo-events` and authenticate. Start a new session if the tools don't appear.

## Codex

Needs a Codex version with plugins (`codex plugin --help`).

```bash
codex plugin marketplace add ontopo-playground/ontopo-events-plugin
```

```bash
codex plugin add ontopo-events@ontopo-playground
```

Sign in when Codex asks, or run `codex mcp login ontopo-events`.

## Claude (web and desktop) and ChatGPT

These clients take the server, not the plugin. Add a custom connector with the URL `https://events-production-30814bbe.up.railway.app/mcp` and choose **Connect**. The skill isn't loaded there; the tools' own descriptions carry the rules.

## Layout

```
.claude-plugin/plugin.json        Claude Code manifest
.claude-plugin/marketplace.json   marketplace (read by Claude Code and Codex)
.codex-plugin/plugin.json         Codex manifest
.mcp.json                         the hosted server (read by both)
skills/events-coordinator/        the skill (Agent Skills format)
commands/events-test.md           Claude Code command
```

The server's code lives in the private `ontopo-playground/ontopo-events` repo (`mcp/`). When its tools or rules change, update `skills/events-coordinator/` and bump `version` in both manifests.
