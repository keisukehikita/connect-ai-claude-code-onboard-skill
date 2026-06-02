# Connect AI — Claude Code Onboarding Skill

A [Claude Code](https://claude.com/claude-code) skill that walks an existing Claude Code user through connecting to **[CData Connect AI](https://cloud.cdata.com/)** — a managed MCP server that gives Claude live, governed SQL access to hundreds of business data sources (Salesforce, HubSpot, Jira, NetSuite, SAP, Snowflake, Google Analytics, and more).

The skill covers the full first-time flow:

1. Sign up for a Connect AI account
2. Register the Connect AI MCP server with Claude Code and authenticate it (Personal Access Token by default — the PAT never enters the AI session, it's run via a command in your own terminal; browser OAuth available as an alternative)
3. Connect a data source
4. Verify with a first query
5. Start querying business data in natural language

## Usage

Drop [`SKILL.md`](SKILL.md) into Claude Code (e.g. save it locally and ask Claude to read and follow it), then trigger it with a prompt like:

> Read SKILL.md and follow it to connect my Claude Code to CData Connect AI.

The skill assumes Claude Code is already installed and signed in — it starts at Connect AI sign-up.

## Reference

- Official docs: https://docs.cloud.cdata.com/en/Clients/ClaudeCode-Client
- Connect AI console: https://cloud.cdata.com/
- Connect AI MCP endpoint: `https://mcp.cloud.cdata.com/mcp`

---

_Material relating to CData Connect AI, published here for testing._
