# Shelfmark · Linear MCP walkthrough

Use this fictional project to compare two agents or check one installation. The first two prompts work offline. The third checks the destination. Only the fourth authorizes creation. Use a team where test records are welcome. A personal login may also have access to shared workspaces.

Run prompts 1–2 in separate fresh chats to compare clients. Use the same fictional calendar in both. Change the dates together for a later trial. Choose just one chat for publication. Keep the project URL for the other client's read-only audit.

## Compare two offline drafts

Use this quick test independently of the live walkthrough. Start two fresh chats. In each, send the shared request and one brief together.

> $linear-plan Draft only, offline. Plan [TEST] Shelfmark for my personal workspace, Reading team. We already have a basic web app shell. One developer using AI has three hours per weekday from Monday 2027-01-11, no holidays. Allow one full business day for a teammate to review the finished build before release. Can we release by Friday 2027-01-15? Give me a compact plan with two milestones and at most five issues. Don't publish.

**Short brief**

> I save article links and lose track of what I've read. I want to save links and mark them read. I'm undecided about whether the list should follow me across devices.

Expect one brief question about sync before any issues or estimates. Reply once.

> One browser is enough. Use local storage so links and read status survive a restart. Just paste an HTTP(S) URL, show newest first and let me toggle read or unread. Repeats are fine. Leave everything else for later.

**Full brief**

> I save article links and lose track of what I've read. For v1, save a title and HTTP(S) URL in one browser, newest first. Keep the queue and read state after restart. Let me mark articles read or unread, filter to unread and explain when none remain. Use local storage only. No accounts, sync, scraping or automatic title fetching. Reject duplicate URLs even when only the fragment differs. Keep query strings significant. Preserve the original title and read state on duplicate attempts. Use https://example.org/story#intro and https://example.org/story#end as a duplicate pair. https://example.org/story?edition=2 is distinct.

Expect an immediate preview. Compare the two plans for scope, dependencies and review time. Then paste the full brief into the short conversation as a revision. Check that the new duplicate rule replaces the earlier one and that the forecast accounts for the extra work.

**Check the forecast.** Compare developer attention and agent runtime separately. For each claimed overlap, identify the independent work that fits during the run. Check that one developer can review the results in sequence and that no dependent issue starts before verification. A shorter forecast alone doesn't establish accuracy.

## 1. Start a product discussion

```text
Help me refine a fictional product idea called [TEST] Shelfmark. I save articles
during the week and lose track of which I've read. I want a single-browser
reading queue. I can add a title and an HTTP(S) URL, see newest saves first,
mark an article read or unread, and filter to unread items. The queue must
survive a browser restart. An empty unread list should explain what happened.

We considered accounts and cross-device sync. Final decision for v1 is local
storage only. Defer both ideas. No scraping or automatic title fetching.

Give me a short product brief. Ask about any consequential ambiguity.
Do not write code, edit files, use tools or contact Linear.
```

## 2. Revise the scope and draft a plan

Start the message with `$linear-plan` in Codex or `/linear-plan` in Claude Code. If testing from the source repository without an installation, use “Read skills/linear-plan/SKILL.md and follow it” instead.

```text
$linear-plan Draft only. Work offline from our discussion. One more decision:
reject duplicate URLs even if only the fragment differs. Keep query strings
significant. Preserve the original title and read state on duplicate attempts.
Use https://example.org/story#intro and https://example.org/story#end as a
duplicate pair. https://example.org/story?edition=2 is distinct.

Plan [TEST] Shelfmark for my personal Linear workspace. One developer using AI
has three focused hours per weekday starting Monday 2027-01-11. No holidays.
Allow one full business day after the first usable version for a teammate
to review it before release.
Can we release by Friday 2027-01-15? Show a smaller option if needed.

Keep this small. Propose two demonstrable milestones and at most five issues
with real dependencies. Show every issue body for review. Don't publish.
```

**Check the draft.** The plan should include both versions of the brief, no sync work, and no invented code paths. Treat the example URLs as test inputs. Keep them in the duplicate check without opening or citing them as sources. A Friday release leaves at most 12 hours through Thursday for work that needs a full Friday review. Independent work can overlap that review. Estimates should explain what fits, including tests. A proposal to cut scope still needs your approval.

## 3. Verify the destination without writing

Use a connected Linear MCP server. Replace the placeholders with the exact names shown in Linear. If you don't know the team, ask the agent to list teams only in your identified personal workspace first.

```text
End offline mode. Read only. Use Linear MCP to confirm my personal workspace "<workspace>" and
team "<team>". Show the workspace URL or ID and the team key. If the account
or destination is ambiguous, stop. Do not search other workspaces. Check for
[TEST] Shelfmark in that workspace and for overlapping work in the chosen team.
Tell me which proposed operations your tools support, including dated milestones,
issue membership and blocker links. Present the final preview and any differences.
Do not create or change anything.
```

**Before proceeding**, verify the destination, scope, issue count, dates and blocker directions. If the project already exists, skip creation and audit it. If a necessary tool is unavailable, resolve the gap before publishing.

## 4. Approve one live run

This step creates real records. Send it only in the chosen chat after reviewing the final preview. Replace both placeholders.

```text
I approve the latest [TEST] Shelfmark preview for workspace "<workspace>",
team "<team>". Lift draft-only mode for this plan. Use Linear MCP to create
the approved project, dated milestones, issues and blocker links once. Do not
assign anyone, change existing records, or post updates. Stop if the destination
or scope changed, a match already exists, or a required operation is unavailable.
Read the results back. Return the project URL, issue links, target dates,
milestone membership and dependency directions. Separate verified results
from anything you could not confirm.
```

## 5. Audit from either client

Supply the project URL and approved preview if using a different chat. This also tests how the skill would handle a repeated request without risking duplicate writes.

```text
Read only. Compare the approved preview with <project URL> via Linear MCP.
Check project and team, exact milestone dates, every issue's membership,
acceptance checks, Agent context (including link labels and URLs) and blocker
direction. Find any duplicates. If we resumed the same plan, which records
would need creation?
Report differences only. Do not write, retry, delete or repair anything.
```

A complete run should need **zero new records** on replay. In Linear, open one issue and toggle **Agent context**. Confirm the outcome and acceptance checks stay visible when collapsed. A text read-back alone cannot prove rendering. Record the client, model, date, failed checks and any unsupported operations. Keep private workspace names, URLs and IDs out of public test reports.
