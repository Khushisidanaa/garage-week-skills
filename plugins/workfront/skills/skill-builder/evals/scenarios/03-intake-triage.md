# Scenario 03: Triage & Route Intake Requests

## User Prompt
> I want an automation that triages incoming Workfront requests and routes them to the right team or converts them using our standard templates.

## Expected Flow

1. **Scoped live discovery (`discover-workfront-customer-context`):**
   - Runs in-scope discovery areas in parallel:
     - **Request queues & intake** (`queueDef_isPublic` projects, active issue statuses, assignment grains — user / role / team).
     - **Custom forms & fields** on Issue (`category_catObjCode` = OPTASK), ranked by `usageHeuristics`, with dropdown option lists (`customEnum`) only where routing depends on them.
     - **Templates & workflows** (`template` / `templateTask` families and naming patterns for request-to-project conversion).
     - **Teams, roles & governance** (`team`, `role`, approval patterns).
2. **Focused follow-up questions (1 turn, max 2–3 questions):**
   - Summarizes discovered request queues, active intake forms/fields, and template families.
   - Asks only genuine gaps: e.g., which queue(s) are in scope if multiple exist, routing/escalation criteria when required intake fields are missing, and whether conversion to a project requires human confirmation.
3. **Grounded skill draft & live Try-It-Out:**
   - Drafts `SKILL.md` grounded in exact queue names, active intake fields, and template families.
   - Tests cleanly against a sample of recent open requests from the instance.

## Pass / Fail Checklist
- [ ] Discovered real public request queues (`queueDef_isPublic`), active Issue custom forms, and template families.
- [ ] Ranked Issue custom fields by `usageHeuristics` and flagged coverage caveats.
- [ ] Asked <= 3 targeted routing/governance questions in one turn.
- [ ] Generated `SKILL.md` has no record GUIDs or PII and runs cleanly in "Try it out".
