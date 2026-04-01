---
name: list
description: List available Tamil spinner verb groups
disable-model-invocation: true
allowed-tools: Read, Glob
---

# List Tamil Spinner Verb Groups

Show all available word groups from this plugin.

## Steps

1. Use Glob to find all `.json` files in `${CLAUDE_SKILL_DIR}/../../vaarthaigal/`.

2. Read each JSON file.

3. Display a table with these columns:
   - **Group** — the `displayName` field
   - **Name** — the `name` field (what users pass to `/tamil-claw:setup`)
   - **Description** — the `description` field
   - **Words** — the count of items in the `verbs` array

4. After the table, show a usage hint: `/tamil-claw:setup <name>` to install a specific group, or `/tamil-claw:setup` for all groups.
