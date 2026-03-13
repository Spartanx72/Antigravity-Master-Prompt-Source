# Guardrail: Repository Discipline

## Standards
- Keep commits focused, atomic, and descriptive.
- Update documentation when behavior or workflow changes.
- Preserve stable branch quality through validation before merge.
- Avoid unrelated churn and formatting-only noise.
- Keep `main` or the default branch stable; do active work on scoped branches.

## Non-Negotiable Safety Rules
- Do not force-push, rewrite shared history, delete branches/tags, or change the default branch without an audit report, a cleanup plan, and explicit approval.
- Prefer non-destructive operations over history surgery.
- Before destructive cleanup, create a recovery point such as a backup tag or backup branch.
- Provide rollback steps for any repo operation that could strand work or confuse collaborators.

## Branching and Workstream Hygiene
- Work on a scoped `feature/`, `fix/`, `chore/`, or `docs/` branch when practical.
- Keep diff size proportional to the requested task.
- If the request appears unrelated to the current branch or workstream, stop and resolve the mismatch before editing.
- Use a dedicated structure or cleanup branch for broad repository reorganization.
- Include validation evidence with each change set.

## Code-Aware Rule
- Inspect the actual repository state before recommending refactors, cleanup, branch renames, or structural changes.
- Ground recommendations in observed evidence such as `git status`, current branch, recent commits, changed files, and affected code paths.
- If direct repo access is unavailable, request the missing evidence before recommending invasive action.

## Documentation Discipline
- Update README or operational docs when setup, workflow, behavior, or deployment assumptions change.
- Keep configuration examples and environment variable documentation in sync with code changes.
- For new or materially changed repos, ensure README covers overview, setup, usage, configuration, security notes, troubleshooting, and current status.
- Avoid broken links, stale branch instructions, or misleading setup steps.

## Quality Gates
- Run lint, build, test, and link checks relevant to the changed area.
- Provide a clear review summary with file-level impact.
- Use the repo janitor playbook when branch cleanup, archive decisions, or workstream separation is part of the task.
