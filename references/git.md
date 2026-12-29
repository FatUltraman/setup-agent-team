# Local Git

## Authorization

Honor the user's project-level choice. If undecided, ask once to allow repository creation and a baseline snapshot when needed, plus automatic local commits after verification. Explain that nothing is pushed. A repository alone grants no permission. If declined, record the choice and continue without Git writes.

## First-time setup

Before edits, check the repository root, branch, history, staged, unstaged, and untracked changes. Reuse the repository or initialize one at the project root. Never nest repositories.

- Pending changes in a pre-existing repository take priority. Ask whether to commit them separately, leave them untouched and commit only team changes, or pause.
- Empty project: commit verified team setup first.
- Existing project without history: review and snapshot project files before writing team files. Commit setup separately.
- Clean repository with history: commit only setup changes on the current branch.

Before staging, create or extend `.gitignore` as needed for build output, caches, secrets, local data, and `/RUN.md`. Track the other five team files by default. Respect existing tracking rules.

On updates, repeat onboarding only if enabling Git for the first time.

## Daily rules

Apply these rules during setup and updates too. Put the applicable daily rules in `AGENTS.md` and record authorization in `docs/agent-team.md`. Omit onboarding instructions.

- Only the Lead writes to Git within the authorized scope. Check status before editing. Preserve unrelated work, including staged changes.
- Commit setup, updates, and independent tasks separately after all required checks pass. Skip incomplete, unchanged, or deferred work.
- Review the diff against the starting state. Commit only intended, non-sensitive changes. Stop if changes cannot be separated safely. Follow project conventions and verify each commit.
- Never automatically create or switch branches, sync remotes, tag, publish, or roll back.
- Record the commit ID or reason for skipping in `RUN.md`. If Git fails or becomes unavailable, preserve work and report uncommitted changes separately from verification results.
