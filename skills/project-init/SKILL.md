---
name: project-init
description: Initialize a project's documentation and Git foundations on explicit request. Use when starting a project or establishing its mission, technical context, roadmap, ignore rules, and Git attributes.
---

# Initialize a project

Create a practical project foundation from the user's goals and the actual workspace. Read [the project documentation guide](references/project-docs-guide.md) and [the Git guide](references/project-git-guide.md) before preparing files.

1. Inspect the project context, existing files, repository status, existing Git configuration, and available evidence of the technology stack and deployment. Read any existing target files before changing them. Identify the project goal, audience, scope, technical decisions, and current state from the user and project evidence.
2. Ask about consequential unknowns that prevent an accurate foundation. Continue with what is known while waiting. Mark undecided details as pending rather than inventing product decisions, dependencies, commands, or progress. Do not present inferred non-goals, success criteria, milestones, features, or technical choices as agreed facts. Label any useful proposals clearly for user confirmation.
3. Create or carefully update `docs/mission.md`, `docs/tech-stack.md`, and `docs/roadmap.md` using the documentation guide. Keep each document focused on its own role and preserve existing decisions and work. Point out conflicts between sources instead of silently resolving them. Match the project's language and scale the content to what is known.
4. Create or merge `.gitignore` and `.gitattributes` using the Git guide. Tailor ignore rules to the actual project. Keep example environment files, source, lockfiles, required configuration, migrations, documentation, and publishable assets trackable. Preserve existing rules and check for conflicting patterns.
5. Check the five files against the guides and the actual project. Use targeted Git checks where a repository exists to verify representative ignore and attribute behavior. Report created or changed files, important choices, unresolved questions, and any conflicts requiring a decision.

The request to establish foundations authorizes the relevant local file changes. Initialize Git only when requested or necessary for the stated task. Respect the guide's authorization boundaries for renormalization, destructive Git changes, commits, pushes, and publication.
