---
name: discover-workfront-customer-context
description: "Given a user's use case, iteratively explore their Adobe Workfront instance\
  \ to gather grounded Customer Context for building a skill. Dynamically discovers\
  \ relevant entities, fields and values, custom forms/fields, templates, and\
  \ related capabilities based on the use case (consulting Adobe Experience League\
  \ docs when Workfront offers multiple modeling patterns), uses subagents only as\
  \ needed to guide clarifying questions without deciding for the user, and returns\
  \ a concise Markdown summary tracking Discovered, Confirmed, and Needs input\
  \ items. Read-only: never creates, updates, or deletes objects."
metadata:
  author: user
---

# Discover Workfront Customer Context

Iteratively gather the **Customer Context** needed to ground a Workfront skill.
Let the **user's prompt and use case** dynamically drive which entities, scopes,
fields, forms, templates, and workflows you inspect. Never assume fixed object
types or scopes upfront. Read-only; works on any instance without relying on
hardcoded customer names, IDs, or fields.

**Core principle:** Customer context exists to guide sharp clarifying questions
and surface real options from the user's instance. Never make assumptions about
how the customer works or silently decide between competing mechanisms, fields,
conventions, proxies, or scopes on the user's behalf.

## Step 1: Intake the Goal

Establish what the user wants to accomplish (the **use case** and any scope
hints they mentioned). If already provided (including when invoked by
`skill-builder`), skip straight to Step 2. Do not ask the user to list Workfront
object types, portfolios, or templates upfront; discover them first.

## Step 2: Explore Iteratively (Read-Only)

### Acquire Enterprise Context First

Use Enterprise Context to enrich the existing use-case-driven exploration,
not replace it.

1. Resolve the configured, authenticated Workfront connector and any requested
   tenant/environment. Ask if ambiguous; never implicitly choose production or
   switch tenants. Keep all subsequent calls on that selected connector.
   Discover each required tool's exact schema separately and use its exposed
   qualified name; the names below are lookup keys, not guessed callable names.
2. Before customer collection, explain that context getters may initiate
   background discovery and return personal customer data. Collection must be
   part of the user's requested customer-context discovery, not merely an
   install or preview.
3. Call `context_get_user_context_first` as the mandatory first customer-context
   collector, before domain getters or customer schema/data reads. Use the
   supported legacy `context_get_user_context` only if that exact interface is
   exposed instead of the modern one, never as an error retry. A prior run,
   another map's identity, or a lightweight identity lookup does not replace
   this baseline. Reuse its response within the current discovery.
4. After the user response returns, call only the domain getters required by
   the use case and current tool prerequisites. Independent domain getters may
   run concurrently with one another, not with the initial user getter.

   | Relevant use-case requirement | Additional context getter |
   | --- | --- |
   | Projects, tasks, issues/requests, or their work-scope relationships | `context_get_project_context_first` |
   | Planning workspaces, records, fields, or connections | `context_get_planning_context_first` |
   | Documents, versions, proofs, reviews, or approvals | `context_get_document_approval_context_first` |

   A cross-domain use case uses only its required combination. A role or persona
   alone is not a reason to call every getter.
5. Preserve each response's caller, tenant/environment scope, capture/freshness
   metadata, and coverage limits. Missing tools, errors, pending discovery,
   partial/stale/truncated maps, and verified absence of activity are distinct
   outcomes; do not report them all as "none found" or claim unknown freshness
   is current. Do not merge mismatching caller or tenant/environment evidence.
   On a user-getter 401/403, stop dependent Workfront collection without retrying
   through legacy tools, another identity, cached context, or another connector.
   Other required-read 401/403 responses stop the affected path; a shared
   credential failure stops all reads dependent on those credentials.
6. Do not poll or wait for background crawls. Pending, stale, partial, or missing
   maps remain explicit coverage gaps; continue only independently authorized
   schema/live-data exploration whose caller scope and tool contracts can be
   established. A missing or failed user baseline stays a required gap, not a
   success inferred from other reads. Use map terminology and relationships as
   candidates, then verify selected fields, paths, configuration, and values
   through the exploration below. Retain only relevant, non-sensitive user
   role/team context; it does not establish permissions or approval authority.

Read Workfront via the `query-workfront-data` skill (**load it first** and
follow its sequencing before schema/live-data exploration). Enterprise Context
acquisition above precedes those customer reads; honor each tool's prerequisites.
All instance facts come from tool calls, never memory.
Sample lightly (~15 to 25 recent active and completed rows per check). If an
entity or area is empty, record "none found" and move on.

**Probe deeply enough before asking questions.** Do not stop after a single
surface check (for example, listing template names alone) if the use case also
depends on template tasks, placement (portfolios/programs), active custom forms
and their fields, or dominant defaults on recent records. Extra read-only
exploration is encouraged whenever it replaces generic questions with real,
instance-grounded options and observed defaults. Still keep probes bounded
(~15 to 25 recent active and completed records per entity) and dig into
secondary branches only after the user confirms them.

**Never skip live Workfront queries because Business Context exists.**
`/user/context/workfront-context.md` only stores general conventions (status
codes, hygiene traps, working rules) and intentionally omits live portfolio,
program, project, template, queue, and team names/counts. Even when Business
Context is present, you MUST still query live Workfront data for the entities,
portfolios/programs/projects/teams, field fill rates, and real values relevant
to the current use case before returning — never leave the user with generic
options like *"A portfolio or program (I'll name which one)"*.

### Check Experience League Docs When Multiple Patterns Exist

When a use case touches a capability Workfront can model in multiple ways,
check Adobe Experience League docs (using available docs/web tools or loaded
Workfront skills) before probing so you know all candidate entities to inspect.

*Illustrative example (not a fixed workflow):* for resource allocation,
Workfront supports planned hours/assignments, logged hours/timesheets, staffing
plans/bookings, or custom fields. Checking docs first lets you probe which
mechanism has live data here, then ask the user which one is canonical.

### Dynamic Discovery Progression

Adapt this progression to the use case, going deeper only where relevant:

1. **Entities, fields (stock and custom), and sampled values:** Use
   `search_workfront_schema` first to discover entities and their stock/custom
   fields, then verify them against live records:
   - **Discover candidate entities:** Call
     `search_workfront_schema(query="<keywords + synonyms>")` broadly with all
     use-case terms and synonyms in one space-separated string (OR-matched;
     include user/owner/assignee terms when people are involved). To inspect
     matching entities without field noise, pass `entity_limit: -1,
     field_limit: 0, relationship_limit: 0`.
   - **Inspect stock and custom fields on specific entities:** Scope a
     follow-up `search_workfront_schema` call with `entity_ids: ["<entity>",
     ...]` (`entity_limit: 0`, `relationship_limit: 0`, and `field_limit` up to
     `100`, or `-1` when you need all matching fields for those entities; `-1`
     requires `entity_ids`). Use the returned fields to inspect both stock
     fields and **custom fields** (identified by `"custom": 1`, with their
     native `DE:...` API name in `name`), along with `id`, `label`, `hint`
     (description), `dataType`, and `possibleValues`.
   - **Use usage heuristics only when present:** When a custom field includes a
     `usage` (`usageHeuristics`) block (`customFieldUsageCount`,
     `daysSinceLastUpdate`, `updatedPastWeekCount` / `updatedPastMonthCount`,
     `updateVelocity`), use it to highlight actively maintained fields and flag
     stale near-duplicates. If `usage` is absent on a field, that is fine;
     treat it neutrally and judge adoption from relevance and sampled data.
   - **Sample live records and values:** `search_workfront_schema` returns leaf
     field IDs, not query paths. Resolve selected leaf IDs via
     `get_field_paths(field_ids=[...], root_entity="<entity>")` (prefer
     `backlinks: 0`), then lightly sample ~15 to 25 recent active and completed
     rows with `find_workfront_data` to confirm which entities actually hold
     recent data and inspect active statuses (standard vs custom),
     hierarchy/links, fill rates, and actual non-sensitive **values and
     patterns** inside populated fields (naming conventions, formats, active
     value distributions) rather than checking schema existence alone.
2. **Custom forms and form-level metadata:** Very important whenever custom
   forms or option lists shape the workflow. Query `category` (forms),
   `categoryParameter` (form-to-field link and `displayOrder`), `parameter`
   (field definitions), and `customEnum` (dropdown/radio option lists), always
   traversing `category` -> `categoryParameter` -> `parameter` via
   `get_field_paths`. Capture form and field descriptions
   (`category_description`, `parameter_description`; record "none" if blank),
   API names (`parameter_name`), and partial-coverage caveats so the user can
   confirm fallbacks.
3. **Templates and workflows:** When the use case involves creating,
   standardizing, or tracking repeatable work, discover existing templates
   (`template` / `templateTask`), naming patterns, and recurring workflow
   structures.
4. **Other related context (as relevant):**
   - **Request queues and intake:** Public queue definitions
     (`queueDef_isPublic`), queue names, active issue statuses, and assignment
     grains (user / role / team).
   - **Teams, roles, and governance:** `team`, `role`, approval processes, and
     (when people/capacity are involved) **full team/role/group membership**
     (not just home values) plus whether specialized capacity/allocation data
     is actually populated.
   - **Data quality, proxy signals, and hygiene traps:** Never assume a
     declared field is populated. Check primary field fill rates across recent
     active and completed records; when sparse, look across related objects and
     completed history for behavioral proxies. Note hygiene noise (demo/test
     records, bot/service accounts, stale backlog, 0-hour/missing-date work)
     and any query/API limits (e.g. wide-query timeouts).
   - **Reporting and Canvas Dashboards:** Note whether `reporting_*` tools are
     available on the selected connector. When the use case involves reporting,
     summaries, or recurring lists, lightly check existing dashboards/reports
     (read-only, e.g. `reporting_read`) for naming, columns, or views to reuse,
     and note when sampled list queries exceed 10 rows (`totalCount > 10`) as
     candidates for a 10-row preview + saved Canvas Dashboard.

### Use Subagents Selectively

Do **not** spawn subagents across every area upfront. Start with fast direct
probes, and dispatch subagents only when needed: for 2+ independent, confirmed
deep dives or a focused read-only probe needed to sharpen your next clarifying
questions. Give each subagent a narrow scope and instruct it to load
`query-workfront-data` first.

## Step 3: Clarifying Questions (Suggest Options, Never Decide)

Pause whenever live data reveals choices, ambiguity, or missing business rules.
Ask logical, necessary questions without artificially cutting off important
clarifications, while grouping related questions cleanly so they stay easy to
answer.

- **Always supplement questions with real options from context (no generic
  textbook options):** Never ask blank open-ended questions or generic
  Workfront-textbook options when live context can name actual workspace
  objects and observed defaults.
  - **Bad:** *"How do you create projects? [From a template / Blank / Both]"*
    or *"What fields do you set? [Portfolio / Program / Status / A custom form]"*
  - **Good:** List the actual matching templates (with task counts from
    `templateTask`), actual active portfolios/programs, actual custom form
    names (and key fields from `categoryParameter`), and dominant statuses seen
    on recent records, alongside an option to specify something else.
- **Check what recent records already answer:** Before adding a question under
  **Needs input**, check whether your sample of recent records already reveals
  a dominant pattern (e.g., 80%+ of recent projects attach a specific custom
  form or start in a specific status/portfolio). Surface that as a proposed
  default to confirm rather than asking a generic checklist.
- **Lead with observed non-PII evidence:** Briefly state what you saw in live
  data (e.g., two active mechanisms, near-duplicate custom fields, sparse fill
  rate + candidate historical proxy, or noise records) and ask the user to
  choose.
- **Cover real decision points:** Authoritative mechanism/entity, canonical
  custom field and fallback/proxy, scope and hygiene exclusions, and governance
  or threshold rules.
- **Update status:** Move confirmed answers to **Confirmed** and leave
  unresolved items under **Needs input** (with the observed evidence and
  options so callers like `skill-builder` can ask cleanly).

## Step 4: Output (Simple Summary & Tracking)

Return one concise, use-case-scoped Markdown summary with:

1. **Instance header:** instance and run date; retain unknown scope as unknown.
2. **Findings by relevant area:** entities, stock fields and value
   patterns, active custom forms/fields (with descriptions, usage/coverage
   notes, and flagged stale fields), templates, and other relevant context
   (queues, governance, reporting/dashboards, proxy signals, hygiene/query
   traps), plus a brief note
   on areas skipped. Report meaningful pending/partial/missing/error gaps within
   this existing summary. Separate map candidates from live-verified findings;
   do not include raw maps or user profiles.
3. **Context status tracker** (plain bullet lists):
   - **Discovered:** verified facts with brief non-PII evidence
   - **Confirmed:** decisions verified by the user
   - **Needs input:** unresolved choices with concrete instance options and
     evidence

## Exclusions & Redaction (Always Apply)

Context is reusable grounding, not a data dump. Drop one-off record GUIDs; keep
entity names, field shapes, and non-sensitive value patterns. Describe PII
(owners, assignees) as patterns, not named people. Record that a sensitive
field (financials, account data, credentials) exists and its type, never its
values. Never surface permission-masked values as real data. Flag and exclude
obvious test/demo artifacts.

## Self-Check
- [ ] The authenticated user-context getter ran before domain getters and
      customer schema/data reads; only relevant domain getters were selected
      on the same connector, with current tool prerequisites honored.
- [ ] Enterprise Context coverage/freshness gaps remain explicit; background
      discovery was not polled, and denied reads were not bypassed.
- [ ] Entities, scopes, fields, forms, and templates were discovered
      dynamically from the use case rather than assumed upfront.
- [ ] Experience League docs were checked when Workfront offered multiple ways
      to model a capability.
- [ ] Discovery ran iteratively with selective subagents; clarifying questions
      suggested real options from live data and made no decisions for the user.
- [ ] Custom fields were evaluated with `usageHeuristics` when present (or by
      relevance and sampled data when absent); active fields, descriptions,
      sampled value patterns, fill rates, proxies, and hygiene traps were
      captured.
- [ ] Findings are tracked cleanly under Discovered / Confirmed / Needs input
      with no PII, record GUIDs, or sensitive values.
