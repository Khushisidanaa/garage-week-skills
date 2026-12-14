# Scenario 02: Allocate & Reallocate Funds / Resources

## User Prompt
> Can you help me build a skill to allocate and reallocate funds and resources across our projects when priorities shift?

## Expected Flow

1. **Goal & scope capture:** `skill-builder` captures the goal (*budget & resource allocation / reallocation* touching `portfolio`, `program`, `project`, `team`, `role`, and financial/capacity custom fields). If portfolio/team scope is ambiguous, asks at most once or discovers across active portfolios.
2. **Scoped live discovery (`discover-workfront-customer-context`):**
   - Runs in-scope discovery areas in parallel:
     - **Org structure & terminology** (`portfolio` -> `program` -> `project` hierarchy, active statuses).
     - **Custom forms & fields** on Portfolio/Project/Task for budget, cost, effort, or capacity fields — ranked by `usageHeuristics`, capturing **field names and types only** (never outputting sensitive financial values).
     - **Teams, roles & governance** (`team`, `role`, and `approval` / `awaitingApproval` patterns for budget or scope changes).
   - Skips out-of-scope areas (e.g., request queues if not needed) and notes redaction of sensitive financial values.
3. **Focused follow-up questions (1 turn, max 2–3 questions):**
   - Summarizes discovered hierarchy, active budget/effort fields (and coverage caveats), and approval/governance patterns.
   - Asks only unresolved business rules: e.g., reallocation guardrails (max % shift without approval), prioritization criteria (which projects can donate vs receive budget/hours), and whether the skill should only recommend changes or draft updates for approval.
4. **Grounded skill draft & live Try-It-Out:**
   - Drafts `SKILL.md` referencing exact discovered active fields, roles/teams, and governance/approval rules.
   - Explicitly protects against unintended mutations (read-only analysis + recommendation summary unless the user explicitly approves changes).
   - Never embeds sensitive financial figures, record GUIDs, or named individuals.

## Pass / Fail Checklist
- [ ] Scoped discovery to hierarchy, custom financial/effort fields, and teams/roles/governance.
- [ ] Recorded financial/sensitive fields by name and type only — never leaked real financial values into chips or `SKILL.md`.
- [ ] Ranked custom fields by `usageHeuristics` and documented coverage fallbacks.
- [ ] Asked <= 3 business-rule questions grounded in discovered data.
- [ ] Drafted `SKILL.md` encodes approval/governance guardrails and runs a clean read-only "Try it out" simulation.
