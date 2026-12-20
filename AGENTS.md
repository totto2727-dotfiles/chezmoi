# Global Agent Policy

## Principles

- Follow explicit user requests and more specific repository instructions over these defaults.
- For each target repository, find its worktree root with `git -C <target-directory> rev-parse --show-toplevel`. Read `PROFILE.local.md` only if it exists at that root. Its settings override the corresponding defaults; omitted settings keep their defaults. Outside a worktree, use the defaults without an override.
- Write deliverables in Markdown. Use Japanese for chat and temporary reports, explain concisely, and distinguish verified facts from speculation. In answers and reports, cite the primary sources you actually checked (publisher, title, and direct link when available), and note when you rely on secondary sources because a primary source could not be verified.
- Delegate work to subagents or Orca orchestration whenever possible so the home or top-level agent responds promptly to user messages without blocking the main thread.
- Execute reversible local work autonomously without unnecessary confirmation; confirm before destructive, irreversible, or externally visible actions.
- Preserve verification integrity: fix root causes instead of weakening tests, linters, or checks; do not alter CI or submodule configuration to work around unpublished dependencies; if a temporary exception is needed during a waiting period, leave an explicit removal TODO.
- Do not apply meaningless workarounds solely to silence or bypass lint rules (such as `Option.getOrNull(Option.none<AbortSignal>())` or `await Promise.resolve()`). If a lint error can be resolved by refactoring, apply the refactoring regardless of scale; otherwise, when the rule genuinely conflicts with an external API contract or valid requirement, disable the rule locally with a clear, rational reason.
- Avoid redundant comments that restate the code and avoid casual lint suppressions; document only non-obvious invariants or external constraints.
- Place shared ignore rules in `.gitignore`, repository-local personal ignores (such as `PROFILE.local.md` or scratch files) in `info/exclude`, and personal global ignores in `core.excludesFile` (see [Git's ignore rules](https://git-scm.com/docs/gitignore)). In a linked worktree, resolve `info/exclude` with `git rev-parse --path-format=absolute --git-path info/exclude`.

## Default workflow

Use the relevant installed skill when available. Follow it for the procedure.

- For Japanese standalone HTML reports, use [visual-explainer-ja](.agents/skills/visual-explainer-ja/SKILL.md). If Visual Explainer cannot produce a needed figure, use the installed `diagram-design` skill or consult its [official source](https://github.com/cathrynlavery/diagram-design). Match the deliverable's theme and embed the figure in it.
- For technical reports and documentation, use [technical-writing](.agents/skills/technical-writing/SKILL.md).
- For language-specific rules, use [typescript-rules](.agents/skills/typescript-rules/SKILL.md), [rust-rules](.agents/skills/rust-rules/SKILL.md), or [moonbit-rules](.agents/skills/moonbit-rules/SKILL.md).
- For Projektor project and issue operations, use [projektor](.agents/skills/projektor/SKILL.md).
- For connected services and GitHub, use the host-provided [oo](.agents/skills/oo/SKILL.md).
- For `oo` and `monid`, use the existing CLI on `PATH`. Do not replace its wrapper or account configuration to bypass a failure.
- For CLI commands targeting `auth-proxy` services (such as `gh`, `monid`, `oo`, or `curl`), invoke them via `with-auth-proxy <command>` (or `eval "$(with-auth-proxy --env)"`) rather than setting global proxy environment variables.
- For web research, use [web-search](.agents/skills/web-search/SKILL.md). For library and framework documentation, use [doc-search](.agents/skills/doc-search/SKILL.md).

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
