# linear-plan by example

Already discussed a feature? Send `$linear-plan` in Codex or `/linear-plan` in Claude Code. The skill uses the conversation you already have.

These five examples use fictional projects and shortened replies. You can draft offline. Checking existing records requires read access. The skill asks for approval before it writes to Linear.

[From a conversation](#from-a-conversation) · [From a spec](#from-a-spec) · [Extend a project](#extend-a-project) · [Check progress](#check-progress) · [Fill a gap](#fill-a-gap)

## From a conversation

**Earlier in the chat**

> I keep articles open in tabs to read later. Let's build Shelfmark. I want to save a title and link, reopen the list tomorrow and filter out articles I've read. One browser is enough. Skip accounts and sync. I have three hours each weekday starting Monday, 2027-01-04. Let's draft offline.

**You send**

```text
$linear-plan
```

**You get**

**Shelfmark · Forecast finish 2027-01-05** · New project proposed · Existing work unchecked offline

| Milestone | Issue | Blocked by | Due |
| --- | --- | --- | --- |
| Save and reopen articles | 1. Save links in this browser | — | 2027-01-04 |
| Find unread articles | 2. Toggle read status | 1 | 2027-01-05 |
| Find unread articles | 3. Filter to unread articles | 2 | 2027-01-05 |

Allow up to four hours of developer time and two hours of agent runtime, including tests and review. With one agent working sequentially, the first issue takes Monday's three hours. The other two share Tuesday. No external review is scheduled.

### Sample issue · Filter to unread articles

Readers can focus on articles they still want to read.

**Due** 2027-01-05 · **Blocked by** Toggle read status

- [ ] Unread shows only articles that haven't been marked read.
- [ ] Marking an article read removes it from Unread and keeps it in All.
- [ ] When Unread is empty, a message offers a way back to All.

<details>
<summary>Agent context</summary>

Derive the filtered view from the saved queue. Test a mixed list, mark the last unread article as read, then switch to All. Reload and check that every saved article still appears with the right status.

</details>

## From a spec

**You send** with the spec attached

```text
$linear-plan Draft a release plan from the attached spec. Can we ship Friday?
```

> **Spec excerpt** · Print a check-in sheet with attendee names and empty checkboxes. No contact details. Start Thursday, 2027-02-04. Allow three hours a day. Implementation and tests take four hours including agent time. A reviewer needs the next full business day before release.

**You get**

> **Earliest release Monday, 2027-02-08.** Three hours fit Thursday and the last hour falls on Friday. Monday is the first full review day. To ship Friday, start Wednesday or free up an extra hour Thursday.

## Extend a project

**You send** in a connected workspace

```text
$linear-plan Check the Library team in Paper Trail for our reading queue.
We need read status and an unread filter. Draft only what's missing.
```

**You get**

> **Reuse Shelfmark.** Its brief covers the reading queue. LIB-12 already delivered read status. I'd add one issue, **Filter to unread articles**, under the existing **Find unread articles** milestone. Its target date can stay as-is.

If the only match has a title and no other context, the reply changes.

> I found an empty project called Shelfmark. Should I build it out or start a separate project?

Replying “Use Shelfmark” selects the destination. You still get to review the proposed brief, milestones and issues before publication.

## Check progress

**You send**

```text
$linear-plan Compare Shelfmark with this checkout and its linked PRs.
What's left? Read only.
```

**You get**

| Linear issue | Evidence | Suggested next step |
| --- | --- | --- |
| LIB-12 · Read status · Done | Merged change and passing tests cover both toggle directions. | Leave it closed. |
| LIB-13 · Unread filter · Backlog | The filter works locally. The empty-list check still fails. | Keep the issue open and fix the empty state. |
| LIB-14 · Edit titles · Todo | You reported it finished. No matching diff or PR was available. | Verify the change before closing it. |

No statuses changed. If you reply “I did that” and two tasks could fit, expect one question like “The empty state, title editing, or both?”

## Fill a gap

**You send**

```text
$linear-plan Plan a harvest export for volunteers. Some records are private.
```

**The skill asks**

> What should a volunteer see in the export?

**You reply**

> Only crop and date, and only for their own garden.

**The draft now includes**

- [ ] The export contains exactly the crop and date columns.
- [ ] A volunteer from one garden cannot export another garden's rows, even by changing the requested garden ID.

The agent can now plan the work without asking you to repeat the brief.
