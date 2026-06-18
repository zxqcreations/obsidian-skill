# Obsidian Skill for Claude Code

This repository contains a Claude Code skill for interacting with Obsidian vaults.

## Project Structure

- `SKILL.md` — Main skill definition loaded by Claude Code
- `references/search.md` — JsonLogic search examples and patterns
- `references/patch-recipes.md` — PATCH operation recipes for surgical editing
- `README.md` — Human-readable project documentation

## Development

To test changes to this skill locally:

```bash
# Link the skill for development
ln -s $(pwd) ~/.agents/skills/obsidian

# After making changes, restart Claude Code to pick up the updated skill
```

## Installation

Install globally so the skill is available in all sessions:

```bash
gh skill install zxqcreations/obsidian-skill --scope user
```
