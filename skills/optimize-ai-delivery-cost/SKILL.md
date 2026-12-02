---
name: optimize-ai-delivery-cost
description: Reduce repeated context loading and verification in iterative AI or multi-agent workflows. Use when handing off accepted work, deciding what to recheck after a change, or comparing token use, elapsed time, and rework per accepted deliverable.
---

# Optimize AI delivery cost

## Establish the acceptance baseline

Choose a unit the project can accept independently, such as one report or one batch of approved records. Apply the project's full acceptance criteria on the first delivery. Record the artifact version, applicable requirements, scope, and evidence for each accepted result.

## Hand off and recheck changes

- Include the goal, locations of the current artifact and evidence, what changed, open decisions, and the completion condition. Retrieve history and source material when needed to resolve a question.
- Use diffs, structured records, or scripts to identify changes. Reuse evidence wherever its basis still applies. Recheck the changed items and the constraints and dependencies they affect. Widen the check when source material, requirements, validation logic, or relationships across the artifact change.
- Use fingerprints to locate changes. Confirm separately that existing evidence still covers the current requirements. If impact is unclear, consult the relevant sources and record anything that remains unverified.
- Prefer reproducible checks for structure, duplicates, mappings, and reconciliation. Use model judgment for ambiguous requirements, content quality, conflicting evidence, and exceptions. If a change has no effect on acceptance, record the basis in a brief handoff.

## Measure the next delivery

- When comparing costs, record accepted units and associated runs, cached and uncached input tokens, output tokens, cache writes when available, elapsed time from start to usable output, reasons for human intervention or rework, and the acceptance result. Record shared usage as a range or unknown when it cannot be attributed. Measure elapsed time on the clock across parallel runs.
- Use usage records for tokens, account records for subscription quotas, and billing records for actual charges. Treat each as a separate measure.
- Try incremental verification on the next routine delivery. For a controlled comparison, use the same baseline input, model, settings, and acceptance criteria. Record cache conditions and compare token usage by category, elapsed time, acceptance quality, and rework. Use the evidence to decide which repeatable checks to automate or where a workflow change is warranted.
