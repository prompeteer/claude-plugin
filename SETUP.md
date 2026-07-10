# Prompeteer Plugin Setup

Follow these steps after the plugin is installed or activated.

## 1. Authenticate with Prompeteer (first use)

The plugin bundles a remote MCP server (`prompeteer` → `https://prompeteer.ai/mcp`, streamable HTTP, stateless). It uses standard MCP OAuth — **no manual API key setup**; you sign in with your Prompeteer account.

- In Claude Code: run `/mcp`, select the `prompeteer` server, and choose **Authenticate**. A browser window opens for the Prompeteer sign-in; approve it and return.
- In Cowork: when prompted, authorize the Prompeteer connection.
- An unauthenticated server shows as "failed to connect" — that is the expected pre-auth state, not an error. Authenticate and it will connect.

## 2. Verify the connection

- Run `/mcp` and confirm `prompeteer` shows as connected.
- Confirm the tools (`generate_prompt`, `score_prompt`, `save_to_promptdrive`, `list_prompts`, `get_prompt`) are available.
- If tools don't appear after authenticating, restart the app — MCP servers connect at session start.

## 3. Run a smoke test

Try:

```
/prompeteer-generate Create a LinkedIn post about AI trends
```

A successful response returns an optimized prompt formatted with THE SEED methodology. Then try:

```
/prompeteer-score Write me a blog post about AI
```

which should return a PromptIQ score out of 100 with a 16-dimension breakdown.

## 4. Optional: enterprise configuration

- `PROMPETEER_API_KEY` environment variable enables enterprise API access (not required for standard features).
- For self-hosted deployments, point the server URL in `.claude-plugin/plugin.json` at your own dom