# AICommandos Prompt Library — Architecture

Canonical **source of truth** for the AICommandos.com Prompt Library across the NetBoss Media portfolio.

## What this is

A single, versioned catalog of marketing/strategy prompts (33 at v1.0.0) consumed by two surfaces:

- **Humans** — the Base44 master app "AICommandos Prompt Library" (browse, filter, fill variables, copy).
- **Agents** — the MCP resource on `mcp.aicommandos.com` (`list_prompts`, `get_prompt`, `search_prompts`, `render_prompt`).

Both read the same data, so one edit propagates everywhere. No app re-copies the prompts — they consume the master.

## Files

- `aicommandos-prompt-library-v1.json` — the catalog. `library` block holds metadata + schema; `prompts` is the array of entries.

## Schema (per prompt)

`id` · `slug` · `category` · `prompt_name` · `description` · `tags[]` · `prompt_template` (with `{{variables}}`) · `variables[] {key,label,type,required,default}` · `output_format` · `recommended_model` · `version` · `active`

## Write path (chosen: repo-as-master)

This repo is the master. To change a prompt:

1. Edit `aicommandos-prompt-library-v1.json` here and commit (bump that prompt's `version`).
2. Re-seed / refresh the Base44 `Prompt` entity from the updated file.
3. The MCP server reads through the Base44 `getPrompts` function (or this file as cold-start fallback), so it picks up changes on its next cache refresh.

Git stays the audit trail and rollback point for the entire prompt asset.

## Variable syntax

`{{double_brace}}` placeholders, interpolated at use time. Unfilled variables are left intact and flagged as `missing_variables` by the MCP `render_prompt` tool.

## Exclusions

No X/Twitter formats anywhere. Internal NetBoss Media portfolio use.
