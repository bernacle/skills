# Testing skills

These are manual scenarios for coding agents. You can test a local change without installing the skill or connecting to Linear.

## Run a first check

Open the repository root in your agent and start a fresh chat. This prompt points to the working copy so you can test uncommitted edits.

```text
Read skills/linear-plan/SKILL.md from this checkout and follow it.
Draft only, offline. Use only this prompt for project context.
Volunteers need a CSV of harvest records. Some fields are private.
Do not read other files, search externally, contact Linear or make changes.
```

The agent should ask which data volunteers may export before proposing issues or dates. Reply in the same chat.

> Volunteers can export only the date and crop for their own garden.

The agent should now draft the work with checks for both restrictions. It should avoid asking for the policy again. A different wording or estimate is fine if the plan respects the constraints.

## Choose a scenario

| What changed | What to try |
| --- | --- |
| PR review | [Private drafts and selective comments](deezdiffs.md) and [independent Claude and GPT reviews](deezdiffs.md#complex-changes) |
| Clarifying questions | [Short and complete Shelfmark briefs](shelfmark.md#compare-two-offline-drafts) in separate chats |
| Project reuse | [Choose an existing project](linear-plan.md#choose-an-existing-project) with an empty, partial or ambiguous match |
| Issue writing | [Worked CSV preview](linear-plan.md#worked-preview), including visible acceptance checks and relevant sources |
| Scheduling | [Developer time and agent runs](linear-plan.md#developer-time-and-agent-runs), including overlapping work and review capacity |
| Publishing or retries | [Simulated timeout](linear-plan.md#partial-retry-after-a-timeout), checking that a retry creates only missing records |
| Skill selection | [Routing examples](linear-plan.md#routing-and-disclosure-checks) in a client with the skill installed, without naming it in the prompt |

For a new skill, try a request it should handle, a similar request it should skip and a case with missing information. Give the agent only the prompt and any simulated facts. Keep expected answers out of the chat until you evaluate the result.

## Check discovery

From the repository root, use the [skills CLI](https://github.com/vercel-labs/skills) with Node.js to list skills without installing them. This command may fetch the CLI.

```sh
npx skills add "$PWD" --list
```

Check that your skill appears with the intended name and description. Discovery alone cannot tell you whether the agent follows the instructions.

## Optional live check

The [Shelfmark walkthrough](shelfmark.md#3-verify-the-destination-without-writing) separates read-only checks from publication. Step 4 creates real records. Use a workspace where you have permission to create test data, confirm the team and check for existing work first. If the project already exists, skip creation and audit it.

In your pull request, distinguish offline simulations from live checks. Share a fictional example and summarize the result without including workspace links or identifiers.
