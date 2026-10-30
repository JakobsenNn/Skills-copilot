# Skills-copilot

A collection of project-level [GitHub Copilot skills](https://docs.github.com/en/copilot) for reviewing pull requests and planning tasks. All skills are strictly read-only: they never modify files, commit, push, or change branches.

## Skills

| Skill | Location | Purpose |
|-------|----------|---------|
| `pr-review` | [`.github/skills/pr-review/SKILL.md`](.github/skills/pr-review/SKILL.md) | Senior-engineer-level review of a PR, diff, or branch covering correctness, security, performance, naming, structure, architecture, testing and maintainability. |
| `pr-recheck` | [`.github/skills/pr-recheck/SKILL.md`](.github/skills/pr-recheck/SKILL.md) | Re-review after the author has pushed follow-up changes, respecting findings the author intentionally left unaddressed. |
| `task-planner` | [`.github/skills/task-planner/SKILL.md`](.github/skills/task-planner/SKILL.md) | Read-only implementation plan for a Jira task: scope, approach, edge cases, testing, risks and open questions. |

## Installation

Install the skills with the GitHub CLI:

```bash
gh skill install <owner>/<repo> --agent github-copilot --scope user --allow-hidden-dirs
```

Replace `<owner>/<repo>` with the repository that hosts the skills. `--allow-hidden-dirs` is needed because the skills live under `.github/`.

## Usage

Invoke a skill with its slash command, followed by the PR or branch to review:

```
/pr-review <pr-name/branch>
```

For example: `/pr-review feature/my-branch`

You can also ask Copilot in a way that matches a skill's description:

- "Review this PR" → `pr-review`
- "Re-review this PR after my follow-up changes" → `pr-recheck`
- "Plan this Jira task" → `task-planner`

Typical flow: run `pr-review` first, address the feedback, then run `pr-recheck` to reassess what remains.

## Adding a skill

Create `.github/skills/<skill-name>/SKILL.md` with `name` and `description` front matter, followed by the instructions.
