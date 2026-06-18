# Obsidian Skill for Claude Code

A Claude Code skill that wraps the [Obsidian Local REST API](https://github.com/coddingtonbear/obsidian-local-rest-api) plugin, enabling AI-powered interaction with your Obsidian vault through both MCP tools and direct REST API calls.

## Features

- **Full MCP Tool Access** — 16 structured tools for reading, writing, searching, and organizing notes
- **REST API Integration** — Complete HTTP endpoint documentation for scripting and automation
- **Surgical Editing** — Patch specific headings, block references, or frontmatter fields without rewriting files
- **Search Power** — Full-text fuzzy search and structured JsonLogic queries against note metadata
- **Periodic Notes** — Work with daily, weekly, monthly, quarterly, and yearly notes
- **Command Execution** — Run any Obsidian command from Claude
- **Active File Context** — Operate on the note currently open in Obsidian

## Prerequisites

1. [Obsidian](https://obsidian.md) installed and a vault open
2. [Local REST API plugin](https://github.com/coddingtonbear/obsidian-local-rest-api) installed and enabled
3. API key from **Settings → Local REST API**

## Installation

### Option 1: Via `gh skill install` (Recommended)

```bash
gh skill install zxqcreations/obsidian-skill --scope user
```

### Option 2: Manual Installation

```bash
# Clone to global skills directory
git clone https://github.com/zxqcreations/obsidian-skill.git ~/.agents/skills/obsidian
```

### Option 3: Project-Scoped

```bash
gh skill install zxqcreations/obsidian-skill
```

## MCP Configuration

Add the Obsidian MCP server to Claude Code for full tool access:

```bash
claude mcp add --transport http --scope user obsidian \
  https://127.0.0.1:27124/mcp/ \
  --header "Authorization: Bearer YOUR_API_KEY"
```

Replace `YOUR_API_KEY` with the key from Obsidian → Settings → Local REST API.

## Quick Test

After installation, ask Claude:

- "List all my Obsidian vault files"
- "What tags do I have in my vault?"
- "Find notes about machine learning"
- "Add a task to today's daily note"
- "What's my currently open note?"

## File Structure

```
obsidian-skill/
├── SKILL.md                    # Main skill file (loaded by Claude)
├── references/
│   ├── search.md               # JsonLogic search patterns & recipes
│   └── patch-recipes.md        # Surgical editing operation recipes
└── README.md                   # This file
```

## Security

- Your API key stays in Obsidian's plugin settings — never commit it
- All traffic is localhost-only (127.0.0.1)
- HTTPS with self-signed certificate; HTTP fallback available for environments that can't trust custom certs
- The API key provides full vault access — treat it like a password

## License

MIT — see [LICENSE](LICENSE)

## Links

- [Local REST API Plugin](https://github.com/coddingtonbear/obsidian-local-rest-api) — the upstream plugin
- [Plugin Documentation](https://coddingtonbear.github.io/obsidian-local-rest-api/)
- [OpenAPI Specification](https://raw.githubusercontent.com/coddingtonbear/obsidian-local-rest-api/main/docs/openapi.yaml)
