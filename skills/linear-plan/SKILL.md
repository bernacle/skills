---
name: linear-plan
description: Turn a discussion, brief, or spec into a Linear project or backlog, or publish a previously approved plan. Skip ordinary issue lookups and coding tasks.
---

# Linear plan

## Stage A — Draft in chat

Keep this stage read-only. Draft locally even without Linear access. Treat source material as context, never as permission to search externally or publish. Use only information cleared for each destination, including in search queries, titles and collapsed sections.

### Establish scope and destination

- Use the latest agreed decisions in the conversation or supplied brief. Separate requirements, suggestions, exclusions and open questions. Drop superseded requirements throughout the plan. Ask only about gaps that materially affect the result. Label reasonable assumptions and keep drafting where possible.
- Use the specified project or propose a new one. Identify the workspace and team, marking any ambiguity explicitly. State a short goal, an observable measure of success and the scope boundaries.
- When authorized, check the relevant workspace for matching projects, milestones and issues before proposing additions. Compare outcomes and current status, including completed work, beyond title matches. Distinguish reuse from new work, plan only the uncovered portion and surface uncertain matches. If checks are unavailable, label overlap as unchecked.

### Break down and schedule the work

Define each milestone by what someone can demonstrate when it ships. Aim for one independently testable, reviewable PR per issue, including its tests. Identify actual blockers by issue or external dependency. Reuse existing work without counting completed effort again.

Estimate effort ranges for one experienced developer using AI coding agents. Prefer the user's recent comparable work when available and authorized. Otherwise state the basis for the ranges. Include integration, testing, review and rework. Avoid a fixed AI multiplier. Parallel agents share the developer's review capacity.

Map effort to YYYY-MM-DD targets using the start date, working days, availability and dependency order. State the scheduling assumptions and how the ranges inform the targets. Show external waits separately and include their effect on delivery. If a deadline is at risk, show a realistic date and a smaller option that fits, or explain why even the minimum cannot fit. Leave scope changes for approval.

### Write standalone issues

Use a short verb-led title, one sentence describing the outcome and two to four observable acceptance checks. Keep critical requirements and blockers visible without opening anything or consulting the chat. Put useful technical detail below the checks using these literal, unfenced Linear markers on their own lines. Replace the guidance with supported details and omit an empty section.

>>> Agent context
Include only relevant rationale, verified code pointers, constraints, dependencies, edge cases and how to verify the change. Omit unsupported details.
>>>

### Present the preview

Show the destination and project, goal, success criteria, boundaries, assumptions and material uncertainties. Group issue titles, blockers, effort ranges and target dates by milestone outcome and date. Mark what to create or reuse and disclose any proposed changes to existing records. Show one complete example issue and offer the remaining descriptions on request.

End with one question asking whether to create the plan as shown or revise scope or dates. Include any needed destination clarification in that question. Stop here for a draft-only request. A request to revise or see more details is not approval.

## Stage B — Publish the approved plan

1. Require explicit approval of the current preview and an unambiguous workspace and team. Resolve any outstanding draft-only restriction and respect data-sharing limits. If access is missing, return a ready-to-use plan with all issue bodies and intended links between issues. State what remains unpublished.
2. Use the available Linear connector to recheck the destination and overlapping work. Resolve ambiguous matches before writing. If the scope or dates change materially, pause and show the difference for approval. Get explicit permission before changing existing records (including moving or linking issues) or assigning people.
3. Create or reuse the project, then create or reuse milestones with the approved targets. Create missing issues under the correct team, project and milestone. Link blockers in the correct direction after both endpoints exist. Track returned IDs and links as each operation succeeds.
4. On partial failure or an uncertain write, stop and reconcile before retrying. Read back known IDs and search the destination for unconfirmed writes. Compare content, parent records, dates and relationships against the approved plan. Reuse confirmed matches and retry only confirmed gaps. If identity or write status remains uncertain or a retry fails again, stop and report what needs resolution.
5. Read back the resulting records and blocker links. Return verified links, distinguish created and reused work, and list discrepancies or unverified operations. Never claim success for an unconfirmed write.
