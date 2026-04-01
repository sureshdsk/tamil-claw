# Contributing to tamil-claw

Thanks for helping grow the Tamil spinner verbs collection!

## How Spacing Works

Tamil words in the JSON files are stored with spaces between syllables (e.g., `எழுதுகிறேன்` → `எ ழு து கி றேன்`). This creates the typewriter animation effect in Claude Code's spinner.

When adding words:
1. Add the **spaced version** to the JSON file in `vaarthaigal/`
2. Add both the **original** and **spaced** version to the master word list in `README.md`

## Adding Words to an Existing Group

1. Open the group file in `vaarthaigal/` (e.g., `vaarthaigal/tamil_software.json`)
2. Add your spaced word to the `verbs` array
3. Update the master word list table in `README.md` with the original and spaced versions
4. Update the word count in the Word Groups summary table in `README.md`
5. Submit a PR with a brief description of the words you added

## Creating a New Word Group

1. Create a new JSON file in `vaarthaigal/` (e.g., `vaarthaigal/your_group_name.json`)
2. Use this format:

```json
{
  "name": "your_group_name",
  "displayName": "Display Name in Tamil",
  "description": "Brief English description of the group theme",
  "verbs": [
    "ச மை க் கி றே ன்",
    "தே டு கி றேன்"
  ]
}
```

3. Add a new section to the master word list in `README.md`
4. Add a row to the Word Groups summary table in `README.md`
5. Submit a PR with a description of your word group theme

## Guidelines

- **Space between syllables** — words must be spaced for the spinner typewriter effect. See the master word list in `README.md` for examples.
- **No hyphens** — hyphens break Tamil text rendering in terminal spinners.
- **Keep phrases short** — long phrases get truncated in the spinner. Single words or 2-3 word phrases work best.
- **Update README.md** — always add your words to the master word list so contributors can see the original alongside the spaced version.
- **Test rendering** — check that your Tamil text displays correctly in a terminal before submitting.
- **Include meanings** — in your PR description, include English translations for each word you add.
