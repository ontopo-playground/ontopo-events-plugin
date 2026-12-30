# Spots Events plugin

Run a venue's planned events from your AI agent: match a new request to the place and space that fit it, find what waits for the venue, build the order, send the offer, write to the customer on WhatsApp, record payments and close the event. The agent can also set up places, spaces, the catalog and event types, once an owner allows it.

The plugin bundles:

- **The Spots Events MCP server** (hosted): `https://events-production-30814bbe.up.railway.app/mcp`
- **The `events-coordinator` skill**: the rules the backend enforces and which tool fits which job, so the agent gets it right the first time.
- **`/events-test`** (Claude Code): walks through every tool and reports what worked.

Access is invite only. The first time a tool is used, the agent opens the Events app in your browser: sign in, read what it asks for and choose **Connect**. The agent then works as you, with your role, in every place you work in. "Connected agents" in the app's user menu shows it and disconnects it. The same screen has two switches, for settings and for the team: while they are off, the agent runs events but cannot touch the venue's settings or its people.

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

The server's code lives in the private `ontopo-playground/ontopo-events` repo (`mcp/`).

## Releasing

Tools come live from the hosted server: a tool deployed there reaches every agent on its next session, with no plugin release. Everything in this repo (the skill, the command, the manifests, the server address) reaches users only through a new version, because Claude Code and Codex cache installs by version.

1. Deploy the server first, compatible with the current skill: add a tool before the skill mentions it; remove one only after the skill stops using it.
2. Change the plugin and bump `version` in both `.claude-plugin/plugin.json` and `.codex-plugin/plugin.json` (same value).
3. Push. The **Release check** workflow fails if the two versions differ, or if `skills/`, `commands/`, `.mcp.json` or a manifest changed without a bump. Run it locally with `bash scripts/check-release.sh origin/main`.

Users then update:

- Claude Code: `claude plugin marketplace update ontopo-playground`, then `claude plugin update ontopo-events@ontopo-playground`, and restart. Or switch on auto-update for the marketplace in `/plugin` → Marketplaces.
- Codex: `codex plugin marketplace upgrade ontopo-playground`, then `codex plugin add ontopo-events@ontopo-playground`.
