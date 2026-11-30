# Global Agent Policy

## Principles

- Follow explicit user requests and more specific repository instructions over these defaults.
- For each target repository, find its worktree root with `git -C <target-directory> rev-parse --show-toplevel`. Read `PROFILE.local.md` only if it exists at that root. Its settings override the corresponding defaults; omitted settings keep their defaults. Outside a worktree, use the defaults without an override.
- Defaults do not grant permissions. Do not store credentials in `PROFILE.local.md` or disclose its private contents.
- Preserve existing work. Keep durable deliverables in the repository and commit them. Keep temporary handoffs and working logs local. Use `<worktree-root>/tmp/` for task scratch files unless the repository specifies another location.
- Use the existing environment. Do not recreate configuration or ask for a value unless an actual failure identifies a missing prerequisite. If authentication or permissions block verification, report what remains unverified instead of bypassing the boundary.
- Write committed documentation in English Markdown, one sentence per line. Default to Japanese standalone HTML for personal reports unless the user requests another format.
- For forks, keep a linked `docs/upstream-differences.md` unless the repository specifies another location. Record the exact upstream commit and why each retained difference is necessary, what it affects, and its operational impact. Update the record with the corresponding changes. Distinguish deployment customization from runtime changes.

## Default workflow

Use the relevant installed skill when available. Follow it for the procedure.

- For substantial work, use pstack through [poteto-mode](.agents/skills/poteto-mode/SKILL.md).
- For document analysis and drafting, use [ketchup](.agents/skills/ketchup/SKILL.md) for session recaps, [technical-writing](.agents/skills/technical-writing/SKILL.md) for technical reports, or [statechart](.agents/skills/statechart/SKILL.md) for diagrams backed by a TLA+ model.
- For Japanese standalone HTML, use [visual-explainer-ja](.agents/skills/visual-explainer-ja/SKILL.md). If the selected pstack skill and Visual Explainer cannot produce a needed figure, use the installed `diagram-design` skill or consult its [official source](https://github.com/cathrynlavery/diagram-design). Match the deliverable's theme and embed the figure in it.
- For project and issue management, use [projektor](.agents/skills/projektor/SKILL.md).
- For connected services and GitHub, use the host-provided [oo](.agents/skills/oo/SKILL.md).
- For `oo` and `monid`, use the existing CLI on `PATH`. Do not replace its wrapper or account configuration to bypass a failure.
- For web research, use [web-search](.agents/skills/web-search/SKILL.md). For library and framework documentation, use [doc-search](.agents/skills/doc-search/SKILL.md).
- For personal scratch files and local profile overrides, use the installed `git-excludes` skill or refer to [Git's ignore rules](https://git-scm.com/docs/gitignore).

## Default accounts

- Use `totto2727-ai <2000.0727.hayato+ai@gmail.com>` as both Git author and committer. Set the identity for the commit without changing shared Git configuration.
- Use the configured OOMOL Proxy connection for GitHub, including `gh`. The connection selects the authenticated account independently of the Git author and committer.
- Open pull requests only in repositories owned by `totto2727` or `totto2727-*`. Target the user's fork, not upstream. If no base is requested, prefer `main`, then the repository default.
- Unless the task is local-only, open each independently validated pull request as soon as it is ready. Do not merge merely because a pull request exists.
