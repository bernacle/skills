# Skills

Reusable workflows for coding agents. Each skill is a standalone directory. Install only the ones you need.

## linear-plan

Turn a conversation, brief, or spec into a Linear project with dated milestones and issues. Review the project finish date, milestone targets and issue due dates before anything is created. No estimate points are required. Each issue keeps the outcome, acceptance checks and blockers visible. The collapsible **Agent context** includes implementation notes and verified links relevant to that issue.

[Read the skill](skills/linear-plan/SKILL.md) · [See a worked plan](tests/linear-plan.md#worked-preview) · [Try the Shelfmark walkthrough](tests/shelfmark.md)

Start with whatever you have. A few sentences can be enough. If a decision changes the plan, the agent asks about it before drafting. You can reply with a quick example, notes or a brief. [Compare two Shelfmark drafts](tests/shelfmark.md#compare-two-offline-drafts).

Estimates separate hands-on developer time, agent runs and external waits. The skill uses your numbers or authorized comparable work when available. Otherwise it uses provisional ranges based on complexity and verification effort. See the [scheduling examples](tests/linear-plan.md#developer-time-and-agent-runs).

### Try it in your current chat

If your agent can read GitHub, paste this after discussing a feature. You can also replace “our discussion” with a brief or file name.

```text
Use linear-plan from https://github.com/bernacle/skills to turn our discussion into a draft Linear project.
```

The instructions live in [`skills/linear-plan/SKILL.md`](skills/linear-plan/SKILL.md). If your agent cannot open the repository, attach that file to the chat. A draft needs no Linear connection. For repeated use, install the skill once.

### Install

With Node.js and the [skills CLI](https://github.com/vercel-labs/skills), run this in the project where you want to use the skill. Remove either agent name if you only use one. Substitute `--global` for `--project` to make the skill available across projects.

```sh
npx skills add bernacle/skills --skill linear-plan --agent codex claude-code --project
```

To try a local checkout before publishing changes, replace `bernacle/skills` with the absolute path to that checkout. For live edits, symlink the checkout's `skills/linear-plan` directory to an unused destination below. Other Agent Skills clients can load the same folder.

| Client | Project destination | Invocation |
| --- | --- | --- |
| [Codex](https://developers.openai.com/codex/skills/) | `.agents/skills/linear-plan` | `$linear-plan` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/linear-plan` | `/linear-plan` |

### Try it offline

Start a fresh chat. In Claude Code, replace the first word with `/linear-plan`.

```text
$linear-plan Draft only, offline. Gardeners need to export the filtered seed inventory
as CSV. Include only crop and quantity. Disable export when no rows match. One
developer using AI has four hours per weekday starting next Monday.
```

### Publish a reviewed plan

Connect [Linear MCP](https://linear.app/docs/mcp) in your client and authenticate with the intended account. A read-only connection can check for existing work. Creating records needs write access. Confirm the workspace and team in the preview, especially if you have several accounts. A collapsed section is visible to anyone who can read the issue.

Use the [walkthrough](tests/shelfmark.md) to test with fictional data before using a real brief. It separates planning, approval, and read-only verification.

## Add a skill

1. Create `skills/<name>/SKILL.md`. Match the folder and YAML `name`, and describe when to use the skill in `description`.
2. Add fictional prompts and expected behavior in `tests/<name>.md`, outside the installable directory.
3. Validate the skill, exercise its prompts and add a catalog entry here.
