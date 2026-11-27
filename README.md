# callsfor.me: phone calls for your AI

<img src="logo.png" width="64" align="right" alt="callsfor.me">

callsfor.me is a hosted remote MCP server that lets Claude, ChatGPT and other AI assistants make **real phone calls** and run errands by phone for you: book or move appointments, cancel subscriptions, chase refunds, book tables, get quotes, wait on hold.

You ask in the chat. A voice assistant calls in your name, says at the start that it is an AI calling on your behalf, gets it done within the limits you set, and your AI tells you what was agreed. If the other side insists on talking to you, the call is put through to your mobile.

- Website and guides: https://callsfor.me
- MCP endpoint: `https://callsfor.me/mcp` (streamable HTTP)
- MCP Registry: `me.callsfor/callsforme`

This repository holds the public docs and the registry entry. The server itself is hosted; there is nothing to install.

## Connect

**Claude** (web, desktop, mobile): Settings → Connectors → Add custom connector → `https://callsfor.me/mcp`. Sign in with your name and mobile; we call you once to confirm (say yes). Guide: https://callsfor.me/claude

**Claude Code**

```bash
claude mcp add --transport http callsforme https://callsfor.me/mcp
```

Then run `/mcp` and sign in.

**Cursor** (`~/.cursor/mcp.json`)

```json
{ "mcpServers": { "callsforme": { "url": "https://callsfor.me/mcp" } } }
```

**VS Code** with GitHub Copilot agent mode (`.vscode/mcp.json`)

```json
{ "servers": { "callsforme": { "type": "http", "url": "https://callsfor.me/mcp" } } }
```

**Gemini CLI** (`~/.gemini/settings.json`)

```json
{ "mcpServers": { "callsforme": { "httpUrl": "https://callsfor.me/mcp" } } }
```

**ChatGPT**: create a custom connector with the URL above and OAuth. Guide: https://callsfor.me/chatgpt

## Tools

| Tool | What it does |
| --- | --- |
| `call` | Places a real call. Arguments: `to`, `recipient` (business or person), `name`, `relation` (for a person), `objective`, `context` (the only facts the assistant may use), `constraints` (what it may accept). |
| `get_call` | Status and result: outcome, what was agreed, reference number, minutes used, what you still have to do. |
| `list_calls` | Recent calls. |
| `balance` | Minutes left and packs on sale. |
| `buy_minutes` | Returns a Stripe payment link. Nothing is charged until you pay on that page. |

## Where it calls

- United States and Canada (+1): businesses, in English.
- Spain (+34) and Mexico (+52): businesses and people, in Spanish. A private person is called only when you say who they are to you.
- Up to 25 minutes per call, hold included. 20 calls a day per account, 10 a day to one business number, 2 a day to one private number.

## Rules

- Every call opens with the AI disclosure.
- It never gives out an ID, card number or password; if one is needed, the call comes to you.
- No sales, debt collection or political calls. Anyone who asks not to be called again is never called again.

## Price

3 free minutes when you verify your mobile, then 30 minutes for $9 or 100 minutes for $25 (9 EUR and 25 EUR in Europe). Unanswered calls are free and minutes never expire. Details: https://callsfor.me/pricing

## Auth details

OAuth 2.1 authorization server on callsfor.me. Metadata at `/.well-known/oauth-protected-resource` and `/.well-known/oauth-authorization-server`, dynamic client registration (RFC 7591) at `/oauth/register`, Client ID Metadata Documents, PKCE S256 only, one-hour access tokens with rotating refresh tokens.

## Contact

hola@cuelga.es · [Terms](https://callsfor.me/terms) · [Privacy](https://callsfor.me/privacy)
