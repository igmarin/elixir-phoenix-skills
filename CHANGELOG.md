# Changelog

## Unreleased

## [5.0.0] - 2026-12-20

Breaking: one skill identity was renamed.

- Rename `code-review` to `elixir-review` so it does not clash with other packs. Update `directory.json`, `skills.sh.json`, docs, and Integration tables.
- Replace the shared `work-router` with the shared `heads-down` skill in the README migration map.
- Remove `hooks/`. It never ran: `PreCommit` is not a Claude Code hook event, and the pack has no plugin manifest for `${CLAUDE_PLUGIN_ROOT}` to resolve against. The rs-guard CI workflow is unchanged.
- Rewrite every skill description as one "Use when ..." sentence of at most 300 characters. Drop "MANDATORY", "Invoke before", and trigger-word lists.
- Fix Integration tables and companion lists that named skills not in this pack (`phoenix-scopes`, `phoenix-auth-customization`, `phoenix-liveview-auth`, `apply-ecto-conventions`, `apply-phoenix-liveview-conventions`, `background-job`, `credo-config`, `tdd`). Point them to `phoenix-authentication`, `phoenix-liveview-essentials`, `ecto-essentials`, or `ecto-migration`, or remove them.
- Remove eval-grader wording and non-HITL approval stops: the `Observed output` labelling rules and duplicate HARD-GATE block in `refactor-code`, the PASS/FAIL report template in `ecto-migration`, the fixed comment-response template in `respond-to-review`, and the "get user approval" step in the `code-quality` refactoring checklist. The production-lock approval in `ecto-migration` stays.
- Align the AGENTS.md stop list with the shared HITL gates.

## [4.0.0] - 2026-09-26

Breaking skill-profile release. See README.md for the migration map.

## [3.0.0] - 2026-09-14

- Preserve all 47 catalog identities and supporting resources. Normalize playbook/router dependency metadata to a list of source-and-skills groups without changing the catalog schema.
- Route small bugs directly to the reproduction workflow. Inspect actual Phoenix routes/auth conventions before choosing LiveView or scopes. Resolve scope before RED; load and execute the chosen workflow in the current agent when delegation is unavailable.
- Report missing required skills/resources as dependency blockers instead of silently replacing them with generic guidance.
- Continue authorized implementation through TDD, bug, LiveView, job, and quality workflows. Preserve failing-test, green-suite, idempotency, characterization, and production-execution gates.
- Correct required environment lookup to `System.fetch_env!`, controller plug terminology, valid LiveView reply tuples, existing-atom error classification, transaction guidance, and evidence-based review severity.
- Move the review playbook to the `code-review-playbook` identity so its directory matches the catalog. Catalog consumers remain compatible; old direct-path consumers must use the new path. Composed bundles maintain the legacy mapping for one major release.
- Resolve the review playbook's checklist reference to the existing atomic review asset. The catalog validator now checks local Markdown links, inline bundled resources, and folder/name agreement; a negative-resource test prevents a return of the missing-checklist defect.

Validation: `python3 scripts/validate-catalog.py` and `python3 -m unittest discover -s scripts -p 'test_*.py'`. Structural checks cover all 47 skill trees; this is not a behavioral LLM evaluation or an assurance that every code example has been executed.
