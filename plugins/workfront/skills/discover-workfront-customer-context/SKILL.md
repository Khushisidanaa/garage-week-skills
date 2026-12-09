---
name: discover-workfront-customer-context
description: "Given a user's use case and the skill(s) they are trying to build, gather\
  \ a standardized \"Customer Context\" profile from their Adobe Workfront instance\
  \ to ground the new skill. Scopes discovery to what the use case actually needs\
  \ \u2014 org hierarchy and terminology, relevant custom forms/fields, templates\
  \ and workflows, request queues, statuses, teams/roles, and governance \u2014 then\
  \ emits a Markdown summary plus JSON context chips tagged discovered / confirmed\
  \ / needs_input for Skill Builder. Use when a user asks to \"profile our Workfront\"\
  , \"get my Workfront context for building a skill\", or wants grounding context\
  \ for Skill Builder. Read-only \u2014 never creates, updates, or deletes objects."
metadata:
  author: user
---

# Discover Workfront Customer Context

Gather the **Customer Context** a harness needs to ground a new Workfront skill.
The driver is the **user's use case and the skill(s) they are building** — scope
discovery to what that goal needs, not the whole instance. Read-only; works on
any instance without relying on names, IDs, or fields specific to one customer.

## Step 1 — Intake the goal (ask first)

Before querying, establish:
1. **Use case** — what the new skill should do (e.g. "route intake requests",
   "report on campaign projects", "automate onboarding project creation").
2. **Target skill(s)** — what is being built, and which Workfront object types
   it will touch (projects, tasks, issues/requests, portfolios, templates…).
3. **Scope** — which team, portfolio, or request queue the skill serves, if any.

If the user already gave these (including when invoked by `skill-builder`), skip
the questions. If the use case is clear but a scope detail is missing and it
changes what to discover, ask once. Use the answers to pick which discovery
areas below are **in scope** — skip areas the use case does not need.

## Step 2 — Discover (read-only)

Read Workfront through the `query-workfront-data` skill's tools — **load it
first** and follow its sequencing. All facts come from tool calls, never memory.
Sample rather than exhaustively enumerate: a light pass (~15–25 rows per type)
is enough to establish shape and terminology for grounding. If an area is empty,
record "none found" and move on — never let one empty entity stop the run.

**Use parallel subagents for discovery.** The discovery areas below are
independent, so dispatch them as parallel subagents (one per in-scope area)
rather than running them sequentially. Give each subagent the use case, the
target skill(s), its assigned area, and the instruction to load
`query-workfront-data` first and return a markdown section plus context chips.
Run the independent samples within each area in parallel too. Then synthesize
their results into the single Step 3 output.

Discovery areas (include the ones the use case needs):

- **Org structure & terminology** — `portfolio` → `program` → `project`
  hierarchy, naming conventions, whether stock labels are used or renamed, and
  the project statuses actually in use (standard vs custom).
- **Custom forms & fields** — discover candidate custom fields with the schema
  search (`search_workfront_schema` with `include_columns: ["custom"]`) scoped to
  the object types the target skill touches, plus `category` (forms), `parameter`
  (fields), `categoryParameter` (mapping). Group by object type
  (`category_catObjCode`). For each form capture its name and description
  (`category_description`). For each key field capture label, API name
  (`parameter_name`), description (`parameter_description`), data type, and input
  control; dropdown/radio option lists live in `customEnum`. Record form and
  field descriptions as grounding and surface them in the Step 3 output; when a
  description is blank, record "none" rather than inventing one.
  - **Rank by usage pattern, not just existence.** Instances often carry many
    near-duplicate custom fields; most are abandoned. For each candidate read the
    `usageHeuristics` the schema search returns on custom fields —
    `customFieldUsageCount` (adoption), `daysSinceLastUpdate` and
    `updatedPastWeekCount` / `updatedPastMonthCount` (freshness), and
    `updateVelocity` (writes/day). Ground the target skill on the
    actively-maintained, well-populated fields; flag stale or barely-used ones as
    legacy and set them aside. Note that `usageHeuristics` appears on custom
    fields only, not stock fields.
  - **Record coverage caveats.** Usage counts measure writes, not completeness —
    a field used on only part of the relevant population is coverage-partial, so
    capture that and define a fallback. Emit the usage/coverage finding as a chip
    (e.g. `forms.<obj>.<field>.coverage`).
- **Templates & workflows** — `template` / `templateTask`: template families,
  naming conventions, and the recurring workflow pattern they encode (describe
  the pattern, not verbatim task names).
- **Request queues & intake** — queues are projects with a public queue
  definition (`queueDef_isPublic`); the queue's project name is the request
  type. Capture queues, issue statuses in use, and assignment grains
  (user / role / team).
- **Teams, roles & governance** — `team`, `role`, and approval patterns
  (`approval`, `awaitingApproval`, work-approval processes). Summarize the
  governance pattern, not individual records. When the use case touches people,
  assignments, or capacity, check **full team/role/group membership** (not just
  home team/role/group) and check whether specialized capacity/allocation data
  is populated — emit a chip recording what is available vs. absent so the
  skill never fabricates missing data.
- **Data quality, cross-object & historical proxy signals** — never assume a
  primary or declared metadata field (e.g., job role, priority, status,
  estimate, queue mapping, or custom field) is populated just because it exists
  in the schema. Whenever the use case involves recommending, ranking, matching,
  routing, planning, prioritizing, or scoring, sample a small slice (~15–25
  recent active AND completed records across the relevant and related objects)
  to verify:
  1. **Primary field fill rate:** Which declared fields are actually populated
     vs. blank, stale, or inconsistent?
  2. **Behavioral & historical proxies:** When a primary field is sparse or
     absent, look across **related objects and completed history** (completed
     projects, completed tasks, past routed/converted issues, recurring template
     structures, team/project affinity, comment/approval trails) to discover
     what real-world evidence reliably answers the same question in this
     instance.
  3. **Data-hygiene & edge-case traps:** Flag obvious noise present in the
     sample — demo/test/sandbox records, bot/service/integration accounts,
     abandoned or long-overdue backlog items, or unestimated (0-hour / missing-date)
     work — plus any query/API limits encountered (e.g., wide-query timeouts) so
     the generated skill bakes in safe exclusions and query guardrails.
  Emit `signals.<domain>` and `hygiene.<topic>` chips recording which primary
  and proxy signals are reliable vs. sparse, along with the concrete fill-rate
  or pattern observed (no PII or record GUIDs).

Only dig deeper (e.g. pulling full option lists, per-form field inventories)
when the use case specifically depends on that detail.

## Step 3 — Output

Emit two artifacts, scoped to the use case.

### A. Markdown summary
Instance header (instance, run date) → the in-scope discovery areas → a short
note on what was intentionally skipped as out of scope → exclusions.

### B. Context chips (JSON, for Skill Builder)
A fenced ```json block of chips, each:
```json
{
  "key": "forms.issue.intake_fields",
  "value": "Intake forms on Issue capture Priority (dropdown) and Due Date",
  "status": "discovered",
  "evidence": "sampled intake form + fields",
  "object_type": "issue"
}
```
- `status`: **`discovered`** (found in data), **`confirmed`** (user verified
  this run), or **`needs_input`** (ambiguous / not determinable — ask the user).
- Tie chips to the use case: prefer context the target skill will actually use.
- Cite short, non-sensitive `evidence`. Never put record GUIDs or PII in a chip.

## Interaction (ask on ambiguity)

Discover autonomously, but pause to ask when something the skill will depend on
is undeterminable from data — e.g. which of several naming schemes is canonical,
whether a custom-status set reflects real governance, or whether a discovered
historical proxy should substitute for a sparse primary field. Emit those as
`needs_input` chips that include the concrete non-PII pattern observed in live
data (e.g. fill rate and candidate proxy) so the caller can ask sharp,
data-grounded questions in one turn.

## Exclusions & redaction (always apply)

Context is reusable grounding, not a data dump. Drop one-off record GUIDs; keep
entity names and shapes. Describe PII (owners, assignees) as patterns, not named
people. Record that a sensitive field (financials, account data, credentials)
exists and its type, but never its values. Never surface permission-masked
values as real data. Flag and exclude obvious test/demo artifacts.

## Self-check
- [ ] Discovery was scoped to the user's use case and target skills.
- [ ] No hardcoded instance-specific IDs/names in reusable logic (only as
      examples in the generated output).
- [ ] No PII, record GUIDs, or sensitive values in the Markdown or JSON.
- [ ] Every chip tagged discovered / confirmed / needs_input with evidence.
- [ ] Empty entities handled with a graceful "none found".
- [ ] Custom fields ranked by usageHeuristics; actively-maintained fields grounded,
      stale ones flagged, and coverage caveats captured.
- [ ] Primary field fill rates checked; sparse fields paired with cross-object /
      historical proxy signals (`signals.*`) and data-hygiene traps (`hygiene.*`).
