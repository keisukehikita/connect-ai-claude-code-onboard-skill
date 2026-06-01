---
name: claude-code-onboarding-skill
description: Use this skill when an existing Claude Code user wants to connect Claude Code to CData Connect AI for the first time — signing up for a Connect AI account, authenticating Claude Code to the Connect AI MCP server (via browser OAuth by default, with a Personal Access Token fallback), connecting a data source, and running a first query. Trigger phrases include "set me up with Connect AI", "connect Claude Code to Connect AI", "onboard me to Connect AI", "how do I use Connect AI in Claude Code", "I don't have a Connect AI account yet". Skip the steps about installing Claude Code or creating a Claude Code account — this audience already uses Claude Code.
version: 2.1.0
---

# Claude Code Onboarding Skill — Connect Claude Code to CData Connect AI

This skill walks an existing Claude Code user through everything needed to start using **CData Connect AI** — a managed MCP server that gives Claude live, contextual, governed SQL access to hundreds of business data sources (Salesforce, HubSpot, Jira, NetSuite, SAP, Snowflake, Google Analytics, and more).

The user is assumed to already have Claude Code installed and signed in. **Do not** walk them through installing the CLI, creating a Claude account, or running `npm install -g @anthropic-ai/claude-code`. Start at Connect AI sign-up.

**Auth model:** Connect AI's MCP endpoint is a fully OAuth-compliant resource (it advertises `WWW-Authenticate: Bearer` + protected-resource metadata, supports dynamic client registration, PKCE, and refresh tokens). The default path is therefore **browser-based OAuth** — Claude Code self-registers as a client and the user signs in through `cloud-login.cdata.com`, so **no secret ever lands in the chat transcript**. A **Personal Access Token (PAT) + Basic-auth** path is kept as a fallback for surfaces with no interactive browser (headless, sandboxed, or remote Claude Code).

**Flow order:** Because OAuth authenticates the *user*, not a specific dataset, Claude Code can be wired up immediately after sign-up — before any data source exists. So the order is: sign up → **connect Claude Code to Connect AI** → connect a data source → verify. (Authenticating with zero data sources is fine; `getCatalogs` simply returns empty until a source is added.)

## Delivery style

Walk the user through the steps **one at a time** — never dump them all at once. After each step, end with exactly one line:

> Reply **next** when done — or tell me what went wrong.

Keep it identical every step so the user only has to remember one word. Do not ask multi-part questions, do not list optional details to report, do not offer alternative reply phrasings — that defeats the purpose. The exceptions are Step 0 (state detection, a multi-choice question), Step 1 (where it can help to ask which sign-up method the user picked), and the **PAT fallback inside Step 2** (where the user must paste their `username:PAT` rather than reply `next`).

**Do not** give a time estimate up front (e.g. "this takes ~10–15 minutes"). Time guesses can put users off before they start, and the actual time varies wildly depending on which data source they connect.

## When this skill applies

Activate when the user:
- Asks to be onboarded to Connect AI, or to wire Connect AI into Claude Code
- Mentions they don't yet have a Connect AI account
- Asks how to query their business data (CRM, ERP, support, analytics, databases) from Claude Code
- References the docs page `docs.cloud.cdata.com/en/Clients/ClaudeCode-Client`

## What the user will accomplish

By the end of this skill, the user will have:
1. A Connect AI account
2. The Connect AI MCP server registered with Claude Code and authenticated (OAuth by default; PAT fallback if needed)
3. At least one data source connected inside Connect AI
4. A verified first query against their data

---

## Step 0 — Detect what the user already has, then jump to the right step

Before walking through anything, ask one question to find out where the user already is. Use the `AskUserQuestion` tool (or the equivalent in your harness) so the answers are mutually exclusive. The four states and where each one starts:

| Answer | Start at |
|---|---|
| "I'm completely new to Connect AI" | Step 1 |
| "I have a Connect AI account but Claude Code isn't connected to it yet" | Step 2 |
| "Claude Code is already connected to Connect AI, but I have no data source" | Step 3 |
| "I already have a Personal Access Token I want to reuse" | Step 2 → PAT fallback |

Phrase the question conversationally — e.g. *"Before we start, which of these matches you right now?"* — and route the user to the matching step. Do not walk anyone through steps they have already completed; skipping ahead is the whole point of asking. If the user gives an answer that doesn't cleanly map, default to the earlier of the two relevant steps so nothing important is skipped.

---

## Step 1 — Sign up for CData Connect AI

The user does not have an account yet. **Open the sign-up page for them automatically** rather than asking them to navigate there — they should not have to copy-paste a URL. Launch it with the platform-appropriate command before listing the rest of the steps:

- Windows (PowerShell): `Start-Process "https://cloud-login.cdata.com/u/signup"`
- macOS: `open "https://cloud-login.cdata.com/u/signup"`
- Linux: `xdg-open "https://cloud-login.cdata.com/u/signup"`

If the command fails (headless/sandboxed environment with no browser), fall back to telling the user to open the URL manually. Then direct them as follows:

1. The sign-up page (**https://cloud-login.cdata.com/u/signup**) should now be open in your browser — if it didn't pop up, open it manually.
2. Sign up using either:
   - **Email + name + password** — enter the user's email address and name, set a password, then submit, or
   - **SSO** — click the **LinkedIn**, **Microsoft**, or **Google** button and authorize (no password is set on the CData side; the SSO provider handles auth).
3. **Verify the email address** — this is a required prerequisite. CData sends a confirmation email; click the link inside before continuing. Sign-up is not complete until the address is verified.
4. Sign in to the Connect AI console at **https://cloud.cdata.com/**.

If the user already has a CData Cloud / Connect Cloud account, that same account works — they can sign in directly without re-registering.

## Step 2 — Connect Claude Code to Connect AI (register the MCP server and authenticate)

Wire Claude Code to Connect AI now, before any data source exists — OAuth authenticates the user, so it works with an empty account. The **default path is OAuth**: no secret is pasted, nothing sensitive hits the transcript. Use the **PAT fallback** (further down) only when an interactive browser isn't available or the user explicitly wants to reuse a PAT.

First, confirm Claude can reach the user's `claude` CLI:
```bash
claude --version
```
- **Succeeds** with a version string → continue with the OAuth path below.
- **Fails** (`claude` not found, or the Bash tool is sandboxed without access to the user's CLI) → you can't run the command for them; hand them the ready-to-paste registration command from the **"Can't reach the CLI" note** at the end of this step, then proceed with whichever auth path fits.

### OAuth path (default)

1. Register the server (no credential header — Connect AI will drive OAuth):
   ```bash
   claude mcp add --transport http connectmcp https://mcp.cloud.cdata.com/mcp
   ```
   Confirm the CLI prints `Added http MCP server connectmcp` or similar.

2. Tell the user to **restart Claude Code** so the new server loads, then authenticate it:
   - Run **`/mcp`** in Claude Code, select **connectmcp**, and choose **Authenticate**.
   - A browser opens to **`cloud-login.cdata.com`**. Sign in / approve. The localhost callback completes automatically and Claude Code stores the token (it refreshes itself via `offline_access` — no re-auth every session).

   The OAuth click-through happens inside the user's interactive Claude Code session — Claude cannot perform it through the Bash tool. Claude's job is to run the `claude mcp add` registration and then route the user through `/mcp` → Authenticate.

3. Because registering + authenticating requires a restart, the skill conversation ends here for this session. Tell the user that after they've restarted and signed in, they should **re-invoke this skill** — Step 0 will route them to Step 3 (connect a data source).

### PAT fallback (no interactive browser, or reusing an existing PAT)

Use this when OAuth can't run — headless/sandboxed/remote surfaces with no browser — or when the user routed here from Step 0 with a PAT to reuse.

**Generate the PAT** (skip if reusing one): use the purpose-built flow under **Integrations → Claude Code → Connect** — not the raw Settings page.
1. **Integrations → Claude Code → Connect** opens a modal showing the **MCP Endpoint** (`https://mcp.cloud.cdata.com/mcp`), your **Username** (your email), and a **[+ Create PAT]** button.
2. Click **[+ Create PAT]**, name the token, **Create**, and copy it immediately — the console will not show it again. Treat it like a password.

**Register with Basic auth:**
1. Ask the user to paste their **username and PAT on a single line**, separated by a colon:
   ```
   you@example.com:abc123def456
   ```
   Warn them the PAT is sensitive: it will land in the chat transcript. Recommend they revoke + recreate it after this step if it's a real one (throwaway test PAT → no action needed).
2. Register, doing the Base64 encoding inline so neither the raw PAT nor the encoded credential is ever written to disk. Single-quote the argument to prevent shell expansion:
   ```bash
   CRED=$(printf '%s' 'USERNAME:PAT' | base64 -w 0)
   claude mcp add --transport http connectmcp https://mcp.cloud.cdata.com/mcp --header "Authorization: Basic $CRED"
   ```
   Replace `USERNAME:PAT` with the literal value the user pasted. Do not echo the credential back.
3. Confirm `Added http MCP server connectmcp`, then tell the user to **restart Claude Code** so the new tools load. No `/mcp` authenticate step is needed on this path — the header carries the credential.

### "Can't reach the CLI" note

If `claude --version` failed, Claude can't run the command for the user. Hand them the registration command to paste into any terminal where `claude` is on PATH (PowerShell, cmd, Windows Terminal, Git Bash, bash, zsh, macOS Terminal, iTerm2, etc.):

- OAuth path:
  ```
  claude mcp add --transport http connectmcp https://mcp.cloud.cdata.com/mcp
  ```
  then restart Claude Code and run `/mcp` → connectmcp → Authenticate.
- PAT path — compute the Base64 silently, then hand them one ready-to-paste block:
  ```bash
  printf '%s' 'USERNAME:PAT' | base64 -w 0
  ```
  ```
  claude mcp add --transport http connectmcp https://mcp.cloud.cdata.com/mcp --header "Authorization: Basic <BASE64>"
  ```
  then restart Claude Code.

## Step 3 — Connect a data source

Now give Claude something to query. **Open the connection picker for them automatically** — the same way Step 1 opens the sign-up page. Deep-link directly to the "Select Connection" page so they don't have to hunt through the nav:

- Windows (PowerShell): `Start-Process "https://cloud.cdata.com/connections/SelectConnection"`
- macOS: `open "https://cloud.cdata.com/connections/SelectConnection"`
- Linux: `xdg-open "https://cloud.cdata.com/connections/SelectConnection"`

If the launch fails (headless/sandboxed), tell the user to open **https://cloud.cdata.com/connections/SelectConnection** manually (equivalent to **Connections → Add Connection** in the left nav). Then:

1. The connection picker (**https://cloud.cdata.com/connections/SelectConnection**) should now be open — if it didn't pop up, open it manually.
2. Pick the connector for the data source the user wants Claude to reach (Salesforce, HubSpot, Jira, Snowflake, Postgres, Google Analytics, etc. — hundreds available).
3. Complete the auth flow for that source (usually OAuth — click **Authorize** and sign in to the source system) and **Save & Test**.
4. Confirm the connection shows a green/"Connected" status.

Tip: encourage the user to start with one source they know well — it makes the first Claude query meaningful.

> Note: per-connector deep-linking (jump straight to a specific connector's config page) is not yet supported by the Connect AI UI — `SelectConnection` is the deepest stable link. Revisit if/when the UI exposes per-connector URLs.

## Step 4 — Verify the connection (Claude runs the check, not the user)

Do not ask the user to type a verification query. Run the check yourself by calling the Connect AI MCP `getCatalogs` tool directly, then show the result formatted as a small table.

By this point the user has registered + authenticated (Step 2) and restarted, so the **connectmcp** server should already be loaded in the session. Just call `getCatalogs` and show the result.

- If it's still not loaded (the user reached here without restarting after Step 2), tell them to **restart Claude Code**, finish the `/mcp` authenticate if they haven't, then re-invoke this skill at "Step 4 — verify."
- When the check succeeds, show the catalogs as a compact table (catalog name, source, permissions) and explicitly state the connection is verified end-to-end.
- If `getCatalogs` returns empty, auth works but no data sources are connected — route the user back to Step 3.
- If `getCatalogs` fails with a 401 / auth error, follow the Troubleshooting section.

## Step 5 — You're connected — start talking to your data

This is the closing step. Make three things unmistakable:

1. **The onboarding process is done.** No more configuration is required. Connect AI is wired into Claude Code and ready to use.
2. **The user can now talk to their business data in natural language** — no SQL, no exports, no copy-paste between dashboards. Connect AI handles the SQL translation, governance, and result shaping; Claude handles the conversation.
3. **More sources can be added anytime** by repeating Step 3 in the Connect AI console. Every additional source becomes immediately queryable from Claude Code, and Claude can **join and query across sources** in a single question (e.g. Salesforce opportunities + Jira tickets in one prompt).

Then suggest one or two starter queries that match the catalogs the user actually connected — pick from whichever of these apply:

- Salesforce → *"Top 10 open opportunities by amount."*
- Jira → *"Open bugs assigned to me, sorted by priority."*
- Google Analytics → *"Top 20 landing pages by sessions over the last 7 days."*
- Asana → *"Tasks due this week across all projects."*
- Confluence → *"Most recently updated pages."*
- HubSpot → *"How many MQLs did we generate last month, by source?"*
- Snowflake / Postgres → *"Describe the `orders` table and give me row counts by month."*

End the skill there. Do not add another `Reply **next**` prompt — there's nothing after this.

---

## Troubleshooting

- **OAuth browser flow doesn't open / no browser available** → the surface is headless or sandboxed. Switch to the **PAT fallback** in Step 2.
- **OAuth completes but tools still don't appear** → restart Claude Code; newly-authenticated MCP servers load on session start. Re-check with `/mcp` that **connectmcp** shows as authenticated.
- **401 / auth errors when listing catalogs (PAT path)** → re-check the Base64 string. Common mistakes: encoding `PAT:email` instead of `email:PAT`, including a trailing newline, or wrapping the PAT in quotes before encoding.
- **401 / auth errors (OAuth path)** → the token may have expired or been revoked; run `/mcp` → connectmcp → Authenticate again.
- **Empty catalog list** → auth works but no data sources are connected yet. Go back to Step 3.
- **`claude mcp add` not found** → the user's `claude` CLI may be outdated. Have them run `claude --version` and update if needed. (Do *not* walk them through reinstalling unless they ask.)
- **Server registered but Claude doesn't call its tools** → restart the Claude Code session so the new MCP server is loaded.
- **PAT lost** → it cannot be recovered; revoke it in **Settings → Personal Access Tokens** and generate a new one, then re-run the Step 2 PAT fallback to re-register.

## Reference

- Official docs: https://docs.cloud.cdata.com/en/Clients/ClaudeCode-Client
- Connect AI MCP endpoint: `https://mcp.cloud.cdata.com/mcp`
- Connect AI console: https://cloud.cdata.com/
- OAuth metadata (for reference): protected-resource at `https://mcp.cloud.cdata.com/.well-known/oauth-protected-resource`; authorization server `https://cloud-login.cdata.com/` (authorize `/authorize`, token `/oauth/token`, dynamic registration `https://mcp.cloud.cdata.com/register`).
