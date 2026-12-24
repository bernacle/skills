# skills

## Catalog

[**linear-plan**](skills/linear-plan/SKILL.md) turns a discussion, brief or spec into a dated Linear project or backlog. Drafts work offline. Publishing requires approval, a clear workspace and team, and Linear access. See the [fictional dry runs and worked preview](tests/linear-plan.md).

## Install one skill

From this repository's root, link just the skill directory into a project that uses `.agents/skills`. Set `project` to the destination project first.

```sh
project="/path/to/your/project"
mkdir -p "$project/.agents/skills"
ln -s "$PWD/skills/linear-plan" "$project/.agents/skills/"
```

The link follows edits in this checkout. Keep the checkout in place.

## Try it

> $linear-plan Draft only. Plan a Linear project for Sprout Desk / Harvest. Gardeners need a CSV of filtered seed inventory with only crop and quantity. Disable downloads for empty results. Start 2027-03-01 with four hours per weekday. Work offline.

## Add another skill

1. Create `skills/<name>/SKILL.md`. Match the folder and YAML `name`, and describe when to use the skill in `description`.
2. Put fictional prompts and expected behavior in `tests/<name>.md`, outside the installable folder.
3. Run skill-creator's `scripts/quick_validate.py` against the skill directory, exercise the prompts and add a catalog entry here.
