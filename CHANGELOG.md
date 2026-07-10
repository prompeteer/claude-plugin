# Changelog

All notable changes to the Prompeteer Claude Code Plugin will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.1.0] - 2026-07-10

### Fixed
- **Critical**: MCP server configuration was missing the required `"type": "http"` field, causing the server config to silently fail schema validation — the Prompeteer MCP server never loaded and no tools were exposed. All five commands were non-functional as a result.
- Agent `prompt-engineer` was missing the required `name` frontmatter field and used an unrecognized `capabilities` field; both corrected.
- Agent description rewritten with explicit trigger conditions so automatic delegation works.
- Agent body rewritten as a proper system prompt (instructions to the agent) instead of first-person documentation.
- README installation instructions corrected (marketplace add syntax, team settings schema using `extraKnownMarketplaces` and `enabledPlugins`).

### Added
- `SETUP.md` with post-install OAuth authentication and verification steps (the server requires a Prompeteer account sign-in via standard MCP OAuth; docs previously implied no authentication).
- `argument-hint` frontmatter and explicit `$ARGUMENTS` handling in all five commands.
- Exact MCP tool references in each command (`generate_prompt`, `score_prompt`, `save_to_promptdrive`, `list_prompts`, `get_prompt`).
- Consistent "If the MCP tool is unavailable" error-handling section in every command with actionable recovery steps.
- `.claude-plugin/marketplace.json` so this repository can be added directly as a marketplace (`/plugin marketplace add prompeteer/claude-plugin`).
- `repository` field in plugin manifest.
- Troubleshooting section for silent MCP config validation failures.

## [1.0.0] - 2026-02-02

### Added
- Initial release of Prompeteer plugin for Claude Code
- Five slash commands for prompt engineering workflow:
  - `/prompeteer-generate` - Generate optimized prompts
  - `/prompeteer-score` - Evaluate prompt quality with PromptIQ
  - `/prompeteer-save` - Save prompts to PromptDrive
  - `/prompeteer-list` - Browse saved prompts
  - `/prompeteer-get` - Retrieve specific prompts
- Prompt Engineering Expert agent with THE SEED methodology
- MCP server integration for Prompeteer API access
- Support for 140+ AI platforms
- Comprehensive documentation and examples
- MIT License

### Features
- THE SEED (Context, Logic, Assumptions, Reasoning, Iteration) framework
- PromptIQ scoring across 16 quality dimensions
- PromptDrive vault for prompt library management
- Cross-platform prompt adaptation
- Automatic platform detection from user intent
- Context-aware prompt optimization

## [Unreleased]

### Planned
- Batch prompt generation
- Prompt versionin