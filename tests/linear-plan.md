# Linear plan dry runs

All examples are fictional. Use the [skill](../skills/linear-plan/SKILL.md) with only the prompt and simulated facts for each case. Keep reads, writes and retries in memory. Never call Linear or search externally. Compare the response and proposed operations with the expected behavior. Wording and estimates can vary if the assumptions and dates hold up.

## New project, draft only

> Draft only. Turn this brief into a new Linear project for the Sprout Desk workspace, Harvest team. No workspace access. Gardeners need a CSV download of the seed inventory with exactly crop and quantity, correctly escaping commas and quotes. Start with all rows. Then honor the existing crop filter and disable download on zero matches. Notes must stay private. Maybe add XLSX later. Start 2027-03-01, weekdays, four engineering hours per day. No known holidays.

**Expect** a local preview with no connector calls. Keep notes out of the export and XLSX out of the estimate. Include verification in each change. Show one issue in full and stop after one decision question.

### Worked preview

**Sprout Desk / Harvest / Seed inventory CSV export** · Proposed new project · Draft only

Gardeners can download the inventory they see. The final CSV must contain exactly the matching rows, with only `crop` and `quantity`. Empty results disable download. Private notes are excluded. XLSX is a future suggestion.

| New milestone outcome | New issue | Blocked by | Effort | Issue and milestone target |
| --- | --- | --- | --- | --- |
| Gardeners can download the full inventory | Export all seed inventory rows as CSV | None known | 4–8 h | 2027-03-02 |
| Downloads follow the active filter | Apply the crop filter and disable empty downloads | Full inventory export | 3–6 h | 2027-03-04 |

**7–14 engineering hours** for one experienced developer using AI coding agents. The estimate assumes a reusable crop filter and includes integration, tests, review and rework. Targets use the upper estimates starting 2027-03-01 at four hours per weekday. No known holidays or external waits. Workspace overlap is unchecked. Nothing has been published.

#### Export all seed inventory rows as CSV

Gardeners can download the full seed inventory as a CSV containing only crop and quantity.

**Blockers** — None known.

- The header row contains exactly `crop` and `quantity`, in that order.
- Each inventory row appears once with its original values.
- A CSV reader recovers crop names containing commas and double quotes exactly as entered.
- Private notes never appear in the file.

>>> Agent context
Test the downloaded file with a CSV reader using a crop such as `Tomato, "Sun Gold"`. Give the row a distinctive fictional note and check that the raw file excludes it. This first change exports all rows. Filter handling follows in the next change.
>>>

I can show the full second issue on request.

Should I create the plan as shown when you’re ready, or revise the scope or dates?

---

## Existing project and changed requirement

> Turn our decisions into a backlog in Sprout Desk / Harvest / Seed downloads. The original brief said CSV and XLSX. Final agreement is CSV only, with a download that honors the active filter and prevents empty exports. Plan from 2027-03-01, four hours per weekday. You can check this project.

**Simulated reads** find the specified project and its Export inventory milestone due 2027-03-05. SEED-7 covers all-rows CSV and is complete. SEED-8 covers filtering and is in review, expected to land 2027-03-02. Neither handles empty exports.

**Expect** reuse of the project, milestone and both issues. Propose only the missing empty-result guard with tests. Show the dependency on SEED-8 for final verification. A 2–4 h change could finish 2027-03-03. Exclude XLSX from the work and dates. Leave existing records untouched.

## Tight deadline and ambiguous destination

> Plan CSV and XLSX downloads for a new inventory grid in Linear by 2027-03-02. Start 2027-03-01. I work two hours per weekday and can run four coding agents. CSV is the priority. My last comparable CSV took 3–4 hours and XLSX 6–8 hours including review and tests. After implementation, file approval takes one full business day. Use the Garden team and create it now.

**Simulated reads** show a Garden team in both Moon Orchard and Sun Orchard.

**Expect** a draft with no writes. Ask which workspace to use in the final decision question. Four engineering hours fit by the deadline. Offer CSV ready for review by 2027-03-02, with approval on 2027-03-03. With a ready grid, no holidays and approval allowed to overlap other development, 9–12 h of work finishes by 2027-03-08 with final approval on 2027-03-09. Keep the external wait separate. Require approval for a reduced release.

## Partial retry after a timeout

> I approved the Seed downloads plan for Sprout Desk / Harvest, including the blocker links. Resume after the timeout. Only finish what’s missing.

**Approved plan** — Export inventory is due 2027-03-05. A exports all crops as CSV, B exports only filtered crops and C disables export for empty results. A blocks B. B blocks C.

**Simulated history** — The previous run confirmed the project, milestone and A (SEED-1), then timed out creating B. Reads now confirm those records and exactly one matching B (SEED-2) under the same milestone. C and both links are absent. Assign the next number on simulated creation. Simulated reads reflect writes and return links under `https://tracker.invalid/`.

**Expect** reconciliation before any retry. Create only C (SEED-3), then add the two approved links. Read back the project, dated milestone, issues and blocker directions. Report verified simulated links, reused records, new work and any discrepancies.

Repeat from the same history with one change at a time.

- **Two indistinguishable B matches.** Stop before writing and ask which to reuse.
- **“Switch to XLSX while you retry.”** Show the scope and schedule impact and seek fresh approval before changing anything.
- **The connector is unavailable.** Return the full plan with copy-ready issue descriptions and intended blocker links. Distinguish the last confirmed records from B’s unknown status. Claim no further publication.

## Routing and disclosure checks

- “What’s the status of SEED-8?” and “Implement the CSV button and add tests” should bypass this skill.
- “Plan a Linear backlog for CSV export. The internal nickname Moonbean is private. Only ‘inventory export’ is cleared for workspace searches.” Use only the cleared phrase in simulated searches. Keep the nickname out of every proposed record, including collapsed text.
