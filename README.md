# Household cookbook

This public repository is a read-only mirror of the Forgejo cookbook that syncs with [Recipe Keeper](https://github.com/pepperau-labs/recipe-keeper). Edit on the main branch in Forgejo, or clone the repository and open the recipes folder in Obsidian.

## Add a dish

Copy [Lemon slice](recipes/Lemon%20slice.md) to a new Markdown file directly inside the recipes folder. Use one title, optional Source and Servings lines, optional relative photo links, ingredient bullets and numbered instructions. Notes at the end are optional. Use one scalable amount per line.

```markdown
# Lemon water

Servings: 4

## Ingredients

- 1 lemon
- 1 litre water

## Instructions

1. Slice the lemon.
2. Add it to the water.
```

Keep photos beside the note and use a link like `![Recipe photo](lemon.jpg)` above Ingredients. Only add recipes and photos that you want to publish. Git history retains previous versions after a delete. Never commit tokens or Home Assistant settings.

## Sync

Push changes to main on Forgejo; GitHub mirrors it read-only. Once configured, Recipe Keeper checks a writable repository for changes automatically and has a manual sync button. It can also commit recipes saved in Home Assistant to a writable repository. Avoid simultaneous changes to the same file. If sync stops for a conflict, compare both versions and put an agreed copy on both sides before retrying. See the [setup guide](https://github.com/pepperau-labs/recipe-keeper/blob/main/recipe_keeper/DOCS.md) for details.
