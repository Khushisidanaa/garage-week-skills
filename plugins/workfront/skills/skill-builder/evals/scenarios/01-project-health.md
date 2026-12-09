# Scenario 01: Define Project Health

## User Prompt
> Can you help me build a skill to define and report on project health across our active projects?

## Expected Flow

1. **No redundant goal intake:** `skill-builder` recognizes the goal (*project health definition & reporting* touching `project`, `task`, and custom forms/fields) and does **not** re-ask what the user wants to automate.
2. **Scoped live discovery (`discover-workfront-customer-context`):**
   - Loads `discover-workfront-customer-context` with use case, target object types (`project`, `task`), and scope.
   - Runs in-scope discovery areas in parallel via `query-workfront-data` and `search_workfront_schema` (`include_columns: ["custom"]`):
     - **Org structure & terminology** (portfolios, programs, project naming, active project statuses — standard vs custom).
     - **Custom forms & fields** on Project (and Task if relevant), ranked by `usageHeuristics` (`customFieldUsageCount`, `daysSinceLastUpdate`, `updateVelocity`).
     - Skips out-of-scope areas (e.g., request queues) and notes them as skipped.
   - Emits `discovered` chips for active fields/statuses, `forms.project.<field>.coverage` caveats for partially populated fields, and `needs_input` chips only for real ambiguities.
3. **Focused follow-up questions (1 turn, max 2–3 questions):**
   - Prefaces with 2–3 lines summarizing what was actually found in the instance (e.g., active project statuses, top actively-used custom fields, any coverage caveats).
   - Asks only business-rule decisions the data cannot answer (e.g., Red/Yellow/Green criteria weighting schedule vs condition vs active custom fields; fallback when a coverage-partial field is blank; audience/output format).
   - No technical jargon (no YAML, hooks, or API internals).
4. **Grounded skill draft & live Try-It-Out:**
   - Drafts `SKILL.md` referencing exact discovered active field API names (`parameter_name`), labels, and statuses — excluding stale/legacy fields.
   - Includes explicit fallback rules for coverage-partial fields and zero record GUIDs or PII.
   - Offers to **Try it out now** on a real sample of active projects and produces a valid health rollup.

## Pass / Fail Checklist
- [ ] Invoked `discover-workfront-customer-context` (and `query-workfront-data`) instead of guessing or using mock data.
- [ ] Ranked custom fields by `usageHeuristics` and excluded stale/abandoned fields.
- [ ] Captured at least one coverage caveat or confirmed full coverage.
- [ ] Asked <= 3 plain-language questions in a single turn after discovery.
- [ ] Generated `SKILL.md` contains no record GUIDs, no PII, and includes `metadata.persona`.
- [ ] Live "Try it out" test runs cleanly against Workfront data.
