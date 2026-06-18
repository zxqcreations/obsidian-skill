# PATCH Operation Recipes

The PATCH method (via `vault_patch` MCP tool or `PATCH /vault/{path}` REST endpoint) surgically modifies specific sections of a note without rewriting the entire file.

## Operation Types

| Operation | Behavior |
|-----------|----------|
| `append` | Add content after the target section |
| `prepend` | Add content before the target section |
| `replace` | Replace the target section entirely |

## Target Types

### 1. Heading (`target_type: "heading"`)

Target a section under a Markdown heading. Nested headings use `::` as separator.

**Note:** The heading line itself is NOT part of the section content. Operations act on the body text under the heading.

```yaml
# File: daily/2026-06-19.md
## Tasks
- [ ] Buy groceries
- [ ] Call dentist

## Notes
Meeting at 3pm about the project.
```

**Append a task:**
```json
{
  "path": "daily/2026-06-19.md",
  "operation": "append",
  "target_type": "heading",
  "target": "Tasks",
  "content": "- [ ] Review PR #42",
  "content_type": "text/markdown"
}
```

**Replace all content under a heading:**
```json
{
  "path": "daily/2026-06-19.md",
  "operation": "replace",
  "target_type": "heading",
  "target": "Notes",
  "content": "Meeting rescheduled to 4pm.\n\nPrepare slides for Friday.",
  "content_type": "text/markdown"
}
```

**Target nested headings:**
```json
{
  "path": "Projects/roadmap.md",
  "operation": "append",
  "target_type": "heading",
  "target": "Q3::July::Week 3",
  "content": "- Deploy v2.1 to staging",
  "content_type": "text/markdown"
}
```

### 2. Block Reference (`target_type: "block"`)

Target a specific block by its ID. Use `vault_get_document_map` to discover block IDs in a file.

```json
{
  "path": "notes/ideas.md",
  "operation": "replace",
  "target_type": "block",
  "target": "2d9b4a",
  "content": "Updated idea: build a CLI tool instead of a web app",
  "content_type": "text/markdown"
}
```

**Table manipulation via block reference:**

When the target block is a table, sending JSON lets you manipulate rows:

```json
{
  "path": "data/expenses.md",
  "operation": "append",
  "target_type": "block",
  "target": "2c7cfa",
  "content": [["Chicago, IL", "16", "$240"]],
  "content_type": "application/json"
}
```

- `append`: adds rows after the last row
- `prepend`: adds rows right below the table header
- `replace`: replaces all rows except the header

### 3. Frontmatter (`target_type: "frontmatter"`)

Modify YAML frontmatter fields directly.

**Set a scalar field:**
```json
{
  "path": "Projects/my-project.md",
  "operation": "replace",
  "target_type": "frontmatter",
  "target": "status",
  "content": "archived",
  "content_type": "text/plain"
}
```

**Set a numeric field:**
```json
{
  "path": "Projects/my-project.md",
  "operation": "replace",
  "target_type": "frontmatter",
  "target": "priority",
  "content": "1",
  "content_type": "text/plain"
}
```

**Add a tag to a tags list (merges intelligently):**
```json
{
  "path": "Projects/my-project.md",
  "operation": "append",
  "target_type": "frontmatter",
  "target": "tags",
  "content": ["project/active"],
  "content_type": "application/json",
  "create_target_if_missing": true
}
```

**Remove a tag from a tags list:**
There's no dedicated "remove" operation. Read the current tags, filter client-side, then replace:

```json
{
  "path": "Projects/my-project.md",
  "operation": "replace",
  "target_type": "frontmatter",
  "target": "tags",
  "content": ["project/inactive", "reference"],
  "content_type": "application/json"
}
```

**Create a field if it doesn't exist:**
```json
{
  "path": "Projects/my-project.md",
  "operation": "replace",
  "target_type": "frontmatter",
  "target": "reviewed_by",
  "content": "Alice",
  "content_type": "text/plain",
  "create_target_if_missing": true
}
```

## Common Recipes

### Recipe: Add a daily log entry

```json
{
  "path": "daily/2026-06-19.md",
  "operation": "append",
  "target_type": "heading",
  "target": "Log",
  "content": "\n**14:30** — Reviewed Q3 roadmap. Decided to prioritize performance improvements.",
  "content_type": "text/markdown"
}
```

### Recipe: Update a project's status and add a note

Step 1 — update frontmatter:
```json
{
  "path": "Projects/my-project.md",
  "operation": "replace",
  "target_type": "frontmatter",
  "target": "status",
  "content": "completed",
  "content_type": "text/plain"
}
```

Step 2 — append to the "Updates" heading:
```json
{
  "path": "Projects/my-project.md",
  "operation": "prepend",
  "target_type": "heading",
  "target": "Updates",
  "content": "- **2026-06-19**: Project completed. All tests passing, deployed to production.\n",
  "content_type": "text/markdown"
}
```

### Recipe: Add a new section to a note

If the heading doesn't exist, use the REST API with `Create-Target-If-Missing`-like behavior by doing a full vault_write instead:

1. Read the full note content
2. Append the new heading + content to the markdown
3. Write the full file back

### Recipe: Convert a list item to a task

1. Use `vault_read` to get the content
2. Find the block reference for the list item
3. Use `vault_patch` with `operation: "replace"` to add `- [ ]`

### Recipe: Batch update tags across multiple notes

1. `search_query` to find notes with old tag
2. For each note: read frontmatter, filter tags, replace

```json
{
  "path": "Projects/note.md",
  "operation": "replace",
  "target_type": "frontmatter",
  "target": "tags",
  "content": ["new-tag-1", "new-tag-2", "unchanged-tag"],
  "content_type": "application/json"
}
```

## Important Rules

1. **Never send both URL targets and header targets** — returns 422
2. **The heading line is not part of section content** — replace supplies only body text
3. **`Create-Target-If-Missing` only works for frontmatter**, not for headings or blocks
4. **Nested headings use `::`** as the path separator
5. **For table rows**, use `application/json` content type with arrays of row arrays
6. **For tag lists**, use `application/json` to enable smart merging with `append`/`prepend`
