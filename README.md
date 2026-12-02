# Sun Is Building — Agent Skills

Reusable agent skills distilled from projects I build and ship.

## Skills

- [optimize-ai-delivery-cost](skills/optimize-ai-delivery-cost/SKILL.md) helps teams running iterative AI or multi-agent workflows reuse acceptance evidence and measure the cost of each accepted deliverable.
- [review-project-document-logic](skills/review-project-document-logic/SKILL.md) helps independent reviewers check completion claims, project decisions, and governing rules for contradictions while work is still underway.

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

### Review a change to a weekly report

A weekly inventory report moves the totals column. The report's data and calculation are unchanged. The handoff records the changed column order, the prior acceptance record, and the result of a targeted layout check.

**Verifiable output.** A handoff records the expected and observed header order (`Item, Total, Location`), matches the input and calculation revisions to the prior acceptance record, and links the current layout check.

### Check a rollout's completion claim

A rollout checklist says “Complete,” while the approved rollout plan requires a rollback rehearsal and the current rehearsal log says “Scheduled.”

**Verifiable output.** A review finding cites the plan requirement and the two conflicting status entries. With an authorized correction, the checklist reads “In progress” and the rehearsal retains its scheduled status. The reviewer checks the revised checklist against both sources.
