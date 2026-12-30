---
name: setup-agent-team
description: Set up or update a project-scoped Codex AI development team with separate implementation and verification roles, optional local Git commits, and a workflow that improves through measured changes. Use for new projects, onboarding existing projects, or updating an installed team workflow.
---

# Setup Agent Team

Workflow version: 1.1.1

## Mission

Build and exercise a project-scoped AI development team in Codex. Create usable project files.
Limit self-improvement to the project's workflow and role instructions. Do not change the model, permissions, or approval rules.
Once set up, the team must work without invoking this skill again for routine development.

## Input

- `TASK` (optional): A specific task supplied by the user.
- `SCOPE` (optional): Files or directories allowed for implementation.

In an existing project with no `TASK`, finish onboarding and stop at `READY FOR TASK`. Do not invent a change to the application.

## Preflight

1. Inspect project instructions, repository status where available, development tools, and test entry points. Protect existing changes. If required edits overlap user work, explain the conflict and stop before overwriting anything.
2. Check what the current Codex client supports. Do not claim a particular model, subagents, worktrees, or Persistent mode are active unless verified.
3. Keep permissions unchanged. Without user authorization, do not change global configuration, install dependencies, use credentials, make network calls, commit, push, or deploy. Never delete, reset, or clean the user's files.

## Local Git

Check Git availability before changing project files during setup or updates.

- If Git is unavailable, tell the user once and continue without Git. Do not offer installation, install Git, or create a substitute. Preserve any prior choice.
- If the user opted out, continue without Git writes.
- Only if Git is available and the user has not opted out, read and follow this skill's [Git reference](references/git.md). If missing, report the incomplete installation and skip Git writes.

Keep project instructions self-contained. Include only the applicable daily rules or a brief note that Git is inactive. Routine work must not depend on this skill or its files.

## Existing Projects

Read relevant code, project documentation, development conventions, and available conversation context as needed.
Identify the architecture, confirmed decisions, current progress, unfinished tasks, and open questions. Preserve work already done.

Record essential context, links to authoritative resources, and handoff notes in `docs/agent-team.md`. Prefer references to existing documents over duplicating them.
Do not redesign the project, refactor code, or revisit settled decisions as part of onboarding. Mark unconfirmed information as pending.

## Setup

Create or minimally extend `AGENTS.md` with project entry points, build and test commands, delegation rules, the applicable local Git rules, and the definition of done.
Keep it short and preserve existing instructions. Put the full workflow in `docs/agent-team.md`.

Create three standalone TOML files under `.codex/agents/`. Each must define `name`, `description`, and `developer_instructions` using the roles below.
Inherit the current session's model and reasoning settings. Do not hard-code a model or add sandbox or permission overrides.

### team_scout

Map relevant files, interfaces, architectural conventions, and likely failure points. Cite specific paths and supporting evidence. Do not edit files.

### team_builder

Implement changes and repairs within the agreed scope. Follow project conventions. Do not change the agreed acceptance criteria, independent test fixtures, or verification records.

### team_verifier

Define acceptance criteria and checks before implementation. Independently inspect the actual changes and run the checks afterward. Do not modify the implementation.

### Lead

The main session acts as Lead. Understand the request, delegate work, coordinate the team, integrate results, and report to the user.

In `AGENTS.md`, explicitly instruct the Lead to delegate to the named subagents according to the Run workflow below for subsequent development tasks.
If the client has not loaded the new roles, provide one exact prompt for a fresh session. Do not claim those roles ran.
If subagents are unavailable, explicitly label any sequential fallback. Role instructions do not create separate security boundaries.

## Handoff and recovery

During setup and updates, put these rules in the project's `AGENTS.md` so the Lead can use them without invoking this skill again. Keep a short current handoff in `docs/agent-team.md`.

- After a milestone, a confirmed decision, or a request to sync progress, update only changed facts before any related commit. Capture the goal, confirmed decisions and rejected options, completed and pending work, open questions, and next step. Link to evidence in `RUN.md` or project files. Preserve history and skip unchanged entries.
- On resuming work in a new chat or when context is missing (including after compaction), read the handoff first. Check relevant code, Git status if available, and only the necessary run records. If notes are missing or stale, flag uncertainty and resolve material conflicts before acting. Do not assume access to previous chats.
- Respect read-only requests. A progress sync alone does not authorize implementation, a Git commit, or a push. Do not wait for a compaction warning or reread full logs every turn.

## Run

1. When possible, start the Scout's investigation and the Verifier's test planning in parallel. Wait for both. Fix the acceptance criteria, allowed files, exact test commands, and verification methods before the Builder starts.
2. Run the baseline checks. For a bug fix, reproduce the expected failure first. Record unrelated baseline failures separately. A missing runtime or dependency blocks verification and does not demonstrate that the bug was reproduced.
3. Give the Builder the scoped task and acceptance criteria. Use one implementation writer. Do not create worktrees by default.
4. Give the Verifier the baseline, original task, criteria, and actual changed files, including relevant untracked additions. Withhold the Builder's verdict. Verify independently through the entry point the user actually uses.
5. If a required check fails, allow one repair, then repeat the same checks. If a required check still fails or cannot run, stop and report why.
6. If local commits are enabled, follow the project's Git rules after verification passes.

## Starter Demo

Run the demo only in a new project that was empty before setup, with no `TASK` and no request to skip it. Build a local release notes formatter using an available runtime and no new dependencies.

Input version: `1.2.0`. Ordered entries: `["Fix export", "Починка ✨"]`.

Expected Markdown:

```markdown
# 1.2.0
- Fix export
- Починка ✨
```

Check the actual exported file for exact content, Unicode preservation, and entry order. A blank entry must produce an error and no export.
Where supported, keep the Verifier's additional Unicode and ordering fixtures out of the Builder's context. Disclose if that separation was unavailable.

## Improve

Use `RUN.md` to identify an observed failure, unnecessary handoff, or repeated edit.
Propose at most one change to a role instruction or workflow step per run. Show the proposed diff, evidence, and a measurable hypothesis.
Do not apply the change to the active configuration before the user approves.

After approval, compare the original and proposed workflows in isolated copies of the same starting snapshot. Keep the task, model settings, budget, and acceptance checks identical.
Measure a signal such as repair attempts or out-of-scope edits. Retain the change only if all required checks pass and the signal improves.
If a valid comparison was not possible, mark it `UNVERIFIED`. Never improve a score by relaxing checks, expanding permissions, or hiding failures.

## Update

If the project already has a team, do not reinitialize it. When asked to update, compare the installed configuration with this skill's workflow and make the smallest necessary changes.

Preserve project conventions, design decisions, role customizations, handoff notes, proven improvements, and run history.
Do not replace entire files with standard content. Ask the user to resolve substantive conflicts that cannot be reconciled confidently.

Verify the updated configuration, record the workflow version in `docs/agent-team.md`, and briefly summarize the changes. If no update is needed, leave the files untouched.

## Deliverables

Create and maintain these six project files:

```text
AGENTS.md
.codex/agents/team_scout.toml
.codex/agents/team_builder.toml
.codex/agents/team_verifier.toml
docs/agent-team.md
RUN.md
```

In `docs/agent-team.md`, include the workflow version, how to use the team, role boundaries, project context, the local Git policy and scope of authorization, the full Run and Improve procedures, a reusable task example, and troubleshooting guidance.

In `RUN.md`, briefly record the starting state, roles actually used, changed files, commands, observed results, and checks not run. When applicable, record the commit ID or why no commit was made.

End the report with:

`Status | Evidence | Proposed improvement | One next action`

In `Evidence`, distinguish verification results from Git outcomes when applicable. If a required commit failed, report `PARTIAL` or `BLOCKED`.
Use `PASS` only if every required check actually ran and passed. Otherwise use `PARTIAL`, `BLOCKED`, or `READY FOR TASK` as appropriate.
