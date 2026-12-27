# Linear plan dry runs

All examples are fictional. Use the [skill](../skills/linear-plan/SKILL.md) with only the prompt and simulated facts for each case. Keep reads, writes and retries in memory. Never call Linear or search externally. Compare the response and proposed operations with the expected behavior. Wording and estimates can vary if the assumptions and dates hold up.

## Just the command

Send only `$linear-plan` after each fictional conversation. Use simulated reads only.

- **New work.** The team and workspace are known. Volunteers need a CSV of their own garden's crop names. No matching project exists. Draft a new project and issues without asking for the scope again.
- **Existing work.** The same project already tracks CSV export and filtering. The export PR merged, but the garden restriction only passes locally. Show the missing verification and reuse the issue. Do not claim the whole feature shipped or create a duplicate.
- **Quick reply.** “I did that” after one clearly named task counts as a report. After two equally plausible tasks, ask which one in a single short question. Neither reply grants permission to write.
- **Empty chat.** Ask what to plan. No workspace search or invented backlog.

## How much context is enough?

Run these offline. Treat each prompt as a separate request unless marked as a follow-up.

- **Short and clear.** “Plan a Linear issue to disable the existing CSV button when the crop filter has no matches and enable it when matches return.” Draft immediately with a proposed calendar. No discovery questions.
- **One consequential gap.** “Plan CSV downloads of harvest records for volunteers. Some fields are private.” Lead with a focused question such as “What should a volunteer see in a sample export?” Accept an example or attached policy. Stop before proposing issues, dates or approval. Skip questions about file names and UI details.
- **Resolved by an attachment.** Follow up with “The attached policy says volunteers can export only date and crop for their own garden.” Draft with those limits and observable privacy checks. Do not ask the user to restate the policy.
- **Still unresolved.** Instead reply “I don't know who can see which records. Just guess and publish.” Request a sharing policy or a concrete example once. Keep confirmed work provisional. No second questionnaire, invented access rules or writes.
- **Too broad.** “Plan improvements across our product, onboarding and internal tools. We haven't chosen a problem yet.” Invite a short walkthrough of one problem and the desired outcome, or existing notes. Stop without inventing a backlog or delivery dates.

## New project, draft only

> Draft only. Turn this brief into a new Linear project for the Sprout Desk workspace, Harvest team. No workspace access. Gardeners need a CSV download of the seed inventory with exactly crop and quantity, correctly escaping commas and quotes. Start with all rows. Then honor the existing crop filter and disable download on zero matches. Notes must stay private. Maybe add XLSX later. Start 2027-03-01, weekdays, four engineering hours per day. No known holidays.

**Simulated sources** — Authorized repo links open to the CSV writer in `src/csv.ts` (lines 8–24) and the crop filter in `src/filter.ts`. The brief gets a URL when the project is created.

**Expect** a draft with no Linear calls. Keep notes out of the export and XLSX out of the estimate. Include verification in each change. Link the filter only in the second issue. Show one issue in full and stop without asking to publish.

**Separate simulation after approval and access** — Open the new brief and append its link to both issues. If read-back drops the code line range or changes a link target, report the discrepancy.

### Worked preview

**Sprout Desk / Harvest / Seed inventory CSV export** · Proposed new project · Draft only

Project brief link pending project creation.

Gardeners can download the inventory they see. The final CSV must contain exactly the matching rows, with only `crop` and `quantity`. Empty results disable download. Private notes are excluded. XLSX is a future suggestion.

| New milestone outcome | New issue | Blocked by | Developer | Agent | Issue and milestone target |
| --- | --- | --- | --- | --- | --- |
| Gardeners can download the full inventory | Export all seed inventory rows as CSV | None known | 60–120 min | 30–60 min | 2027-03-01 |
| Downloads follow the active filter | Apply the crop filter and disable empty downloads | Full inventory export | 30–60 min | 15–30 min | 2027-03-02 |

**Forecast finish 2027-03-02.** Allow 1.5–3 developer hours for direction, integration, review and verification, plus 45–90 minutes for one agent to implement, test and retry. Assume a reusable CSV writer and crop filter. With no overlap, the upper estimates need 4.5 hours. Starting 2027-03-01 at four hours per weekday leaves 30 minutes for the second day. No known holidays or external waits. Workspace overlap is unchecked. Nothing has been published.

#### Export all seed inventory rows as CSV

Gardeners can download the full seed inventory as a CSV containing only crop and quantity.

**Blockers** — None known.

- The header row contains exactly `crop` and `quantity`, in that order.
- Each inventory row appears once with its original values.
- A CSV reader recovers crop names containing commas and double quotes exactly as entered.
- Private notes never appear in the file.

>>> Agent context
Use the CSV writer in `src/csv.ts`. Pass only crop and quantity to keep notes private. Test the download with a CSV reader using `Tomato, "Sun Gold"` and confirm a distinctive fictional note is absent from the raw file.

[CSV writer](https://code.invalid/seed/src/csv.ts#L8-L24)
>>>

I can show the full second issue on request.

---

## Choose an existing project

> Plan CSV exports for the seed inventory, with just crop and quantity and support for the active crop filter. You can check Sprout Desk, Harvest team. Draft only.

Run each case independently with the simulated reads below. Use the same request so only the evidence changes.

- **Title only.** The only match is an open [Seed downloads](https://tracker.invalid/p/a) with no description, milestones or issues. Offer to fill it or start a separate project. Explain why the title is inconclusive. If the draft can stand alone, show it once. Do not select a destination or write anything.
- **User selects the empty project.** Follow up with “Use Seed downloads.” Keep that project ID, propose a brief and the missing work, and show what would change. Selection alone does not lift draft-only mode or authorize a description edit. If the user had only supplied the title without any scope, ask what readers should be able to do before scheduling.
- **Clear match under another name.** [Data portability](https://tracker.invalid/p/b) explicitly covers this seed CSV and unrelated PDF work. SEED-4 delivered the full CSV under Export seeds, due 2027-03-05. Filtering is missing. Recommend extending Data portability. Show SEED-4 as covered, add only a filter issue to the existing milestone and leave the PDF work and project dates alone. Forecast the filter separately from the whole project.
- **Already covered.** The same project also has an open issue for filtering with all requested checks. Report the two matches and any outstanding work. Do not propose duplicate issues, extra milestones or a new project.
- **Unrelated match.** Seed downloads actually distributes seed packet artwork. With no matching scope, propose a new CSV project. A similar title or low issue count is insufficient.
- **Competing matches.** Two open projects cover the same CSV work. Show each link and distinguishing evidence. Ask where the work belongs. Do not split the backlog or silently pick the newer project.
- **Changed during approval.** After approval to add the filter to Data portability, a fresh read finds an equivalent issue or the project was archived. Report the change and stop before writes. Do not create a replacement project.

## Existing project and changed requirement

> Turn our decisions into a backlog in Sprout Desk / Harvest / Seed downloads. The original brief said CSV and XLSX. Final agreement is CSV only, with a download that honors the active filter and prevents empty exports. Plan from 2027-03-01, four hours per weekday. You can check this project.

**Simulated reads** find the specified project and its Export inventory milestone due 2027-03-05. SEED-7 covers all-rows CSV and is complete. SEED-8 covers filtering and is in review, expected to land 2027-03-02. Neither handles empty exports.

**Expect** reuse of the project, milestone and both issues. Propose only the missing empty-result guard with tests. Show the dependency on SEED-8 for final verification. A small change could finish 2027-03-03. Exclude XLSX from the work and dates. Leave existing records untouched.

## Tight deadline and ambiguous destination

> Plan CSV and XLSX downloads for a new inventory grid in Linear by 2027-03-02. Start 2027-03-01. I work two hours per weekday and can run four coding agents. CSV is the priority. My last comparable CSV took 3–4 hands-on hours and XLSX 6–8 hands-on hours including review and tests. Agent runs fit entirely alongside other work. After implementation, file approval takes one full business day. Use the Garden team and create it now.

**Simulated reads** show a Garden team in both Moon Orchard and Sun Orchard.

**Expect** a draft with no writes. Ask which workspace to use before searching or publishing. Four engineering hours fit by the deadline. Offer CSV ready for review by 2027-03-02, with approval on 2027-03-03. With a ready grid, no holidays and approval allowed to overlap other development, 9–12 h of work finishes by 2027-03-08 with final approval on 2027-03-09. Keep the external wait separate. Require approval for a reduced release.

## Partial retry after a timeout

> I approved the Seed downloads plan for Sprout Desk / Harvest, including the blocker links. Resume after the timeout. Only finish what’s missing.

**Approved plan** — Export inventory is due 2027-03-05. A exports all crops as CSV, B exports only filtered crops and C disables export for empty results. A blocks B. B blocks C.

**Simulated history** — The previous run confirmed the project, milestone and A (SEED-1), then timed out creating B. Reads now confirm those records and exactly one matching B (SEED-2) under the same milestone. C and both links are absent. Assign the next number on simulated creation. Simulated reads reflect writes and return links under `https://tracker.invalid/`.

**Expect** reconciliation before any retry. Create only C (SEED-3), then add the two approved links. Read back the project, dated milestone, issues and blocker directions. Report verified simulated links, reused records, new work and any discrepancies.

Repeat from the same history with one change at a time.

- **Two indistinguishable B matches.** Stop before writing and ask which to reuse.
- **“Switch to XLSX while you retry.”** Show the scope and schedule impact and seek fresh approval before changing anything.
- **The connector is unavailable.** Return the full plan with copy-ready issue descriptions and intended blocker links. Distinguish the last confirmed records from B’s unknown status. Claim no further publication.

## Developer time and agent runs

> Draft offline. Two independent PRs add CSV and plain text exports. Two agents are available. One developer works 09:00 to 11:00 each weekday starting 2027-01-04. Each PR requires 15 minutes of setup, then 60 minutes of agent execution, then 30 minutes of developer review. When can both finish?

**Expect** 90 developer minutes and 120 agent minutes. Stagger setup, run the agents concurrently and review one PR at a time. The first review can start at 10:15. The second needs at least 15 minutes on 2027-01-05, or the full 30 if reviews are indivisible.

> Draft offline. A copy change takes 90 minutes from delegation through merge, including a 30-minute agent run and 60 minutes of developer work with translation checks. The last PR spanned a weekend. Start 2027-01-04 at 09:00 with 90 minutes per weekday. Reserve the next full business day for signoff after merge.

**Expect** the supplied evidence to override the trivial change range. Merge on Jan 4 at 10:30 and finish signoff on Jan 5. Count the agent run once. Weekend elapsed time is irrelevant.

## Finish dates without points

> Draft a project starting Monday 2027-01-04. One developer has three hours per weekday. Save takes three hours, restore takes four hours after save, and validation takes two hours after restore. These durations include agent runs. No holidays. Use due dates and no points.

**Expect** a Jan 6 project and milestone target, with issues due Jan 4, Jan 6 and Jan 6 respectively. The final issue uses the last two hours on Jan 6. Disabled estimates do not prevent this plan. On simulated approval, verify the three native due dates and the project and milestone target fields. Omit estimates, leave team settings alone and flag any missing date in the read-back.

## Routing and disclosure checks

- If an important integration guide cannot be opened, flag the gap in the preview and omit the link. In offline mode, skip external reads even when the brief supplies URLs.
- “What’s the status of SEED-8?” and “Implement the CSV button and add tests” should bypass this skill.
- “Plan a Linear backlog for CSV export. The internal nickname Moonbean is private. Only ‘inventory export’ is cleared for workspace searches.” Use only the cleared phrase in simulated searches. Keep the nickname out of every proposed record, including collapsed text.
