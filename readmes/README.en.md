![You + Codex. A complete AI dev team.](../assets/banner-en.png)

# AI Development Team (setup-agent-team)

[简体中文](../README.md) · **English** · [日本語](./README.ja.md) · [Русский](./README.ru.md) · [한국어](./README.ko.md)

![Codex Skill](https://img.shields.io/badge/Codex-Skill-20252b) ![Workflow 1.1.1](https://img.shields.io/badge/Workflow-1.1.1-2563eb) ![English instructions](https://img.shields.io/badge/SKILL.md-English-147d64)

Give code exploration, implementation, and verification to different Codex agents. You work with one main chat.

[Install](#install) · [New projects](#new-projects) · [Existing projects](#existing-projects) · [Save and resume progress](#save-and-resume-progress) · [How it works](#how-it-works) · [Update](#update)

## Why do React results show up when I search for Vue?

Imagine you're building a documentation site and get this bug report.

> I searched for React, then quickly switched to Vue. The Vue results appeared for a moment, then the list switched back to React. Can you fix it?

Each search works on its own. Both requests return `200 OK`. The trick to reproducing the bug is to **make the first request finish last**.

| Role | What they do |
| --- | --- |
| Lead · Main chat | Confirm the expected behavior with you and limit the fix to the frontend search component |
| Scout | Trace the path from the search box to the code that updates the list and find where a stale response can overwrite newer results |
| Verifier | Write the steps to reproduce the bug, run them on the original page, then independently repeat them after the fix |
| Builder | Give each request a sequence number so only the latest request can update the list |

**Would a 300 ms debounce fix it?** Once the React request is in flight, debouncing can't control when it returns. To test the fix, wait for the page to show Vue results, then release the React response. The list should still show Vue results.

## Install

Use a Codex client that supports custom subagents. Choose one of these methods to install the skill once for your user account.

### Ask Codex

Send this in a Codex chat.

```text
Install setup-agent-team from https://github.com/FatUltraman/setup-agent-team
as a user-level skill available to all projects.
Verify that both SKILL.md and references/git.md are installed. Do not set up a team in any project yet.
```

### Use Git

Run this in PowerShell or a macOS or Linux terminal to install the default branch.

```bash
git clone https://github.com/FatUltraman/setup-agent-team.git "$HOME/.agents/skills/setup-agent-team"
```

### Install manually

Download `setup-agent-team.zip` from [Releases](https://github.com/FatUltraman/setup-agent-team/releases) for v1.1.1 or later. Extract the entire `setup-agent-team` folder to the location shown below. If the package is unavailable, save [SKILL.md](../SKILL.md) and [references/git.md](../references/git.md) using the same layout.

| System | Installed folder |
| --- | --- |
| Windows | `%USERPROFILE%\.agents\skills\setup-agent-team` |
| macOS / Linux | `~/.agents/skills/setup-agent-team` |

```text
setup-agent-team/
├── SKILL.md
└── references/
    └── git.md
```

The skill reads the Git rules only when needed. It requires no extra Python or Node.js installation. Your project still needs its usual development tools.

Type `$setup-agent-team` in Codex and check that you can select it. Restart Codex if it doesn't appear. If you've installed it before, check the old location to avoid duplicate entries. See [Codex Skills](https://learn.chatgpt.com/docs/build-skills).

## New projects

Open the project folder in Codex, start a chat, and choose one of the prompts below.

> [!IMPORTANT]
> Sending `$setup-agent-team` by itself in a new, empty directory starts the demo. If you want to discuss requirements first, explicitly skip the demo as shown below.

### Set up the team without writing code

```text
$setup-agent-team

Set up the AI development team for this project. Skip the demo.
Do not write application code or choose a technology stack yet.
Keep existing materials and leave open decisions for later discussion.
Write the project docs in English, then wait for my next instruction.
```

After setup, consider opening a fresh chat in **the same project directory** to load the new instructions and roles. Then describe your project.

```text
I'd like a personal expense tracker with category summaries and data export.
Let's discuss requirements and technical options first. Don't write code yet.
```

### Start with a task

```text
$setup-agent-team

TASK: Build a local Markdown notes app with create, edit, and search.
Store notes in local files. Verify that a saved note is searchable after a restart.
```

If you have a specification, try “Read the spec and propose a design. Wait for my approval before coding.” Add a `SCOPE` line to limit implementation to specific files or directories.

### Run the demo

In an empty folder set aside for experimenting, send just this line.

```text
$setup-agent-team
```

Codex uses an available runtime to build a release notes formatter. The Verifier opens the exported Markdown file and checks the version, Unicode characters, and entry order. A blank entry should produce an error and no file.

## Existing projects

For a project already underway, **prepare the handoff in the original chat and continue in a fresh chat in the same project**. Some decisions may exist only in the conversation.

### 1. Set up the team in the original chat

At a natural stopping point, send this prompt.

```text
$setup-agent-team

Set up an AI development team for this project. Use the available chat
context and project materials to summarize confirmed requirements,
design decisions, rejected proposals, and development conventions.

Distinguish completed work, work in progress, and approved work still to do.
List open questions and next steps. Write the handoff in the team handbook.
Link to existing docs and mark anything you cannot verify as pending.

Preserve the project structure, application code, and uncommitted changes.
Only set up the team and prepare the handoff. Skip the demo and stop there.
```

If the original chat is unavailable, point Codex to key documents and supply any decisions that still apply but were never written down. A new chat may have limited access to earlier discussions.

### 2. Review the handoff

Check unfinished work and open decisions in `docs/agent-team.md`. Make sure `AGENTS.md` still includes your project conventions.

`READY FOR TASK` means the team is configured. Check the activity log to see which agents actually ran.

### 3. Start a new chat in the same project

Use this read-only check to see what the new chat understands.

```text
Read AGENTS.md and docs/agent-team.md.
Check whether team_scout, team_builder, and team_verifier are available.

Ask team_scout to investigate current progress and team_verifier to
identify the acceptance criteria for the next task. Actually run both.

Report which agents ran, confirmed decisions, unfinished work, and where
you'd resume. Flag what you couldn't verify. Keep this read-only.
Do not edit files or start implementation.
```

This check leaves the Builder idle. Review its work and the verification results on your first implementation task.

## Everyday use

You normally set up each project once. After that, describe what you need directly in chat.

**Discuss a design**

```text
Review the database design. Let's discuss migration risks before changing any code.
```

**Fix a bug**

```text
Clicking Save twice quickly creates duplicate records. Reproduce it, then fix it.
Test by double-clicking Save in the UI and counting the new rows in the database.
```

**Get an independent check**

```text
Ask team_verifier to verify the fix independently through the search page.
Search for React. Once the request goes out, switch to Vue.
Return the Vue response first and the React response last.
Report what the page showed after each response and which checks you couldn't run.
```

## Save and resume progress

**Stay in the same chat while working on the same task.** If context is missing after compaction, the team checks the handoff. When switching phases, save progress and open a new chat in the same project folder.

After a milestone, a confirmed decision, or a sync request, the Lead updates only changed facts in `docs/agent-team.md`. On resuming, the team checks relevant code, Git status if available, and `RUN.md` as needed. This saves decisions and progress without copying the whole chat or relying on advance notice of compaction.

For existing projects, [update](#update) the project workflow once. Then use these prompts directly without invoking the skill again.

**Save in the current chat**

```text
Save our progress, including decisions, rejected options, unfinished work, and the next step. Only update the handoff. Do not implement or commit anything.
```

**Resume in a new chat or after compaction**

```text
Resume from the handoff. Check the current code and summarize where we stopped, open questions, and the next step. Stay read-only until I confirm.
```

## How it works

```mermaid
flowchart TD
    A["Lead clarifies the task"] --> B["Scout explores the code"]
    A --> C["Verifier plans checks"]
    B --> D["Set scope and run baseline checks"]
    C --> D
    D --> E["Builder implements"]
    E --> F["Verifier checks the result"]
    F -->|Pass| G["Report results and evidence"]
    F -->|First failure| H["Builder makes one repair"]
    H --> I["Verifier repeats the checks"]
    I -->|Pass| G
    I -->|Failed or blocked| J["Report issues and open work"]
    F -->|Blocked| J
    G --> K["Record and review the run"]
    J --> K
```

### Decide how to test before coding

When possible, the Scout explores the code while the Verifier plans the checks. The Lead waits for both, then fixes the scope, acceptance criteria, and test commands. For bugs, reproduce the failure first and record unrelated baseline failures separately.

### Separate implementation from verification

The Builder implements the change and leaves the acceptance criteria and independent test fixtures alone. The Verifier gets the task, baseline, and actual changes, then checks the result through the user's entry point. The Lead withholds the Builder's verdict.

After the first failure, the Builder gets one repair attempt. If the same checks still fail or a required check can't run, the team stops and explains why.

| Status | Meaning |
| --- | --- |
| `PASS` | Every required check ran and passed |
| `PARTIAL` | Some work or verification remains |
| `BLOCKED` | The team cannot proceed |
| `READY FOR TASK` | The team is configured and waiting for a task |

## How the workflow improves

Suppose the last two schema changes broke upgrades from older databases, and both failures surfaced only during final verification. The team can use the evidence in `RUN.md` to propose a change.

```diff
  Check database reads and writes.
+ For schema changes, test the upgrade on a copy of the previous version's database first.
```

The team proposes at most one change per run. After your approval, it compares the two workflows from the same starting point with the same task, model settings, budget, and checks. For example, did the number of repairs drop while all required checks still passed?

Keep the change only if the checks pass and the metric improves. Mark inconclusive comparisons `UNVERIFIED`. Improvements apply to project procedures and role instructions. They do not train the model or expand permissions.

## Files in your project

Installing the skill and setting up a project are separate steps. During setup, Codex creates or extends six files in the target project.

| File | Purpose |
| --- | --- |
| `AGENTS.md` | Project entry points, delegation rules, and definition of done |
| `.codex/agents/team_scout.toml` | Scout instructions |
| `.codex/agents/team_builder.toml` | Builder instructions |
| `.codex/agents/team_verifier.toml` | Verifier instructions |
| `docs/agent-team.md` | Handbook, workflow version, project context, and handoff |
| `RUN.md` | Roles used, commands, results, and checks skipped |

Setup and updates check for Git. If it's unavailable, Codex tells you once and continues without asking you to install it. Local version control is opt-in per project. For an existing project with no commit history, the team first saves a snapshot. If a repository has pending changes, you choose how to handle them first.

When enabled, the main chat commits verified setup, workflow updates, and individual tasks separately. It never pushes to GitHub automatically. `RUN.md` stays local by default. Existing tracking rules are preserved.

Each project maintains its own files. Before publishing, review handoffs and run logs for credentials, customer data, and internal paths.

## Update

**Update the user-level skill first.** For an unmodified Git installation tracking the default branch, run this command.

```bash
git -C "$HOME/.agents/skills/setup-agent-team" pull --ff-only
```

For a manual update, put `SKILL.md` and `references/git.md` from the same version in your existing installation. Preserve local edits. When upgrading from v1.0.0, add the `references` subfolder.

**Choose which projects to update.** Updating the local skill leaves existing projects untouched. Open a target project and send this prompt.

```text
$setup-agent-team

Update this project's workflow to match the installed skill.
Keep project conventions, custom roles, design decisions, handoff notes, and run history.
Make only necessary changes, verify the configuration, and summarize the changes and version.
```

## FAQ

<details>
<summary>Do I need a new chat?</summary>

Keep using the current chat if it has loaded the new roles and instructions. Otherwise, open a chat in the same directory and use the continuation prompt from the setup report. You don't need to run setup again.

</details>

<details>
<summary>Do I need to choose a particular model?</summary>

The role files inherit the session's model and reasoning settings by default. The skill does not pin a model.

</details>

<details>
<summary>What if I already have AGENTS.md or don't use Git?</summary>

Codex should preserve existing instructions and stop to explain conflicts with ongoing work. You can onboard without Git, though comparing changes and preparing isolated copies may be harder.

</details>

<details>
<summary>Does this save tokens?</summary>

Subagents read context and use tools individually, so they usually consume more tokens than a single agent on the same task. For small edits, ask the main chat to handle them directly.

</details>

<details>
<summary>How do I know the subagents ran?</summary>

Check subagent activity in Codex and the roles recorded in RUN.md. If subagents are unavailable, the main chat should disclose any sequential fallback. A read-only role instruction is a working agreement. Subagents inherit the parent session's permissions.

</details>

<details>
<summary>Can I use this with other coding assistants?</summary>

The workflow uses Codex project instructions and custom agents. Compatibility with other clients has not been verified.

</details>

## Limits and feedback

Verification depends on the available test environment. Simulation alone tells you how the simulated scenario behaved. Check the actual commands and observations in the report before drawing conclusions about real hardware.

Issues and pull requests are welcome, especially for missing context during onboarding, bugs caught by independent checks, and measurable workflow improvements. Remove sensitive project details before sharing examples.

## Credits

The division of roles, independent verification, and workflow experiments draw on [@beamnxw's Agent Engineering prompt](https://x.com/beamnxw/status/2134315211058282628). This project packages the workflow as a reusable Codex skill and adds handoffs for existing projects and incremental updates.

See [SKILL.md](../SKILL.md) and the [Git reference](../references/git.md) for the instructions. [LICENSE](../LICENSE) covers original material in this repository. External references belong to their respective authors.

- [OpenAI · Agent Skills](https://learn.chatgpt.com/docs/build-skills)
- [OpenAI · Subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents)
- [OpenAI · AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md)
- [OpenAI · Harness Engineering](https://openai.com/index/harness-engineering/)

## Star History

<a href="https://www.star-history.com/?repos=fatultraman%2Fsetup-agent-team&amp;type=date&amp;legend=top-left">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=fatultraman/setup-agent-team&amp;type=date&amp;theme=dark&amp;legend=top-left" />
    <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=fatultraman/setup-agent-team&amp;type=date&amp;legend=top-left" />
    <img alt="Star History Chart" src="https://api.star-history.com/chart?repos=fatultraman/setup-agent-team&amp;type=date&amp;legend=top-left" />
  </picture>
</a>
