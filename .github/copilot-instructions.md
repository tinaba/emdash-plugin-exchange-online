## Requirements Source of Truth

`docs/requirements.md` is the single authoritative source of truth for all project requirements.

All implementation, architecture, design, testing, documentation, and planning decisions must conform to `docs/requirements.md`.

Other documents may explain, elaborate on, or implement the requirements, but they must not introduce, override, or redefine requirements independently.

If any document, source code, issue, pull request, discussion, or implementation conflicts with `docs/requirements.md`, treat `docs/requirements.md` as authoritative and explicitly identify the conflict.

When a requirement needs to be added, changed, clarified, deprecated, or removed:

1. Update `docs/requirements.md` first.
2. Review the impact on architecture, design, implementation, tests, and documentation.
3. Update affected artifacts to maintain consistency.
4. Do not treat the proposed requirement change as approved until it is reflected in `docs/requirements.md`.

Do not infer new requirements from existing implementation behavior.

Do not convert proposals, design ideas, roadmap items, or future capabilities into requirements unless they are explicitly defined as requirements in `docs/requirements.md`.

## Supporting Project Documents

The following documents are subordinate to `docs/requirements.md`:

- `docs/basic-design.md` — architecture and technical design derived from the requirements.
- `docs/development-guide.md` — engineering and development procedures, including the branch model (§5), required CI gates (§G11), AI coding agent rules (§18), and stop conditions (§19).

The repository does not contain `docs/design.md`, `docs/development-instructions.md`, or `docs/development-progress.md`. Do not assume they exist; cite the actual files above.

If a supporting document conflicts with `docs/requirements.md`, do not resolve the conflict by changing the requirement implicitly. Report the inconsistency and use `docs/requirements.md` as the authoritative source.

## Security & PR Workflow

- Scheduled security sweeps run only on `main` (`.github/workflows/scheduled-security.yml`). If a sweep fails on a newly published advisory against an unchanged lockfile, follow the hotfix flow in `docs/development-guide.md` §5.3: branch from `main`, update the dependency with `npm update <pkg>`, open a PR targeting `main` citing the PR template's approved-hotfix exception, and backport the merged fix to `develop` so the next release cannot roll it back.
- Never hand-edit `package-lock.json` integrity hashes. If the package manager or shell commands are denied by session permissions, report the blocked command instead of working around it.
- All non-hotfix work branches from the latest `develop`, and pull requests target `develop` (development guide §5; §18 rule 2).
- Fill in `.github/pull_request_template.md` completely; record the actual commands run and their results in Test Results.
- After a pull request is merged, delete its remote work branch (`git push origin --delete <branch>`).
