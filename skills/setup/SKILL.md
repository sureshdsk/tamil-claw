---
name: setup
description: Install Tamil spinner verbs into your Claude Code settings
argument-hint: "[group1,group2,...]"
disable-model-invocation: true
allowed-tools: Read, Write, Edit, Glob
---

# Setup Tamil Spinner Verbs

Install Tamil spinner verbs into `~/.claude/settings.json`.

## Steps

1. **Find available groups**: Use Glob to list all `.json` files in `${CLAUDE_SKILL_DIR}/../../vaarthaigal/`.

2. **Determine which groups to install**:
   - If `$ARGUMENTS` is empty or blank: install ALL groups.
   - If `$ARGUMENTS` is provided: treat it as a comma-separated list of group names (e.g., `tamil_software,movie_dialogs`). Only install those groups.

3. **Read each selected group file**: Read each JSON file and extract the `verbs` array.

4. **Merge verbs**: Combine all verb arrays into a single array. Remove any duplicates.

5. **Update settings**:
   - Read `~/.claude/settings.json` (create it if it doesn't exist, starting with `{}`).
   - Parse the JSON. Preserve ALL existing keys.
   - Set `spinnerVerbs` to: `{ "mode": "replace", "verbs": [<merged verbs>] }`
   - Write the updated JSON back to `~/.claude/settings.json` with 2-space indentation.

6. **Confirm**: Tell the user which groups were installed and how many verbs total. Mention they need to restart Claude Code for the spinner verbs to take effect.
