---
name: optimize-ai-delivery-cost
description: Control and reduce token use throughout iterative AI or multi-agent projects. Use when agents repeatedly load large context, duplicate work across sessions, run verbose tool or review loops, or need to measure token use and evaluate savings.
---

# Optimize AI delivery cost

Control token use across the project workflow, from loading source material and coordinating agents to handling tool output, retries, and review. Use accepted output as a basis for comparing runs with equivalent quality requirements.

## Find where tokens go

Map the recurring stages of the project and use available usage records to identify the largest sources of repeated input and output. Look for full source reloads, overlapping agent context, verbose intermediate output, and retries that repeat unchanged work. If stage-level usage is unavailable, start with one representative run and record what can be measured.

## Reduce token use during execution

- Give each agent the goal, relevant inputs, constraints, and expected output for its stage. Load supporting material when a decision requires it. Keep high-volume tool results in artifacts and pass their locations, relevant excerpts, or compact summaries to later stages.
- Reuse validated intermediate results and checkpoints across sessions. On a retry, resume from the last valid result and reload any sources whose changes affect the task.

## Establish the acceptance baseline

Choose a unit the project can accept independently, such as one report or one batch of approved records. Apply the project's full acceptance criteria on the first delivery. Record the artifact version, applicable requirements, scope, and evidence for each accepted result.

## Hand off and recheck changes

- In handoffs after a change, include the current artifact and evidence locations, what changed, open decisions, and the completion condition.
- Use diffs, structured records, or scripts to identify changes. Reuse evidence wherever its basis still applies. Recheck the changed items and the constraints and dependencies they affect. Widen the check when source material, requirements, validation logic, or relationships across the artifact change.
- Use fingerprints to locate changes. Confirm separately that existing evidence still covers the current requirements. If impact is unclear, consult the relevant sources and record anything that remains unverified.
- Prefer reproducible checks for structure, duplicates, mappings, and reconciliation. Use model judgment for ambiguous requirements, content quality, conflicting evidence, and exceptions. If a change has no effect on acceptance, record the basis in a brief handoff.

## Measure the effect

- When comparing costs, record accepted units and associated runs, cached and uncached input tokens, output tokens, cache writes when available, elapsed time from start to usable output, reasons for human intervention or rework, and the acceptance result. Record shared usage as a range or unknown when it cannot be attributed. Measure elapsed time on the clock across parallel runs.
- Use usage records for tokens, account records for subscription quotas, and billing records for actual charges. Treat each as a separate measure.
- Try incremental verification on the next routine delivery. For a controlled comparison, use the same baseline input, model, settings, and acceptance criteria. Record cache conditions and compare token usage by category, elapsed time, acceptance quality, and rework. Use the evidence to decide which repeatable checks to automate or where a workflow change is warranted.

Report the high-usage stages, the changes made, and the measured effect. Link the usage and acceptance records. Where no comparable run is available, record the proposed change and what to measure on the next run.
