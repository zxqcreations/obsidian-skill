# JsonLogic Search Patterns & Recipes

The `/search/` endpoint and `search_query` MCP tool use JsonLogic expressions evaluated against each note's metadata. Each note is represented as a JSON object with these fields:

```json
{
  "path": "Projects/my-project.md",
  "content": "# My Project\n\nFull markdown content here...",
  "tags": ["project/active", "ml"],
  "frontmatter": {
    "status": "active",
    "priority": 1,
    "due": "2026-07-01",
    "assignee": "alice"
  },
  "stat": {
    "ctime": 1718230400000,
    "mtime": 1718316800000,
    "size": 2048
  }
}
```

## Custom Operators

The plugin adds two operators beyond standard JsonLogic:

### `glob` — Glob Pattern Matching

```json
{"glob": ["PATTERN", {"var": "field"}]}
```

Examples:
```json
// Notes in the Projects directory
{"glob": ["Projects/**", {"var": "path"}]}

// Only .md files
{"glob": ["*.md", {"var": "path"}]}

// Notes matching a naming convention
{"glob": ["daily/2026-06-*.md", {"var": "path"}]}
```

### `regexp` — Regular Expression Matching

```json
{"regexp": ["PATTERN", {"var": "field"}]}
```

Examples:
```json
// Content contains TODO (case-sensitive)
{"regexp": ["TODO", {"var": "content"}]}

// Path matches a date pattern
{"regexp": ["\\d{4}-\\d{2}-\\d{2}", {"var": "path"}]}

// Frontmatter field matches pattern
{"regexp": ["^active$", {"var": "status"}]}
```

## Common Search Recipes

### Find all active project notes

```json
{"and": [
  {"glob": ["Projects/**", {"var": "path"}]},
  {"==": [{"var": "status"}, "active"]}
]}
```

### Find notes with specific tags

```json
// Notes tagged with "ml"
{"in": ["ml", {"var": "tags"}]}

// Notes tagged with BOTH "ml" AND "python"
{"and": [
  {"in": ["ml", {"var": "tags"}]},
  {"in": ["python", {"var": "tags"}]}
]}

// Notes tagged with EITHER "ml" OR "python"
{"or": [
  {"in": ["ml", {"var": "tags"}]},
  {"in": ["python", {"var": "tags"}]}
]}
```

### Find notes with content containing a string

```json
{"regexp": ["machine learning", {"var": "content"}]}
```

### Find recently modified notes

```json
{">": [{"var": "stat.mtime"}, 1718230400000]}
```

### Find notes due this week

```json
{"and": [
  {"<=": [{"var": "due"}, "2026-06-26"]},
  {">=": [{"var": "due"}, "2026-06-19"]}
]}
```

### Find notes WITHOUT a specific frontmatter field

```json
{"!": {"var": "status"}}
```

### Find notes missing tags

```json
{"==": [{"var": "tags"}, []]}
```

### Complex: High-priority active ML projects

```json
{"and": [
  {"glob": ["Projects/**", {"var": "path"}]},
  {"==": [{"var": "status"}, "active"]},
  {"in": ["ml", {"var": "tags"}]},
  {"<=": [{"var": "priority"}, 2]}
]}
```

### Find notes that reference another note (wiki links)

```json
{"regexp": ["\\[\\[specific-note-name\\]\\]", {"var": "content"}]}
```

### Find empty notes or stubs

```json
{"or": [
  {"missing": {"var": "content"}},
  {"==": [{"var": "content"}, ""]}
]}
```

## Falsy Filtering

The search API returns only non-falsy results. These values are considered falsy:
- `false`
- `null` / key not present
- `0`
- `[]` (empty array)
- `{}` (empty object)

This means a query like `{"var": "status"}` will only return notes where `status` exists and has a truthy value.

## Performance Tips

1. **Filter by path first** — `glob` on path is the most efficient filter, reducing the number of notes that need full evaluation
2. **Use `search_simple` for quick text search** — it's faster than JsonLogic regexp for basic keyword matching
3. **Limit frontmatter field access** — every `{"var": "fieldname"}` accesses a specific field; combine conditions with `and` to short-circuit
4. **Tag search is indexed** — searching by tags is faster than searching by content or arbitrary frontmatter fields
