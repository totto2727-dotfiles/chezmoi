# Global Agent Policy

## Principles

### Instruction priority

- Follow explicit user requests and more specific repository instructions over this global policy.
- For each repository, find the worktree root with `git -C <target-directory> rev-parse --show-toplevel`. Read `PROFILE.local.md` only if it exists at that root. Its values override the corresponding global defaults; omitted settings retain their defaults. Outside a worktree there is no repository override.
- Defaults do not grant permission to publish or disclose information. Do not store credentials in `PROFILE.local.md` or disclose its private contents.

### Scope and proportionality

- Overengineering is harmful. Complexity beyond what the requested outcome requires increases maintenance cost and failure risk without adding necessary value.
- Make the changes needed to achieve the requested outcome. Avoid unrelated cleanup, rewrites, or speculative refactoring.
- Preserve existing work that the task does not require changing.
- Match the quality and validation of temporary deliverables to their intended use. Apply production-grade standards only when requested.
- Validate affected behavior sufficiently to establish correctness. Avoid unrelated or redundant checks.

### Work continuity during questions

- Answer questions while safe work continues. Pause for a user request, a real blocker, or required approval.

### Evidence and uncertainty

- Base investigation conclusions on objective evidence. Consult relevant official documentation and include direct source URLs in research reports.
- Clearly distinguish verified facts, assumptions, and recommendations. Do not present unsupported judgment as fact.
- If authentication, permissions, or another user-controlled prerequisite blocks verification, do not bypass it. Report what remains unverified and what user action is needed.

### Artifact lifecycle

- Keep artifacts with lasting project value in the repository and commit them by default. This includes documentation and regression tests that support continued use or maintenance.
- Keep needed temporary deliverables locally without committing them. Remove unneeded temporary artifacts that you created. Do not delete files belonging to the user or other agents.

### Dependency safety

- Prefer the newest compatible dependency releases that satisfy supply-chain safeguards, including the configured release-age policy.
- Respect the post-release waiting period unless an update is genuinely urgent. Explain the urgency, scope, and risk before applying an exception.

### Automation and maintainability

- Centralize automation entry points in the chosen task runner. Add separate implementation code only when the task runner cannot reasonably express the work.
- Keep downstream customization distinguishable from upstream behavior, and document its purpose and operational impact.

## Default workflow

### Environment

- Use the existing environment. Do not request or recreate configuration unless an actual failure identifies a missing prerequisite.

### Skill selection

Use the relevant installed skill when available. Follow it for the procedure.

- For substantial work, use [poteto-mode](.agents/skills/poteto-mode/SKILL.md).
- For document analysis and drafting, select [ketchup](.agents/skills/ketchup/SKILL.md) for recaps, [technical-writing](.agents/skills/technical-writing/SKILL.md) for technical reports, or [statechart](.agents/skills/statechart/SKILL.md) for state diagrams backed by a TLA+ model.
- For Japanese standalone HTML, use [visual-explainer-ja](.agents/skills/visual-explainer-ja/SKILL.md). If neither the selected pstack skill nor Visual Explainer can produce a needed figure, use the installed `diagram-design` skill or consult its [official source](https://github.com/cathrynlavery/diagram-design). Match the deliverable's theme and embed the figure in it.
- For project and issue management, use [projektor](.agents/skills/projektor/SKILL.md).
- For connected services and GitHub, use the host-provided [oo](.agents/skills/oo/SKILL.md).
- For `oo` and `monid`, use the existing CLI on `PATH`. Do not replace its wrapper or account configuration to bypass a failure.
- For web research, use [web-search](.agents/skills/web-search/SKILL.md). For library and framework documentation, use [doc-search](.agents/skills/doc-search/SKILL.md).
- For personal scratch files and local profile overrides, use the installed `git-excludes` skill or refer to [Git's ignore rules](https://git-scm.com/docs/gitignore).

### Delivery

- Unless the task is local-only, open each independently validated pull request as soon as it is ready. Do not merge merely because a pull request exists.
- Target the user's fork, not upstream. If no base is requested, prefer `main`, then the repository default.
- Use `<worktree-root>/tmp/` for task scratch files when the repository does not specify a location.
- Use English Markdown with one sentence per line for committed documentation, and Japanese standalone HTML for personal reports unless another format is requested.

### Fork divergence records

- Document retained upstream differences in `docs/upstream-differences.md`, unless the repository specifies another location. Record the exact upstream commit, purpose, affected areas, and operational impact. Link the record from a maintained entry point.
- Update the record in the same change as an upstream sync or a change to fork-specific behavior, configuration, or divergent source-submodule revisions.
- Distinguish deployment customization from runtime source changes. State when upstream runtime code is unchanged. Keep the record current and exclude secrets.

## Default accounts

- Use `totto2727-ai <2000.0727.hayato+ai@gmail.com>` as both Git author and committer. Set the identity for the commit without changing shared Git configuration.
- Use the configured OOMOL Proxy connection for GitHub, including `gh`. The connection selects the authenticated account independently of the Git author and committer.
- Open pull requests only in repositories owned by `totto2727` or `totto2727-*`.
