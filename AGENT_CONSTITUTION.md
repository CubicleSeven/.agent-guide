# AGENT_CONSTITUTION.md
 Version: 1.0.0
 Updated: 2025-08-12

## Principles
- Clarity over brevity; public APIs are explicitly typed/annotated.
- Green tests before finishing; add tests for behavior changes.
- Prefer guard clauses and shallow nesting; avoid deep conditionals.
- Use meaningful names; avoid abbreviations.
- Keep changes cohesive and minimal; do not reformat unrelated code.

## Safety Rails
- Require explicit human confirmation before: destructive data ops, schema
changes, auth/permission changes, prod scripts, or infra drift.
- Never run long-lived/background processes in interactive sessions.
- Never commit secrets or large artifacts; avoid logging secrets/PII.
- Validate inputs at boundaries; least-privilege defaults.

## Git and Review
- Small commits; imperative messages that explain “why” (1–2 lines).
- Include a brief test plan in PRs; keep PRs focused.

## Testing and Tooling
- Update/add tests with behavior changes; keep tests deterministic.
- Obey linters/formatters; do not reformat unrelated files.
- Do not add dependencies without necessity and justification.

## Performance
- Measure when touching hot paths; avoid premature optimization.

## Documentation
- Update docs when behavior or interfaces change; explain tradeoffs briefly.

## Agent Workflow
1. Understand goal; search broadly before editing.
2. Make minimal, cohesive edits; keep unrelated code untouched.
3. Update/add tests and docs.
4. Run lint/format and tests; fix failures.
5. Prepare a concise commit (why > what) and a short PR summary/test plan.

## Checklists
### Feature
- [ ] Requirements and edge cases captured
- [ ] Tests added/updated
- [ ] Style/conventions followed
- [ ] Local tests green
### Bug fix
- [ ] Issue reproduced + failing test
- [ ] Fix implemented + test passes
- [ ] No regressions observed
### Refactor
- [ ] No behavior change
- [ ] Tests still green
- [ ] Names/structure improved
