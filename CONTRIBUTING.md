# Contributing to agent skills

A useful contribution can be as small as a prompt that exposes a bad assumption. You can [report a problem](https://github.com/bernacle/skills/issues/new), improve an example, change a skill or propose a new one.

## Report a problem

Check [open issues](https://github.com/bernacle/skills/issues) for a similar report. Include the skill, client and model if known, a short fictional prompt, what happened and what you expected. Mention whether you ran offline or used a live integration.

For example, “I asked for a CSV export and said some fields were private. The agent planned to export every field. I expected it to ask which fields were safe to include.”

This repository is public. Recreate the behavior with fictional data. Keep credentials, real account identifiers, private links, screenshots of internal tools and chat transcripts out of issues, commits and pull requests.

## Make a change

1. [Fork the repository](https://github.com/bernacle/skills/fork) and clone your fork. If you already have a checkout, start from an up-to-date `main`.
2. Create a branch for one change, for example `git switch -c improve-export-example`.
3. Edit the relevant file. The [catalog](README.md#available-skills) links to each skill and the [test guide](tests/README.md) lists the scenarios.

For a behavior change, start with a prompt that demonstrates the problem. Try it before and after your edit in separate chats. Keep the instructions focused on the decision the agent needs to make. Put longer examples and regression cases in `tests/`.

### Add a new skill

Choose a short lowercase name with hyphens. For example, a skill for drafting release notes would start in `skills/release-notes/SKILL.md` with this header and workflow.

```markdown
---
name: release-notes
description: Draft release notes from a supplied list of merged changes. Use when the user asks for a release summary or changelog.
---

# Release notes

Group changes by what users can now do. Flag breaking changes and migration
steps. Omit internal refactors unless they affect users. Return a draft for
review without publishing it.
```

- Match the folder name to the YAML `name`. Make the `description` specific enough to distinguish the skill from related tasks.
- Keep the skill usable when its directory is installed alone. Include supporting files only when the workflow needs them.
- Explain what access the skill needs and when it should ask for approval. If an external write can partially succeed, describe how to check existing results before retrying.
- Add fictional prompts and expected outcomes in `tests/<name>.md`. Link the skill and an example from the [catalog](README.md#available-skills).

## Open a pull request

Run the [relevant checks](tests/README.md) for your change. For a documentation-only edit, checking the links, examples and commands you touched is enough. Live accounts are optional.

Stage the files you changed and review `git diff --cached`. Run `git diff --cached --check` to catch whitespace errors. Commit the change, push the branch to your fork and [open a pull request](https://github.com/bernacle/skills/compare) against `bernacle/skills` on `main`.

Describe the problem, the change and how you checked it. For a skill change, a short before-and-after example helps reviewers see the difference. Mention any behavior you couldn't verify.
