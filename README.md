# Agent skills

Reusable workflows for coding agents. Each skill lives in its own directory, so you can install just the one you need.

## Available skills

| Skill | What it does | Examples |
| --- | --- | --- |
| [DeezDiffs — PR review](skills/deezdiffs/SKILL.md) | Drafts findings in chat for any PR or diff. Complex changes get independent Claude and GPT reviews when available. You choose what to post or fix. | [Review a teammate’s PR](tests/deezdiffs.md#label-preview) |
| [`linear-plan`](skills/linear-plan/SKILL.md) | Plans a new Linear project or fills gaps in an existing one with dated milestones, issues and blockers. | [Five prompts and sample replies](skills/linear-plan/EXAMPLES.md) |

[Try DeezDiffs](#try-deezdiffs) · [Try linear-plan](#try-linear-plan) · [Install](#install) · [Run a test](tests/README.md) · [Contribute](CONTRIBUTING.md)

## Try DeezDiffs

Select a PR or include its link. Use `$deezdiffs` in Codex or `/deezdiffs` in Claude Code. Write the rest in your own words. A sentence about the job you're doing, what should happen or what worries you helps guide the review.

| Try saying | What you get in chat |
| --- | --- |
| `$deezdiffs Review my PR.` | A list of issues to fix, each with a suggested change and a way to check it. |
| `$deezdiffs Review this PR.` or `$deezdiffs Review my teammate’s PR.` | Short, numbered comments you can post individually. |
| `$deezdiffs Review this PR. People keep thinking the page is broken when a filter matches nothing.` | Check what happens when filtering leaves zero results, while still reviewing the rest of the change. |
| `$deezdiffs Review my PR. Only check the security requirement that logs omit customer emails.` | A focused check against that requirement and its tests. |

The first draft stays in chat. You can reply “Fix 1 locally”, “Post 2” or “Combine 1 and 3 into one comment for me to review”. Nothing is pushed or posted without your say-so.

## Try linear-plan

Already installed? Type **`$linear-plan`** in Codex or **`/linear-plan`** in Claude Code. The skill picks up the current discussion, checks relevant progress and drafts what's left. If a decision is missing, it asks one short question. You review changes before anything is written to Linear.

To try it without installing, paste this into a chat that can read GitHub. You can also replace “our discussion” with a brief or file name.

```text
Use linear-plan from https://github.com/bernacle/skills to turn our discussion into a draft Linear project.
```

If your agent cannot open the repository, attach [`SKILL.md`](skills/linear-plan/SKILL.md) to the chat. **Drafting works without a Linear connection.**

- Review the forecast, milestone targets and issue due dates. Estimates separate developer time, agent runs and external waits. They use supplied numbers or authorized comparable work when available, with provisional ranges as a fallback.
- Each issue keeps acceptance checks and blockers visible. A collapsible **Agent context** section carries implementation notes and verified links relevant to that issue.

[See a sample issue with expandable Agent context](skills/linear-plan/EXAMPLES.md#from-a-conversation) · [See a worked estimate](tests/linear-plan.md#worked-preview)

### Continue an existing project

Share the project link if you have it, or let the agent look for a match.

```text
Use linear-plan to plan the CSV export we discussed. Check the Harvest team
in Sprout Desk for related projects first. Draft only what's missing.
```

With read access, the agent compares your goal with project briefs, milestones and issues. It recommends a clear match and shows what's done, what's open and what to add. If it finds only a title or several possible matches, you choose whether to build on one or start fresh. Selecting a project keeps the plan in draft until you approve the changes.

## Install

With Node.js and the [skills CLI](https://github.com/vercel-labs/skills), run this in the project where you want to use the skill. Remove either agent name if you only use one. Substitute `--global` for `--project` to make the skill available across projects.

```sh
npx skills add bernacle/skills --skill linear-plan --agent codex claude-code --project
```

For DeezDiffs, replace `linear-plan` with `deezdiffs` in the command above and paths below. Invoke it with `$deezdiffs` in Codex or `/deezdiffs` in Claude Code.

To try a local checkout before publishing changes, replace `bernacle/skills` with the absolute path to that checkout. For live edits, symlink the checkout's `skills/linear-plan` directory to an unused destination below. Other Agent Skills clients can load the same folder.

| Client | Project destination | Invocation |
| --- | --- | --- |
| [Codex](https://developers.openai.com/codex/skills/) | `.agents/skills/linear-plan` | `$linear-plan` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/linear-plan` | `/linear-plan` |

## Try it offline

Start a fresh chat. In Claude Code, replace the first word with `/linear-plan`.

```text
$linear-plan Draft only, offline. Gardeners need to export the filtered seed inventory
as CSV. Include only crop and quantity. Disable export when no rows match. One
developer using AI has four hours per weekday starting next Monday.
```

## Publish a reviewed plan

Connect [Linear MCP](https://linear.app/docs/mcp) in your client and authenticate with the intended account. A read-only connection can check for existing work. Creating records needs write access, a confirmed workspace and team, and your approval of the preview. No estimate points are required. Anyone who can read an issue can also read its collapsed sections.

The [Shelfmark walkthrough](tests/shelfmark.md) uses a fictional reading queue to demonstrate drafting, optional publication and a read-only audit.

## Contribute

Found a prompt that produced a confusing plan? [Open an issue](https://github.com/bernacle/skills/issues/new) with a fictional example and what you expected. Please leave out private conversations, credentials and workspace details.

Documentation fixes, new test cases and new skills are welcome. The [contribution guide](CONTRIBUTING.md) covers how to make a change, [test it offline](tests/README.md) and submit a pull request.
