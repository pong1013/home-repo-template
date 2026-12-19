# Home Repo Template

A lightweight starting point for applying Matt Pocock's
[Home Repo Pattern](https://www.aihero.dev/the-home-repo-pattern) with a coding
agent. Start sessions in one Git repository that holds shared instructions,
knowledge and tooling. Keep the projects as independent Git repositories.

## Quick start

1. On GitHub, select **Use this template** to create your own repository.
   Choose its visibility according to the information you plan to store.
2. Clone it beside your existing projects. For example:

   ```text
   workspace/
   ├── home-repo/
   ├── api/
   └── web/
   ```

3. Open your Home Repo in your coding agent. Use the setup prompt below to
   replace the example pointers in [AGENTS.md](AGENTS.md) with your real projects
   and review the [shared coding standards](docs/coding-standards.md).
4. Start future sessions in Home and name the project or projects involved.

## Personalize with your agent

Paste this prompt into an agent session in the new Home Repo:

```text
Help me personalize this Home Repo using Matt Pocock's Home Repo Pattern.

Read this README and AGENTS.md. Inspect my neighboring Git repositories,
their remotes, project documentation and existing agent instructions.
Leave secret files unread. Find the facts yourself.

Grill me about consequential choices one at a time. Explain what you recommend
and wait for my answer before moving to the next choice. Confirm the projects
I want to include, what knowledge and skills should be shared, and which
instructions should remain project-specific.

Keep the Home Repo lightweight. Replace the example Other Repos pointers in
AGENTS.md with each selected project's name, purpose, relative path and clone
URL. Propose changes to shared coding standards only when useful.

Present the complete file changes and any requested Git operations for my
approval. Keep existing project repositories intact unless I approve a
specific migration. Once approved, apply and verify the plan.
```

## Repository pointers

The navigation section in `AGENTS.md` uses one line per project:

```markdown
- api (Backend service) — ../api — https://github.com/example/api.git
```

Use paths relative to Home when practical. The GitHub clone URL identifies the
expected repository even if its checkout has moved or has yet to be cloned.

## What belongs where

| Home Repo | Target repository |
| --- | --- |
| Navigation pointers and shared conventions | Code, tests and build commands |
| Reusable personal skills or tools | Project-specific skills and instructions |
| Cross-project knowledge and decisions | Project terminology and architecture |
| Shared specifications for cross-project work | Repository-specific issues |

Add shared skills, tools, a glossary or architecture decision records when they
have real content. A new Home Repo can start with the included files alone.
Keep existing globally installed skills where your agent expects them.

## Daily work

Start at Home and name the target when you give your agent a task:

```text
In api, add a health endpoint and verify it.
```

For a cross-project feature, name every participating repository:

```text
Plan a sign-in feature spanning api and web. Confirm the API contract and
how we will verify the integration before implementation.
```

The agent should open the relevant checkouts, follow each repository's
instructions, and verify changes using the appropriate project commands.

The pattern works with ordinary Git and coding agents. Use the instruction
filename your agent loads (for example, `AGENTS.md` for Codex). If you adopt
additional workflows, configure Home and each target according to the
workflow's own documented setup.

## Reference

Inspired by Matt Pocock's [The Home Repo Pattern](https://www.aihero.dev/the-home-repo-pattern).
