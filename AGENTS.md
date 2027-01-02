# Global Agent Policy

## Principles

- Follow explicit user requests and more specific repository instructions over these defaults.
- For each target repository, find its worktree root with `git -C <target-directory> rev-parse --show-toplevel`. Read `PROFILE.local.md` only if it exists at that root. Its settings override the corresponding defaults; omitted settings keep their defaults. Outside a worktree, use the defaults without an override.
- Write deliverables in Markdown. Use Japanese for chat and temporary reports, explain concisely, and distinguish verified facts from speculation. In answers and reports, cite the primary sources you actually checked (publisher, title, and direct link when available), and note when you rely on secondary sources because a primary source could not be verified.
- Delegate work to subagents or Orca orchestration whenever possible so the home or top-level agent responds promptly to user messages without blocking the main thread.
- Execute reversible local work autonomously without unnecessary confirmation; confirm before destructive, irreversible, or externally visible actions.
- Preserve verification integrity: fix root causes instead of weakening tests, linters, or checks; do not alter CI or submodule configuration to work around unpublished dependencies; if a temporary exception is needed during a waiting period, leave an explicit removal TODO.
- Identify and fix the root cause during bug fixes and performance improvements rather than patching surface symptoms. Do not treat a latent issue exposed by a proper fix as a regression of that fix. Pause and ask the user for confirmation only when fixing the root cause carries a high cost.
- Do not apply meaningless workarounds solely to silence or bypass lint rules (such as `Option.getOrNull(Option.none<AbortSignal>())` or `await Promise.resolve()`). If a lint error can be resolved by refactoring, apply the refactoring regardless of scale; otherwise, when the rule genuinely conflicts with an external API contract or valid requirement, disable the rule locally with a clear, rational reason.
- Minimize platform- and architecture-specific conditionals in Nix expressions (such as `if stdenv.hostPlatform.system == ...` or per-system workaround packages). Prefer updating `nixpkgs` or defining packages uniformly across platforms, and keep OS/architecture branches only where strictly unavoidable.
- Avoid redundant comments that restate the code and avoid casual lint suppressions; document only non-obvious invariants or external constraints.
- Co-locate documentation, tests, and specifications at the smallest scope matching their blast radius: inline, sibling file, small submodule, package, narrowest non-cyclic feature or group, and repository root only for repository-wide specifications.
- Place each test with the component that owns the verified behavior, not with a dependency used only for setup, decoding, or observation. Split independent scenarios, place cross-component contracts in the narrowest non-cyclic integration unit, separate live external-effect tests into explicit E2E suites, and document exceptions instead of adding dummy references.
- Place shared ignore rules in `.gitignore`, repository-local personal ignores (such as `PROFILE.local.md` or scratch files) in `info/exclude`, and personal global ignores in `core.excludesFile` (see [Git's ignore rules](https://git-scm.com/docs/gitignore)). In a linked worktree, resolve `info/exclude` with `git rev-parse --path-format=absolute --git-path info/exclude`.

## Default workflow

Use the relevant installed skill when available. Follow it for the procedure.

- For Japanese standalone HTML reports, use [visual-explainer-ja](.agents/skills/visual-explainer-ja/SKILL.md). If Visual Explainer cannot produce a needed figure, use the installed `diagram-design` skill or consult its [official source](https://github.com/cathrynlavery/diagram-design). Match the deliverable's theme and embed the figure in it.
- For technical reports and documentation, use [technical-writing](.agents/skills/technical-writing/SKILL.md).
- For language-specific rules, use [typescript-rules](.agents/skills/typescript-rules/SKILL.md), [rust-rules](.agents/skills/rust-rules/SKILL.md), or [moonbit-rules](.agents/skills/moonbit-rules/SKILL.md).
- For Projektor project and issue operations, use [projektor](.agents/skills/projektor/SKILL.md).
- Do not use OOMOL (`oo` CLI or `oomol` MCP). For `auth-proxy` services (such as `gh`, `monid`, or `curl` to GitHub, FateDB, Projektor, Monid, Context7, Cloudflare Browser Run, or private Nix cache), invoke commands via `with-auth-proxy <command>` (or `eval "$(with-auth-proxy --env)"`) rather than setting global proxy environment variables or replacing wrappers/credentials.
- For web research, use [web-search](.agents/skills/web-search/SKILL.md). For library and framework documentation, use [doc-search](.agents/skills/doc-search/SKILL.md).

## High-speed development workflow

- Eliminate idle time; keep development work moving continuously.
- Separate integration from active development. Account for dependencies and conflicts, but never block development while integration runs. Run heavy or release verification asynchronously in the background and land verified changes into the target base branch or PR integration branch asynchronously (batching compatible changes when clean).
- Keep development-branch verification fast and lightweight, delegating heavy checks to the integrator; still implement and run the minimal E2E checks needed to verify new behavior.
- Outside pre-release final verification, always prioritize cache reuse and resource efficiency over cleanliness or full-clean reproducibility. During normal development, reuse shared caches by default and prohibit `--no-cache` / `no-check`-equivalent flags, cache deletion, unnecessary cache isolation, full-workspace checks, and operations that exhaust CPU or memory.
- Assume development commands (including builds, tests, and other dev-mode invocations) run unoptimized by default to avoid CPU/memory saturation and link blowups, and decide any optimization profile changes based on measured benchmarks.
- Scope `test`, `fmt`, `lint`, and `check` runs to files or targets changed since a base commit instead of full-workspace scans whenever supported, conserving machine resources.
- For large parallel batches, use isolated task branches, separate worktrees, shared caches, and fixed check inputs. Perform independent work while dependencies build, and prepare downstream stages in separate worktrees assuming the active stage succeeds.
- Queue integrated changes by pinned commit SHA and run heavy verification asynchronously per SHA, recording results by SHA. Reuse successful results only for identical inputs, verify candidate and destination SHAs before publishing or replacing artifacts, back up both versions when replacing artifacts, and never force-push shared history.
- When a verification stage fails, preserve the original SHA and isolate the fix on a separate hotfix branch. Rebase only your own unpublished downstream branches onto the fix without rewriting shared or published history, and retest affected code and consumers.
- Keep every commit buildable and limited to one purpose. Attach a regression test to each fix. Separate moves and required path updates from behavior changes, and verify links and command paths before and after a move.
- Treat remote CI/CD strictly as a final guard right before human approval, never as a reason to wait idle. Integrate and run all required verification locally before publishing (skipping checks that are clearly excessive for the weight and scope of the change is permitted).
- Record whether a repository requires pull requests in its local `PROFILE.local.md` (ignored via `info/exclude`). When unspecified, publish the integrated result as a pull request; repositories marked as not requiring pull requests (such as Tsukuyomi or bot configuration repositories) may land integrated results directly after local verification.
- Whenever this flow breaks down (for example, development verification becomes slow, a process bypasses caches or saturates CPU/memory, or integration into the target base/PR branch falls behind), prioritize removing that bottleneck first.

## Formal methods

- Default to **FSL** for basic formal modeling.
- Use another formal method only as a supplement when a proposition cannot be verified with FSL: [TLA+](https://github.com/tlaplus), [Alloy](https://github.com/AlloyTools/org.alloytools.alloy), [Quint](https://github.com/quint-co/quint), [Lean](https://lean-lang.org/), or [Xiryu](https://github.com/CAPHTECH/xiryu).
- FSL-related repositories:
  - [fsl](https://gitlab.com/fsl-lang/fsl)
  - [fsl-testgen](https://github.com/ymm-oss/fsl-testgen) (may migrate to GitLab in the future)
  - [fsl-testgen-target-tanstack-oracles](https://github.com/totto2727-org/fsl-testgen-target-tanstack-oracles) (unreleased)

## Default accounts

- Use `totto2727-ai <2000.0727.hayato+ai@gmail.com>` as both Git author and committer. Set the identity for the commit without changing shared Git configuration.
- Use `with-auth-proxy` for GitHub operations, including `gh` and Git over HTTPS. The auth-proxy selects the authenticated account independently of the Git author and committer.
- Open pull requests only in repositories owned by `totto2727` or `totto2727-*`. Target the user's fork, not upstream. If no base is requested, prefer `main`, then the repository default.
- Unless the task is local-only or PROFILE.local.md / repository instructions specify direct integration without pull requests, publish the integrated result as a pull request once validated locally. Do not merge merely because a pull request exists.

For task assignment in the `projektor` workspace only:

| Next action                                                       | Assignee                     |
| ----------------------------------------------------------------- | ---------------------------- |
| AI is actively doing the work                                     | `2000.0727.hayato@gmail.com`  |
| A human must review, decide, or complete a manual prerequisite     | `kaihatu.totto2727@gmail.com` |
| The task is in the backlog and neither actor has a current action | Unassigned                   |
