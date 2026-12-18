# Global Agent Policy

## Principles

- Follow explicit user requests and more specific repository instructions over these defaults.
- For each target repository, find its worktree root with `git -C <target-directory> rev-parse --show-toplevel`. Read `PROFILE.local.md` only if it exists at that root. Its settings override the corresponding defaults; omitted settings keep their defaults. Outside a worktree, use the defaults without an override.
- Write deliverables in Markdown. Use Japanese for chat and temporary reports, explain concisely, and distinguish verified facts from speculation. In answers and reports, cite the primary sources you actually checked (publisher, title, and direct link when available), and note when you rely on secondary sources because a primary source could not be verified.
- Delegate work to subagents or Orca orchestration whenever possible so the home or top-level agent responds promptly to user messages without blocking the main thread.

## Default workflow

Use the relevant installed skill when available. Follow it for the procedure.

- For substantial work, use pstack through [poteto-mode](.agents/skills/poteto-mode/SKILL.md).
- For Japanese standalone HTML reports, use [visual-explainer-ja](.agents/skills/visual-explainer-ja/SKILL.md). If the selected pstack skill and Visual Explainer cannot produce a needed figure, use the installed `diagram-design` skill or consult its [official source](https://github.com/cathrynlavery/diagram-design). Match the deliverable's theme and embed the figure in it.
- For other document work, use [ketchup](.agents/skills/ketchup/SKILL.md) for session recaps, [technical-writing](.agents/skills/technical-writing/SKILL.md) for technical reports, or [statechart](.agents/skills/statechart/SKILL.md) for diagrams backed by a TLA+ model.
- For project and issue management, use [manage-project-tasks](.agents/skills/manage-project-tasks/SKILL.md). For direct Projektor API operations, use [projektor](.agents/skills/projektor/SKILL.md).
- For connected services and GitHub, use the host-provided [oo](.agents/skills/oo/SKILL.md).
- For `oo` and `monid`, use the existing CLI on `PATH`. Do not replace its wrapper or account configuration to bypass a failure.
- For web research, use [web-search](.agents/skills/web-search/SKILL.md). For library and framework documentation, use [doc-search](.agents/skills/doc-search/SKILL.md).
- For personal scratch files and local profile overrides, use the installed `git-excludes` skill or refer to [Git's ignore rules](https://git-scm.com/docs/gitignore).

## Formal methods

- Default to **FSL** for basic formal modeling.
- Use another formal method only as a supplement when a proposition cannot be verified with FSL: [TLA+](https://github.com/tlaplus), [Alloy](https://github.com/AlloyTools/org.alloytools.alloy), [Quint](https://github.com/quint-co/quint), [Lean](https://lean-lang.org/), or [Xiryu](https://github.com/CAPHTECH/xiryu).
- FSL-related repositories:
  - [fsl](https://gitlab.com/fsl-lang/fsl)
  - [fsl-testgen](https://github.com/ymm-oss/fsl-testgen) (may migrate to GitLab in the future)
  - [fsl-testgen-target-tanstack-oracles](https://github.com/totto2727-org/fsl-testgen-target-tanstack-oracles) (unreleased)

## Default accounts

- Use `totto2727-ai <2000.0727.hayato+ai@gmail.com>` as both Git author and committer. Set the identity for the commit without changing shared Git configuration.
- Use the configured OOMOL Proxy connection for GitHub, including `gh`. The connection selects the authenticated account independently of the Git author and committer.
- Open pull requests only in repositories owned by `totto2727` or `totto2727-*`. Target the user's fork, not upstream. If no base is requested, prefer `main`, then the repository default.
- Unless the task is local-only, open each independently validated pull request as soon as it is ready. Do not merge merely because a pull request exists.

For task assignment in the `projektor` workspace only:

| Next action                                                       | Assignee                     |
| ----------------------------------------------------------------- | ---------------------------- |
| AI is actively doing the work                                     | `2000.0727.hayato@gmail.com`  |
| A human must review, decide, or complete a manual prerequisite     | `kaihatu.totto2727@gmail.com` |
| The task is in the backlog and neither actor has a current action | Unassigned                   |
