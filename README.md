# Prompeteer Plugin for Claude Code & Cowork

Transform your prompt engineering workflow with Prompeteer's contextual AI platform, integrated directly into Claude Code and Claude Cowork.

## 🎯 What is Prompeteer?

Prompeteer is a contextual AI platform that transforms simple ideas into expert-level prompts for all top AI platforms, apps and models using THE SEED (Context, Logic, Assumptions, Reasoning, Iteration) methodology.

**Tagline**: *Contextual AI for Everyone*

## ✨ Features

### Slash Commands

- **`/prompeteer-generate`** - Generate optimized prompts using THE SEED engine
- **`/prompeteer-score`** - Evaluate prompt quality with PromptIQ (16 dimensions)
- **`/prompeteer-save`** - Store prompts in your PromptDrive vault
- **`/prompeteer-list`** - Browse and search your saved prompts
- **`/prompeteer-get`** - Retrieve specific prompts by ID

### Specialized Agent

- **prompt-engineer** - Autonomous agent for prompt optimization, debugging, and multi-platform adaptation

### MCP Integration

Direct access to Prompeteer's API through the Model Context Protocol server at `https://prompeteer.ai/mcp` (streamable HTTP transport). The plugin ships the required `"type": "http"` configuration — no manual setup needed.

On first use you'll be prompted to **sign in with your Prompeteer account** (OAuth 2.0 with PKCE — no manual API keys). In Claude Code, run `/mcp`, select `prompeteer`, and choose **Authenticate**.

## 🚀 Installation

### Claude Code

```bash
# Add the Prompeteer marketplace (this repo)
/plugin marketplace add prompeteer/claude-plugin

# Install the plugin
/plugin install prompeteer@prompeteer-marketplace
```

Or from a local clone:

```bash
git clone https://github.com/prompeteer/claude-plugin.git
/plugin marketplace add ./claude-plugin
/plugin install prompeteer@prompeteer-marketplace
```

### Claude Cowork

Install the packaged `prompeteer.plugin` file, or add the marketplace in Settings → Capabilities.

### Team Installation (Claude Code)

Add to your repository's `.claude/settings.json` so the plugin is available to the whole team:

```json
{
  "extraKnownMarketplaces": {
    "prompeteer-marketplace": {
      "source": {
        "source": "github",
        "repo": "prompeteer/claude-plugin"
      }
    }
  },
  "enabledPlugins": {
    "prompeteer@prompeteer-marketplace": true
  }
}
```

## 📖 Usage

### Quick Start

1. **Generate an optimized prompt**:
   ```
   /prompeteer-generate Create a technical blog post about GraphQL best practices
   ```

2. **Score your existing prompt**:
   ```
   /prompeteer-score Write a function to process user data
   ```

3. **Save a prompt for reuse**:
   ```
   /prompeteer-save --title "API Documentation Writer" --category coding [your prompt]
   ```

4. **Browse your library**:
   ```
   /prompeteer-list --search "technical writing"
   ```

### Platform-Specific Examples

**For Image Generation (Midjourney)**:
```
/prompeteer-generate A cyberpunk cityscape for Midjourney
```

**For Social Media (LinkedIn)**:
```
/prompeteer-generate LinkedIn post announcing our AI product launch
```

**For Code Generation (Cursor)**:
```
/prompeteer-generate Python script to analyze CSV files for Cursor
```

### Using the Prompt Engineering Agent

The `prompt-engineer` agent activates automatically when you need prompt expertise:

```
Claude, help me optimize this prompt for better results...
```

Or invoke directly via `/agents` → "prompt-engineer".

## 🎓 THE SEED Methodology

Prompeteer uses THE SEED framework for prompt optimization:

- **Context**: Background and scenario framing
- **Logic**: Clear reasoning pathways
- **Assumptions**: Explicit knowledge statements
- **Reasoning**: Step-by-step breakdowns
- **Iteration**: Feedback and refinement loops

## 📊 PromptIQ Scoring

Prompts are evaluated across 16 dimensions:

1. Clarity & Specificity
2. Context & Background
3. Output Format & Structure
4. Constraints & Boundaries
5. Examples & Demonstrations
6. Error Handling
7. Edge Cases
8. Token Efficiency
9. Platform Optimization
10. Reasoning Chain Quality
11. Ambiguity Resolution
12. Completeness
13. Actionability
14. Scalability
15. Maintainability
16. User Intent Alignment

## 🔧 Configuration

### MCP Server Settings

The plugin connects to the Prompeteer MCP server automatically. The server operates in stateless mode over streamable HTTP and uses standard MCP OAuth (authorization code + PKCE, dynamic client registration) — your client handles the sign-in flow; no keys to copy.

For custom MCP server URL (enterprise deployments), edit `.claude-plugin/plugin.json`:
```json
{
  "mcpServers": {
    "prompeteer": {
      "type": "http",
      "url": "https://your-custom-domain.com/mcp"
    }
  }
}
```

> **Note**: The `"type": "http"` field is required. Without it, the MCP server configuration silently fails validation and the server never loads.

### Environment Variables

- `PROMPETEER_API_KEY` - For enterprise API access (optional)

## 🌐 Supported Platforms

All top AI platforms, apps and models including:

**Conversational AI**: Claude, ChatGPT, Gemini, Perplexity, Pi, Inflection, Poe  
**Image Generation**: Midjourney, DALL-E, Stable Diffusion, Leonardo, Ideogram  
**Video**: Runway, Pika, Sora, Gen-2  
**Music**: Suno, Udio, MusicGen  
**Code**: Cursor, GitHub Copilot, Replit, CodeGPT, Codeium  
**Social Media**: LinkedIn, Twitter, Instagram, Facebook  
**Business**: HubSpot, Salesforce, Notion AI, ClickUp  

...and many more

## 🆘 Troubleshooting

### MCP tools not appearing (most common)
1. Run `/mcp` and check the `prompeteer` server status
2. If it shows "needs authentication" or "failed to connect", select the server and choose **Authenticate** to complete the OAuth sign-in
3. Verify the plugin is enabled: `/plugin` → "Manage Plugins"
4. Restart Claude Code / Cowork after installing or updating
5. If you edited `plugin.json`, confirm the server entry includes `"type": "http"` — configs with only a `url` are silently rejected

### Plugin not loading
```bash
claude --debug
# Check for errors in plugin loading
```

### Commands not appearing
```bash
/help
# Verify prompeteer commands are listed
```

### MCP connection issues
- Verify internet connection
- The server should respond at https://prompeteer.ai/mcp (GET returns "Method not allowed" — this is correct; MCP uses POST)
-