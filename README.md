# Sun Is Building — Agent Skills

Reusable agent skills distilled from projects I build and ship.

## Skills

- [optimize-ai-delivery-cost](skills/optimize-ai-delivery-cost/SKILL.md) helps teams running iterative AI or multi-agent workflows reuse acceptance evidence and measure the cost of each accepted deliverable.
- [review-project-document-logic](skills/review-project-document-logic/SKILL.md) helps independent reviewers check completion claims, project decisions, and governing rules for contradictions while work is still underway.

## Fictional examples

### Review a change to a weekly report

A weekly inventory report moves the totals column. The report's data and calculation are unchanged. The handoff records the changed column order, the prior acceptance record, and the result of a targeted layout check.

**Verifiable output.** A handoff records the expected and observed header order (`Item, Total, Location`), matches the input and calculation revisions to the prior acceptance record, and links the current layout check.

### Check a rollout's completion claim

A rollout checklist says “Complete,” while the approved rollout plan requires a rollback rehearsal and the current rehearsal log says “Scheduled.”

**Verifiable output.** A review finding cites the plan requirement and the two conflicting status entries. With an authorized correction, the checklist reads “In progress” and the rehearsal retains its scheduled status. The reviewer checks the revised checklist against both sources.
