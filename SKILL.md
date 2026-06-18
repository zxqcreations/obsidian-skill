---
name: obsidian
description: "Interact with an Obsidian vault via the Local REST API plugin — read, write, search, and organize notes through MCP tools or direct REST calls. Use this skill whenever the user wants to work with Obsidian notes, vaults, markdown files, periodic notes, frontmatter, tags, or needs to query/edit their second brain / knowledge base. Also trigger when the user mentions Obsidian, vault, note-taking, Zettelkasten, or wants to automate note creation, searching, or organization."
compatibility: "Requires Obsidian (https://obsidian.md) with the 'Local REST API' community plugin by coddingtonbear installed and enabled. The plugin provides both a REST API (https://127.0.0.1:27124) and a Streamable HTTP MCP server (https://127.0.0.1:27124/mcp/). An API key from Settings → Local REST API is required for all operations."
metadata:
  version: "1.0"
  skill-author: "zxqcreations"
  github: "https://github.com/zxqcreations/obsidian-skill"
---

# Obsidian Local REST API & MCP

This skill enables Claude to interact with your Obsidian vault through the [Local REST API plugin](https://github.com/coddingtonbear/obsidian-local-rest-api). The plugin exposes your vault over HTTPS with a built-in MCP server — giving AI agents direct, structured access to your notes, frontmatter, tags, periodic notes, and Obsidian commands.

## Prerequisites

1. **Obsidian** installed and a vault open
2. **Local REST API plugin** installed from Obsidian Community Plugins:
   - Open Settings → Community Plugins → Browse
   - Search "Local REST API" by coddingtonbear
   - Install and enable
3. **API Key** found at Settings → Local REST API (under the plugin's settings tab)
4. (Recommended) **Trust the self-signed certificate** — download from `https://127.0.0.1:27124/obsidian-local-rest-api.crt` and add to your OS trust store, OR enable the insecure HTTP endpoint in plugin settings (port 27123)

## Quick Setup: MCP Connection

The MCP server provides the richest experience — Claude can call tools directly without manual HTTP handling.

### Verify the server is running

```bash
curl -k https://127.0.0.1:27124/
# Should return: {"status":"ok", ...}
```

### Configure in Claude Code

Add the MCP server to your user-scoped config so it's available in every session:

```bash
claude mcp add --transport http --scope user obsidian \
  https://127.0.0.1:27124/mcp/ \
  --header "Authorization: Bearer YOUR_API_KEY"
```

Or add directly to `~/.claude/.mcp.json`:

```json
{
  "mcpServers": {
    "obsidian": {
      "type": "http",
      "url": "https://127.0.0.1:27124/mcp/",
      "headers": {
        "Authorization": "Bearer YOUR_API_KEY"
      }
    }
  }
}
```

If using the insecure HTTP endpoint (port 27123), change the URL to `http://127.0.0.1:27123/mcp/`.

### Verify MCP is working

After configuring, restart Claude Code. The obsidian MCP tools should appear in your available tools. You can test by asking Claude to list your vault files or tags.

---

## MCP Tools Reference

All 16 tools provided by the MCP server. Parameters marked with `?` are optional.

### File Operations

| Tool | Parameters | Description |
|------|-----------|-------------|
| `vault_list` | `path?` (string) | List files and subdirectories in a vault directory. Omit `path` for root. |
| `vault_read` | `path` (string) | Read a file's full content, frontmatter, tags, and filesystem stat. |
| `vault_write` | `path` (string), `content` (string) | Create or overwrite a vault file. Creates parent directories automatically. |
| `vault_append` | `path` (string), `content` (string) | Append content to the end of a vault file. |
| `vault_patch` | `path` (string), `operation` ("append"\|"prepend"\|"replace"), `target_type` ("heading"\|"block"\|"frontmatter"), `target` (string), `content` (string), `content_type?` ("text/plain"\|"application/json"), `create_target_if_missing?` (boolean) | Surgically modify a specific section of a note — a heading section, block reference, or frontmatter field. |
| `vault_delete` | `path` (string) | Delete a vault file. |
| `vault_move` | `path` (string), `new_path` (string) | Move/rename a vault file. |
| `vault_get_document_map` | `path` (string) | List all headings, block references, and frontmatter fields in a file — useful for discovering patch targets. |

### Navigation & Context

| Tool | Parameters | Description |
|------|-----------|-------------|
| `active_file_get_path` | _(none)_ | Return the vault path of the file currently open in Obsidian. Useful for "work on my current note" workflows. |
| `periodic_note_get_path` | `period` ("daily"\|"weekly"\|"monthly"\|"quarterly"\|"yearly") | Return the vault path of the current periodic note. |

### Search

| Tool | Parameters | Description |
|------|-----------|-------------|
| `search_simple` | `query` (string) | Full-text fuzzy search using Obsidian's built-in search engine. Returns matching file paths with scored context snippets. |
| `search_query` | `query` (object — JsonLogic expression) | Structured search using JsonLogic evaluated against each note's metadata (frontmatter, tags, path, content). Supports custom `glob` and `regexp` operators. See references/search.md for patterns. |

### Tags & Commands

| Tool | Parameters | Description |
|------|-----------|-------------|
| `tag_list` | _(none)_ | List all tags across the vault with usage counts. |
| `command_list` | _(none)_ | List all registered Obsidian commands (from core and plugins). |
| `command_execute` | `command_id` (string) | Execute an Obsidian command by its ID. Get IDs from `command_list`. |

### UI

| Tool | Parameters | Description |
|------|-----------|-------------|
| `open_file` | `path` (string), `new_leaf?` (boolean) | Open a file in the Obsidian UI. Set `new_leaf: true` to open in a new pane. |

### MCP Resources

| Resource URI | Description |
|-------------|-------------|
| `obsidian://local-rest-api/openapi.yaml` | Full OpenAPI 3.0 specification of the REST API. |

---

## REST API Reference

For scripting or when MCP is unavailable, use the REST API directly. Base URL: `https://127.0.0.1:27124` (or `http://127.0.0.1:27123` for HTTP).

All requests require: `Authorization: Bearer YOUR_API_KEY`

### Core Endpoints

| Method | Endpoint | Purpose |
|--------|----------|---------|
| GET | `/` | Server status and auth verification |
| GET | `/vault/{path}` | Read a file (Markdown rendered or raw) |
| PUT | `/vault/{path}` | Create or overwrite a file |
| POST | `/vault/{path}` | Create a file (fails if exists) |
| PATCH | `/vault/{path}` | Surgical edit via headers (see below) |
| DELETE | `/vault/{path}` | Delete a file |
| GET | `/active/` | Read the currently open file |
| PUT | `/active/` | Overwrite the currently open file |
| PATCH | `/active/` | Patch the currently open file |
| GET | `/periodic/{period}/` | Get today's periodic note |
| GET | `/periodic/{period}/{year}/{month}/{day}/` | Get a specific date's periodic note |
| POST | `/search/simple/` | Full-text search (query param: `?query=terms`) |
| POST | `/search/` | JsonLogic structured search |
| GET | `/commands/` | List all Obsidian commands |
| POST | `/commands/{commandId}/` | Execute a command |
| GET | `/tags/` | List all tags with counts |
| POST | `/open/{path}` | Open a file in Obsidian UI |

### PATCH Endpoint — Surgical Editing

Modify specific sections of a note without rewriting the entire file. Three target types:

**Modify content under a heading:**
```bash
curl -k -X PATCH "https://127.0.0.1:27124/vault/Projects/ideas.md" \
  -H "Authorization: Bearer $API_KEY" \
  -H "Operation: append" \
  -H "Target-Type: heading" \
  -H "Target: Project Ideas" \
  -H "Content-Type: text/markdown" \
  -d "- New idea: automated note linking"
```

**Modify a block reference:**
```bash
curl -k -X PATCH "https://127.0.0.1:27124/vault/daily.md" \
  -H "Authorization: Bearer $API_KEY" \
  -H "Operation: replace" \
  -H "Target-Type: block" \
  -H "Target: 2d9b4a" \
  -H "Content-Type: text/plain" \
  -d "Updated block content"
```

**Set a frontmatter field:**
```bash
curl -k -X PATCH "https://127.0.0.1:27124/vault/note.md" \
  -H "Authorization: Bearer $API_KEY" \
  -H "Operation: replace" \
  -H "Target-Type: frontmatter" \
  -H "Target: status" \
  -H "Content-Type: text/plain" \
  -d "published"
```

**Add a tag to frontmatter tags list:**
```bash
curl -k -X PATCH "https://127.0.0.1:27124/vault/note.md" \
  -H "Authorization: Bearer $API_KEY" \
  -H "Operation: append" \
  -H "Target-Type: frontmatter" \
  -H "Target: tags" \
  -H "Content-Type: application/json" \
  -H "Create-Target-If-Missing: true" \
  -d '["project/active"]'
```

### Content-Type Headers for GET Requests

Use `Accept` headers to control response format:

| Header | Effect |
|--------|--------|
| _(default)_ | Returns rendered Markdown as HTML |
| `Accept: text/markdown` | Returns raw Markdown source |
| `Accept: application/vnd.olrapi.note+json` | Returns structured JSON with content, frontmatter, tags, path, stat |
| `Accept: application/vnd.olrapi.document-map+json` | Returns headings, blocks, and frontmatter fields map |

### Searching with JsonLogic

POST to `/search/` with `Content-Type: application/vnd.olrapi.jsonlogic+json`. The query is evaluated against each note's JSON representation (frontmatter fields, tags array, path string, content string).

Custom operators beyond standard JsonLogic:
- `glob`: `{"glob": ["*.md", {"var": "path"}]}` — glob pattern matching
- `regexp`: `{"regexp": ["TODO", {"var": "content"}]}` — regex matching

Only non-falsy results are returned. See `references/search.md` for worked examples.

---

## Usage Patterns

### Pattern 1: "Work on my current note"

When the user says "add to this note" or "update what I'm looking at":

1. Call `active_file_get_path` to get the current file path
2. Call `vault_read` to get its content
3. Make changes via `vault_patch` or `vault_write`
4. Confirm the change

### Pattern 2: "Create today's daily note"

1. Call `periodic_note_get_path` with `period: "daily"` to get the path
2. Call `vault_read` to check if it already exists and see its content
3. If it doesn't exist, call `vault_write` with the initial content
4. If it exists, use `vault_patch` to add new sections

### Pattern 3: "Find notes about X"

1. Use `search_simple` for quick fuzzy search: `{"query": "machine learning"}`
2. For structured queries, use `search_query` with JsonLogic:
   ```json
   {"and": [
     {"glob": ["projects/*.md", {"var": "path"}]},
     {"in": ["ml", {"var": "tags"}]},
     {"==": [{"var": "status"}, "active"]}
   ]}
   ```

### Pattern 4: "Organize my tags"

1. Call `tag_list` to see all tags and their usage counts
2. Identify tags to consolidate or rename
3. Use `search_query` to find notes with specific tags
4. Use `vault_patch` to update frontmatter on affected notes

### Pattern 5: "Create a project note from a template"

1. Read a template file: `vault_read("Templates/project.md")`
2. Replace placeholders with actual values
3. `vault_write("Projects/new-project.md", content)`
4. `open_file("Projects/new-project.md")` to open it in Obsidian

### Pattern 6: "Add a task to my daily note"

1. `periodic_note_get_path({period: "daily"})` to find the note
2. `vault_get_document_map(path)` to find the "Tasks" heading
3. `vault_patch` with target_type "heading", target "Tasks", operation "append":
   ```
   - [ ] New task description
   ```

### Pattern 7: "Execute an Obsidian command"

1. `command_list` to find the command ID (e.g., `workspace:undo-close-pane`)
2. `command_execute({command_id: "workspace:undo-close-pane"})`

---

## Troubleshooting

### Connection refused / server not reachable
- Verify Obsidian is running and the plugin is enabled
- Check Settings → Local REST API that the server is started
- Try `curl -k https://127.0.0.1:27124/` to test

### TLS / certificate errors
- Option A: Download and trust the certificate from `https://127.0.0.1:27124/obsidian-local-rest-api.crt`
- Option B: Enable "Enable HTTP server" in plugin settings and use `http://127.0.0.1:27123/`
- Option C: Configure your HTTP client to skip TLS verification for localhost

### 401 Unauthorized
- Verify the API key from Settings → Local REST API
- Ensure the `Authorization: Bearer <key>` header is sent
- The API key changes if you regenerate it in settings

### 422 Unprocessable Entity on PATCH
- You sent both URL-embedded targets AND header-based targets — use only one method
- The target heading/block/frontmatter field doesn't exist — use `vault_get_document_map` to discover valid targets, or set `Create-Target-If-Missing: true`

### 404 Not Found
- Check the file path — paths are relative to the vault root
- For periodic notes, ensure the Periodic Notes plugin is installed
- Paths are case-sensitive on some platforms

### MCP tools not appearing in Claude Code
- Verify the MCP config is correct at `~/.claude/.mcp.json`
- Restart Claude Code after adding MCP config
- Run `claude mcp list` to verify the server is registered
- Check that the URL ends with `/mcp/` (trailing slash matters)

### Content not rendering as expected
- By default, GET returns rendered HTML. Use `Accept: text/markdown` for raw source
- When patching, the `Content-Type` header must match what you're sending (`text/plain`, `text/markdown`, or `application/json`)

---

## Security Notes

- **Never commit your API key.** The key is stored in Obsidian plugin settings; only reference it via environment variables or secure credential storage.
- The API key provides full read/write access to your entire vault — treat it like a password.
- The HTTPS certificate is self-signed — trusting it or using the HTTP fallback means traffic is localhost-only (127.0.0.1), so external network interception is not a concern.
- If you expose the API beyond localhost (not recommended), use a reverse proxy with proper TLS termination.
- Regenerate your API key periodically from Settings → Local REST API → Regenerate API Key.

---

## Further Reading

- `references/search.md` — JsonLogic search patterns and recipes
- `references/patch-recipes.md` — Common PATCH operation patterns
- [Plugin GitHub Repository](https://github.com/coddingtonbear/obsidian-local-rest-api)
- [Interactive API Documentation](https://coddingtonbear.github.io/obsidian-local-rest-api/)
- [Full OpenAPI Spec](https://raw.githubusercontent.com/coddingtonbear/obsidian-local-rest-api/main/docs/openapi.yaml)
