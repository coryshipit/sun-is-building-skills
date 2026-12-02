# Sun Is Building — Agent Skills

Reusable agent skills distilled from projects I build and ship.

## Skills

- **Control token use during project execution.** Identify where AI workflows repeatedly load context or redo work, then measure the effect of changes to inputs, handoffs, and retries against the same acceptance criteria. [optimize-ai-delivery-cost](skills/optimize-ai-delivery-cost/SKILL.md)
- **Review project documents for logical consistency.** Compare status claims with current decisions and rules. Document confirmed defects, ongoing work, and risks that still need evidence, then verify any authorized corrections. [review-project-document-logic](skills/review-project-document-logic/SKILL.md)

## Download

1. Open [GitHub Releases](https://github.com/coryshipit/sun-is-building-skills/releases) and choose a version, such as `v0.1.0`.
2. Under **Assets**, select **Source code (zip)** and extract the archive.
3. Open the extracted `skills/` directory and choose one or both skill folders.

While the repository is private, sign in to GitHub with an account that has repository access.

## Install in Cindy or Codex

Copy each selected folder, including its `SKILL.md`, into one of these locations. Create the destination directory if needed.

| Scope | Destination |
| --- | --- |
| One project | `.agents/skills/` inside the project you want to use the skill in |
| All your projects | `~/.agents/skills/` in your home directory |

For example, a project installation of the delivery cost skill should have this layout.

```text
.agents/
└── skills/
    └── optimize-ai-delivery-cost/
        └── SKILL.md
```

## Confirm installation

Open a new session in the target project, then check that the skills you copied appear by name.

- **Cindy.** Type `/` in the message box and look for the installed skill in the suggestions.
- **Codex CLI or IDE extension.** Type `$` to open the skill picker, or use `/skills` where available. [Codex skill documentation](https://learn.chatgpt.com/docs/build-skills)

If a skill is missing, check that `SKILL.md` sits directly inside its skill folder under `.agents/skills/`, then reopen the session.

## Fictional examples

### Reduce repeated context in a weekly reporting workflow

Two agents reload the full inventory history each week, and a formatting retry reruns the data checks. Give each agent the current changes and the inputs it needs. If a retry only affects formatting, resume from the validated data and rerun the affected layout checks.

**Verifiable output.** A comparison of the original and revised runs links to their usage and check results. It shows cached and uncached input tokens and output tokens by stage, identifies which steps were reused or rerun, and records elapsed time, rework, and whether both reports met the same acceptance criteria.

### Check a rollout's completion claim

A rollout checklist says “Complete,” while the approved rollout plan requires a rollback rehearsal and the current rehearsal log says “Scheduled.”

**Verifiable output.** A review finding cites the plan requirement and the two conflicting status entries. With an authorized correction, the checklist reads “In progress” and the rehearsal retains its scheduled status. The reviewer checks the revised checklist against both sources.
