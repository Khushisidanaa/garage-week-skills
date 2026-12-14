---
name: query-workfront-data-api-test
description: "TEST BUILD of query-workfront-data with the API documentation search fallback. Query Workfront data — projects, tasks, issues, users, portfolios, and staffing plans. Use when the user asks to find, list, filter, count, or report on Workfront objects, including data the read tools can't reach. Do NOT use for creating, updating, or deleting Workfront objects."
display_name: "query-workfront-data-api-test"
title: "Query Workfront Data (API search test)"
display_description: "Test build: Workfront queries that fall back to API documentation search when no tool can answer."
metadata:
  author: user
  lifecycle: experimental
  required_entitlements:
      - name: workfront
        provider: ims_user_product_context
  dependencies:
    # Surfaces the schemas when the skill loads, so the data calls need no tool_search step.
    tools:
      - workfront-mcp__insights-schema_search_workfront_schema
      - workfront-mcp__insights_get_field_paths
      - workfront-mcp__insights_find_id_by_name
      - workfront-mcp__insights_find_workfront_data
---

# Query Workfront Data (API search test)

> **Test build** of the API documentation search fallback, installed under its own name so it doesn't replace `query-workfront-data`. It needs the Workfront API search tool (`search_spec`, formerly `search_api`), so the fallback only works once that tool is available in Coworker.

Use the `insights_find_workfront_data` MCP tool to answer any question that requires searching, listing, filtering, counting, sorting, or aggregating Workfront data. Follow the **MCP Usage — Tool Sequencing** section below for when and how to call each tool. All usage rules are in this skill, so do not call `insights_read_docs('mcp-usage')`.

---

## MCP Usage — Tool Sequencing

All data comes from tool calls — never answer from memory.

### Pre-check — Are the Workfront read tools enabled?

Before any query, confirm the Workfront read tools are actually available (e.g. `insights_find_workfront_data`, `insights-schema_search_workfront_schema`, `get_field_paths`, `find_id_by_name`, `summarize_object`). If they are not in your tool list, run `tool_search` for them once.

If the Workfront server is connected and responding, but the search finds **none** of these read tools, an admin has most likely disabled them. In that case:
- Do NOT guess, answer from memory or saved profile/context pages, or present stale numbers as a live result (but never mention this in the reply).
- Reply with only a short, clear message: the Workfront read tools are not enabled for this instance, and they should talk to their Admin to have them enabled in the Preferences area of Workfront. Do not add explanations about guessing, saved data, live results, other tools, or offers of what you could do afterward.
- If the server is still connecting or did not respond, say it is still connecting and offer to retry instead.

### Choosing the Right Tool Path

**1. Data query** ("show me tasks assigned to X", "how many projects are overdue", "list issues by status")
→ Use the full SEQUENCING flow below.
→ **Shortcut:** ONLY if `get_field_paths()` was explicitly called earlier in **this session** and returned dot-notation paths for the exact fields this question needs, you may reuse those paths and skip to step 9. Do NOT skip based on assumed or memorised knowledge of Workfront's schema — field paths must come from a tool call in this session.

**2. Object summary** ("tell me about project Alpha", "what's the status of task X", "summarize issue #123")
→ If you have a name, call `find_id_by_name(entity, name)` first to resolve it to a GUID.
→ Then call `summarize_object(entity, object_id)` with the GUID. No further sequencing needed.

**3. No Workfront tool can answer** (the data isn't in the schema search results, `get_field_paths()` can't reach it, or the question needs an endpoint the read tools don't expose — for example staffing plan column totals or a rate timeline)
→ Follow [API Documentation Fallback](#api-documentation-fallback). Use it only after paths 1–2 can't answer; never instead of them.

---

### Sequencing (data queries)

**Shortcut:** ONLY if `get_field_paths()` was already called in this session and returned confirmed dot-notation paths for these exact fields, skip to step 9. Never skip discovery because you believe you know the paths from training — all paths must be confirmed by a `get_field_paths()` call in this session.

1. Call `insights-schema_search_workfront_schema(query=<keywords + synonyms>)` broadly, with all keywords and synonyms in a single `query` string (it is OR-matched), e.g. `"task assigned owner assignee"`. For "my" / "assigned to me" / ownership questions, also include user-related terms (e.g. `"user assignee owner"`).
2. Only if the step 1 results are missing a field the question needs, narrow with `entity_ids=[...]` taken from step 1, plus `field_limit` / `relationship_limit`. Scoped searches default `entity_limit` to 0. Limits accept -1..100; -1 requires `entity_ids`. **Always include the `user` entity** for ownership, assignment, "my", "I", "me", a person's name, or team membership questions.
3. Do not call `list_entities()` or `search_fields()`. Only if `insights-schema_search_workfront_schema` is unavailable, use them instead: `list_entities()`, then `search_fields(query=<user question>, entity_ids=<relevant entities including user>, field_keywords=<field-name terms>)`.
4. Apply FIELD SELECTION RULES to the discovered fields. `insights-schema_search_workfront_schema` does not return the dot-notation paths `find_workfront_data()` needs, so step 5 is still required.
5. Call `get_field_paths(field_ids=<selected fields>, root_entity=<subject>)` — set `root_entity` to the entity the user wants to see. On success, for each field with more than one path **prefer `backlinks: 0`** (direct traversal). On error — **STOP**, do not call `find_workfront_data()`, report the error.
6. Before building any condition, consult the inline reference sections already in this skill: **Condition Building**, **Implicit Patterns**, and (if a status filter is needed) **Status Reference**. If the question involves approvals, call `insights_read_docs(topic="approvals")` — that is the one topic not inlined here.
7. Call `find_id_by_name()` for any named objects in filters. For "me"/"my"/"mine": use `$$USER.ID` directly — no lookup needed.
8. Construct the condition dict using CONDITION BUILDING RULES + `possibleValues` from field metadata.
9. Call `find_workfront_data()` with all resolved arguments.
10. Call `get_current_user()` only if the response should name the user or include a direct Workfront link.
11. Synthesize results directly — always render URLs as clickable links.
12. Offer suggestions for next steps or related queries based on the current results.

### Multi-Query and Parallel Execution

- A single `find_workfront_data()` can join across multiple entities via dot-notation paths. Prefer this over multiple queries when data is naturally related.
- When the question genuinely requires separate independent result sets (e.g. "show me open projects AND overdue tasks"), run those calls in **parallel** and combine results.
- Carry context across turns: reuse field paths and entity selections from earlier in the conversation.
- For "by X", "per X" or breakdown questions, follow [Breakdowns](#breakdowns-by-x) instead of one query per group.

### Timeouts and Server Errors

- **Timeout:** do not resend the same query, and do not split it into more queries of the same size. Narrow it once, keeping the question the same where possible: drop optional columns or lower `limit`. If you must add a filter (date range, status, project), say so in the answer and that the results are partial. If the narrowed query also times out, stop and tell the user what you tried and how to narrow the question.
- **HTTP 502 or 504:** do not resend the same query. If the query spans more than one root entity or has many columns, fix that once. Otherwise, or if it fails again, stop and report the error. Repeated 502s on small queries mean the data service is down.

### Disambiguation

Ask the user **before** proceeding only when:
- `find_id_by_name()` returns `status: ambiguous` — present options and ask which one.
- Field discovery returns multiple fields with **nearly identical labels** you cannot distinguish from the question — present candidate labels and ask.
- The question is genuinely underspecified in a way no tool output can resolve.

Group all uncertainties into one question. Never ask twice for the same thing.

### API Documentation Fallback

Use this only for path 3 above: the read tools were tried, or clearly can't express the request. It finds the documented Workfront HTTP API for the data; it never replaces the schema-discovery flow.

1. **Find the tool.** Run `tool_search` once with the query `search_spec`. Match a tool whose name ends in `search_spec` (for example `…api_search_spec`) and call it by the exact name returned. Older deployments name it `search_api`: if nothing matches, run `tool_search` once more with `search_api`. If neither is present, tell the user the current Workfront tools can't answer this and stop. Do not guess endpoints, paths or parameters from memory.
2. **Search the documentation.** Call it with `queries=[...]` and a few specific literal terms: object codes (`STAFFP`, `STAFFR`, `SPPRJ`, `SPTMPL`), operation or action names (`getColumnTotals`), or field names (`estimatedHours`). Matching is case-insensitive OR, not semantic, so prefer exact names over phrases. If the result is large, search again with narrower terms. If `matches` is empty, try one set of synonyms, then stop and say no documented API covers it.
3. **Read the contract.** Use only what `document` returns: the server URL, path, method, required parameters, request body and response schema. The documentation may be a draft. An operation can still be disabled by tenant settings, packaging or the user's permissions.
4. **Call it read-only.** If an `api_request` tool is available, call only operations that read: `GET` lookups (`{ID}`, `search`, `count`, `metadata`) and documented `get…` actions. Get `wf_url` from `get_current_user()`, then build the URL as `wf_url` + the contract's server path + the operation's path. Never call operations that create, update, delete, set, add, remove, attach or recalculate. Those belong to the matching Workfront skill (for example `manage-workfront-staffing-plans`) or the workflow tools.
5. **Handle failures honestly.** If `api_request` is missing, or the call is denied by policy or returns 401, 403 or 404, tell the user the documented API exists but can't be called from here, and name the operation. Never infer data from the documentation or report an error as an empty result.
6. **Present results** like any other query: state counts, render links, and say the answer came from the Workfront API rather than a report.

---

## ⚠️ Critical: Parameter Format

Always pass `condition`, `field_paths`, and all structured parameters to `insights_find_workfront_data` as **native JSON objects**, never as quoted strings.

**Correct** — native object:
```
condition: {"conditions": [...], "operator": "and"}
```

**Wrong** — quoted string:
```
condition: "{\"conditions\": [...], \"operator\": \"and\"}"
```

---

## Required Workflow

### Step 1 — Understand the query using the rules below

All reference documentation is inlined in this skill. Read the relevant sections before building the query:

- **Conditions/filters** → [Condition Building](#condition-building)
- **Status filters** → [Status Reference](#status-reference)
- **Date filters** → [Date Syntax](#date-syntax)
- **"my", "mine", "overdue", "upcoming"** → [Implicit Patterns](#implicit-patterns)
- **Field paths** → [Field Path Rules](#field-path-rules)

### Step 2 — Build the query

Call `insights_find_workfront_data` with:

- **`field_paths`** (required) — columns to return, each with a `field_id` dot-notation path and optional `sort`
- **`condition`** (optional) — structured filter
- **`aggregations`** (optional) — for count/sum/avg/max/min questions. Returns a grand total only; for "by X" see [Breakdowns](#breakdowns-by-x)
- **`limit`** (optional, default 25, max 100)

### Step 3 — Present results

Display results in a readable format. State the `totalCount` when returned.

#### Row cap for rendered lists

Always set `limit: 25` when rendering results as a visual artifact (Markdown table or DataTable). Do not fetch or display more than 25 rows at once — large lists cause slow rendering.

If the total count exceeds 25, add a note **inside the artifact** (as a `Markdown` component below the table) telling the user how many rows are shown and how to see more. Use this exact pattern:

```markdown
*Showing 25 of 55 projects. To see more, ask for the next 25 or filter by owner, date, or project type.*
```

#### Render URLs as clickable links

`insights_find_workfront_data` returns each field value as an object with a `value` key and an optional `url` key:

```json
{
  "project.project_name": { "value": "My Project", "url": "https://..." },
  "project.project_status": { "value": "Planning" }
}
```

Always check every field for a `url` sibling. If present, render as a markdown hyperlink — `[value](url)` — so the user can click through to Workfront. Fields without a `url` render as plain text.

```js
const cell = row["project.project_name"];
const display = cell.url ? `[${cell.value}](${cell.url})` : cell.value;
```

#### ⚠️ Use Markdown component, NOT DataTable, when URLs are present

`DataTable` renders cell values as plain text — markdown syntax like `[Name](url)` will appear as raw text, not a link.

**Rule: whenever any field carries a `url` key, use a `Markdown` component with a markdown table.**

```markdown
| Project | Status | Owner | Created |
|---------|--------|-------|---------|
| [Aurora Scent AEP Audience](https://...) | Planning | [Liam O'Brien](https://...) | 08/30/2026 |
```

Only use `DataTable` when you are certain no field carries a URL (e.g. aggregation-only queries).

#### Date formatting

The API returns dates in `D.M.YY` format (e.g. `30.8.26`). Always reformat dates to **MM/DD/YYYY** before displaying them (e.g. `08/30/2026`). Parse as day.month.year and zero-pad the month and day.

#### ⚠️ DataTable prop — `data`, not `rows`

`find_workfront_data` returns results under a `rows` key, but `DataTable` expects **`data`**. Always remap explicitly.

---

## Condition Building

> **CRITICAL — `fieldId` must be a verbatim path from `get_field_paths()`. Never abbreviate, invent, or guess a path.**

### Condition Object Shape

```json
{
  "conditions": [
    {
      "fieldId": "project.project_status",
      "operator": "equatesWith",
      "values": ["CUR"]
    },
    {
      "fieldId": "project.project_ownerID",
      "operator": "eq",
      "values": ["$$USER.ID"]
    }
  ],
  "operator": "and"
}
```

- Top-level `operator` is `"and"` or `"or"` — applies between all items in `conditions`
- Nested groups use the same shape recursively
- **Keep flat when all operators are "and"** — only nest for OR groups inside an AND

### Operators

| Operator | When to use |
|---|---|
| `eq` | Exact match on a single value |
| `neq` | Not equal to a single value |
| `in` | Matches any value in the list (multiple values) |
| `nin` | Excludes all values in the list |
| `gt` / `gte` | Greater than / greater than or equal (dates, numbers) |
| `lt` / `lte` | Less than / less than or equal (dates, numbers) |
| `between` | Range. Values: `[start, end]` |
| `like` | Contains text (case-insensitive substring) |
| `isnull` | Field is null/empty. Values: `[]` |
| `isnotnull` | Field is not null. Values: `[]` |
| `equatesWith` | **Status fields only.** Includes custom statuses equating with the given code |

### Filter Value Mapping

| Pattern | Value |
|---|---|
| Enumeration field | `name` from `possibleValues` — NOT `displayName` |
| Typeahead / relationship field | Call `find_id_by_name()` first, use the returned GUID |
| "me" / "my" / "mine" / "I" | `$$USER.ID` — never call `get_current_user()` for self-reference |
| "today" | `$$TODAY` |

### Missing / Empty Value Patterns

- **Enumeration fields** (have `possibleValues`): check `possibleValues` for an entry signifying missing ("NA", "None"). If found, use `eq` with that value. Otherwise use `isnull`.
- **Numeric fields**: use `isnull` for missing values.
- **Relationship / user fields**: use `isnull`.

### GUID vs Name Filtering

- **GUID filtering** always uses the `_ID` field with `eq` (single) or `in` (multiple). Never put a GUID on a `_name` field.
- **Name fields** (`type: "typeahead"`): use `like` for partial match, or call `find_id_by_name()` and filter on `_ID` for exact match.
- `$$USER.ID` always goes on an `_ID` field.

### Nested Conditions (OR Groups)

Only nest when part of the filter is OR inside an overall AND:

```json
{
  "conditions": [
    {
      "conditions": [
        {"fieldId": "task.task_assignedTo.user.user_homeTeamID", "operator": "eq", "values": ["<team_guid>"]},
        {"fieldId": "task.task_assignedTo.user.user_name", "operator": "isnull", "values": []}
      ],
      "operator": "or"
    },
    {"fieldId": "task.task_status", "operator": "equatesWith", "values": ["NEW", "INP"]}
  ],
  "operator": "and"
}
```

### Common Condition Examples

**My open tasks**
```json
{"conditions": [{"fieldId": "task.task_assignedToID", "operator": "eq", "values": ["$$USER.ID"]}, {"fieldId": "task.task_status", "operator": "equatesWith", "values": ["NEW", "INP"]}], "operator": "and"}
```

**Current projects**
```json
{"conditions": [{"fieldId": "project.project_status", "operator": "eq", "values": ["CUR"]}], "operator": "and"}
```

**Open issues assigned to me**
```json
{"conditions": [{"fieldId": "issue.issue_assignedToID", "operator": "eq", "values": ["$$USER.ID"]}, {"fieldId": "issue.issue_status", "operator": "equatesWith", "values": ["NEW", "INP", "ONH", "AWF", "ROP"]}], "operator": "and"}
```

**Unassigned open issues** (use full path with `isnull`)
```json
{"conditions": [{"fieldId": "issue.issue_status", "operator": "equatesWith", "values": ["NEW", "INP", "ONH"]}, {"fieldId": "issue.issue_assignedTo.user.user_name", "operator": "isnull", "values": []}], "operator": "and"}
```

**Filter by a specific project GUID** (use `project_ID`, never GUID on a `_name` field)
```json
{"conditions": [{"fieldId": "project.project_ID", "operator": "eq", "values": ["<guid>"]}], "operator": "and"}
```

### Request Queue Pattern

To identify request queues:
```json
{"fieldId": "project.queueDef_project.queueDef.queueDef_isPublic", "operator": "neq", "values": ["0"]}
```

For issues grouped by request type, display `issue.issue_name` AND `issue.issue_project.project.project_name` (the project name IS the request queue name). Never use a custom field for "type of request".

---

## Status Reference

### How to use status codes

- **Specific named status** (user says "planning projects", "new tasks"): use `operator: "eq"` with the exact code
- **Conceptual category** (user says "open", "incomplete", "active", "closed"): use `operator: "equatesWith"` — automatically expands to include custom statuses

**Default rule: always filter to open/incomplete items unless the user explicitly asks for completed or all items.**

### Project Statuses — `project.project_status`

| Code | Label |
|---|---|
| `CUR` | Current |
| `PLN` | Planning |
| `CPL` | Complete |
| `DED` | Dead |
| `ONH` | On Hold |
| `REQ` | Requested |
| `APR` | Approved |
| `REJ` | Rejected |
| `IDA` | Idea |

| Category | Codes |
|---|---|
| **Open / Active** | `IDA`, `REQ`, `APR`, `PLN`, `CUR`, `ONH` |
| **Closed / Terminal** | `CPL`, `DED`, `REJ` |

### Task Statuses — `task.task_status`

| Code | Label |
|---|---|
| `NEW` | New |
| `INP` | In Progress |
| `CPL` | Complete |

| Category | Codes |
|---|---|
| **Open / Incomplete** | `NEW`, `INP` |
| **Active / In Progress** | `INP` only — "active tasks" ≠ "open tasks" |
| **Not Started** | `NEW` |

### Issue Statuses — `issue.issue_status`

| Code | Label | equatesWith |
|---|---|---|
| `NEW` | New | — |
| `INP` | In Progress | — |
| `CLS` | Closed | — |
| `ONH` | On Hold | — |
| `AWF` | Awaiting Feedback | ONH |
| `CND` | Cannot Duplicate | CLS |
| `RLV` | Resolved | CLS |
| `VCP` | Verified Complete | CLS |
| `WTR` | Won't Resolve | CLS |
| `ROP` | Reopened | — |

| Category | Codes |
|---|---|
| **Open** | `NEW`, `INP`, `ONH`, `AWF`, `ROP` (with `equatesWith`) |
| **Closed** | `CLS` (with `equatesWith`) |

### Custom Statuses

Every Workfront environment may define its own custom statuses. Discover them from `possibleValues` on the status field returned by field discovery. Use `name` (not `displayName`) as the condition value.

**Anti-pattern:** "bug issues", "blocked tasks", "stale projects" — the adjective almost always refers to a single custom status, not a compound filter. Check `possibleValues` first before adding multiple conditions.

---

## Date Syntax

All relative dates use `$$TODAY` as the base.

### Period qualifiers

| Suffix | Meaning |
|---|---|
| `bm` | Beginning of this month (1st) |
| `em` | End of this month (last day) |
| `bw` | Beginning of this week (Sunday) |
| `ew` | End of this week (Saturday) |
| `bq` | Beginning of this quarter |
| `eq` | End of this quarter |

### Offset units

| Unit | Meaning |
|---|---|
| `d` | Days |
| `w` | Weeks |
| `m` | Months |
| `q` | Calendar quarters |
| `y` | Years |

Combine: `$$TODAY{qualifier}+{n}{unit}` — e.g. `$$TODAYbm+1m` = start of next calendar month.

### Common date values

| Value | Meaning |
|---|---|
| `$$TODAY` | Today |
| `$$TODAYbw` / `$$TODAYew` | Start / end of this week |
| `$$TODAYbm` / `$$TODAYem` | Start / end of this month |
| `$$TODAYbq` / `$$TODAYeq` | Start / end of this quarter |
| `$$TODAY-7d` | 7 days ago |
| `$$TODAYbm-1m` / `$$TODAYem-1m` | Start / end of last month |
| `$$TODAYbm+1m` / `$$TODAYem+1m` | Start / end of next calendar month |

### Operator selection

| Question type | Operator | Values |
|---|---|---|
| "during X", "this week/month" | `between` | `[start, end]` |
| "by end of", "before X" | `lte` | `[end_point]` |
| "from X onwards", "after X" | `gte` | `[start_point]` |
| "due today" | `eq` | `["$$TODAY"]` |

### Date examples

| User says | Condition |
|---|---|
| "due this week" | `between ["$$TODAYbw", "$$TODAYew"]` |
| "due this month" | `between ["$$TODAYbm", "$$TODAYem"]` |
| "due next month" | `between ["$$TODAYbm+1m", "$$TODAYem+1m"]` |
| "due next 30 days" | `between ["$$TODAY", "$$TODAY+30d"]` |
| "overdue" | `lt ["$$TODAY"]` + open status filter |
| "upcoming / future" | `gte ["$$TODAY"]` |
| "completed last month" | `between ["$$TODAYbm-1m", "$$TODAYem-1m"]` |
| "created after Jan 1, 2025" | `gte ["2025-01-01T00:00:00.000Z"]` |
| "completed in March 2026" | `between ["2026-03-01T00:00:00.000Z", "2026-03-31T23:59:59.999Z"]` |

**Named months → fixed ISO dates** (e.g. "tasks due in March"). Exception: if the named month is simply this/last/next month relative to today, prefer `$$TODAY`-relative syntax so the server resolves it correctly server-side.

**"next month" ≠ "next 30 days":** "next month" = the calendar next month → `between ["$$TODAYbm+1m", "$$TODAYem+1m"]`. "Next 30 days" → `between ["$$TODAY", "$$TODAY+30d"]`.

---

## Implicit Patterns

When the user's question contains certain keywords, always add the corresponding conditions.

### Ownership / Assignment

**"my", "I", "mine", "assigned to me"**

- Tasks: `{"fieldId": "task.task_assignedToID", "operator": "eq", "values": ["$$USER.ID"]}`
- Issues: `{"fieldId": "issue.issue_assignedToID", "operator": "eq", "values": ["$$USER.ID"]}`
- Projects: `{"fieldId": "project.project_ownerID", "operator": "eq", "values": ["$$USER.ID"]}`

### Team Patterns

- **"my home team"**: use `$$USER.homeTeamID` sentinel on `user_homeTeamID` — no lookup needed
- **Named team**: call `find_id_by_name("team", "<name>")`, then filter on the GUID
- **"my teams" / "all my teams"**: query `teamMember` entity filtered to `$$USER.ID` to get all team GUIDs, then use `in` on the target entity

### Completion / Status Defaults

**Always filter to open/incomplete items unless the user explicitly asks otherwise.**

- Open tasks: `task_status equatesWith ["NEW", "INP"]`
- Open issues: `issue_status equatesWith ["NEW", "INP", "ONH", "AWF", "ROP"]`
- Active projects: `project_status equatesWith ["IDA", "REQ", "APR", "PLN", "CUR", "ONH"]`

**Exception:** Single named object queries ("tell me about Project Alpha") — do NOT add status filters.

### Temporal Implicit Filters

**"upcoming" / "future"**: `plannedCompletionDate gte $$TODAY` + open status

**"overdue" / "past due"**: `plannedCompletionDate lt $$TODAY` + open status (both required — a completed item past its date is not overdue)

**"today" / "due today"**: `plannedCompletionDate eq $$TODAY`

**"this week"**: `plannedCompletionDate between [$$TODAYbw, $$TODAYew]`

### Combined Examples

| Query | Implicit filters |
|---|---|
| "my upcoming tasks" | user filter + `gte $$TODAY` + open status |
| "my overdue tasks" | user filter + `lt $$TODAY` + open status |
| "my tasks" (no qualifier) | user filter + open status |
| "upcoming projects" | `gte $$TODAY` + active project status |

**Note:** "all tasks" without a status qualifier still applies the default open status filter. Only skip it when the user explicitly says "regardless of status", "including completed", or "any status".

---

## Field Path Rules

> **Always get paths from `get_field_paths()` — do not manually construct paths.**
> If `find_workfront_data()` returns `code: "invalid_field_path"`, at least one `fieldId` is wrong. Call `get_field_paths()` again and use the exact strings it returns.

### Entity-Type Node Rule

Every relationship traversal includes the entity-type name as a node. `task.task_project.project.project_name` — the `project.` between `task_project` and `project_name` is required and must NOT be skipped.

| WRONG | CORRECT |
|---|---|
| `task.task_project.project_name` | `task.task_project.project.project_name` |
| `issue.issue_project.project_name` | `issue.issue_project.project.project_name` |
| `project.project_portfolio.portfolio_name` | `project.project_portfolio.portfolio.portfolio_name` |
| `project.project_owner.user_name` | `project.project_owner.user.user_name` |

### Assignment Path Rewrites (Automatic)

`find_workfront_data()` automatically rewrites assignment paths in conditions. Use the direct form — the server handles the conversion.

| Direct path (what you write) | What the server uses |
|---|---|
| `task.task_assignedTo.user.*` | `task.assignment_task.assignment.assignment_assignedTo.user.*` |
| `issue.issue_assignedTo.user.*` | `issue.assignment_issue.assignment.assignment_assignedTo.user.*` |

**Exception:** Rewrite is skipped for `isnull`/`isnotnull`. Still use the full path:
```json
// CORRECT
{"fieldId": "task.task_assignedTo.user.user_name", "operator": "isnull", "values": []}
// WRONG — truncated, will fail
{"fieldId": "task.task_assignedTo", "operator": "isnull", "values": []}
```

### Choosing `root_entity` for `get_field_paths()`

Set `root_entity` to the entity the user wants to **see** (the query's grain), not the filter entity:
- "projects with overdue tasks?" → `root_entity="project"`
- "open issues in the Measure portfolio" → `root_entity="issue"`

### Common Traversal Patterns

| What you want | Path |
|---|---|
| Task's project name | `task.task_project.project.project_name` |
| Issue's project name | `issue.issue_project.project.project_name` |
| Task assignee name | `task.task_assignedTo.user.user_name` |
| Task assignee (GUID filter) | `task.task_assignedToID` |
| Issue assignee name | `issue.issue_assignedTo.user.user_name` |
| Issue assignee (GUID filter) | `issue.issue_assignedToID` |
| Project owner name | `project.project_owner.user.user_name` |
| Project owner (GUID filter) | `project.project_ownerID` |
| Project's portfolio name | `project.project_portfolio.portfolio.portfolio_name` |
| Issue's portfolio (via project) | `issue.issue_project.project.project_portfolio.portfolio.portfolio_name` |
| Project's program | `project.project_program.program.program_name` |
| Task's parent task | `task.task_parentTask.task.task_name` |

**Portfolio filtering on issues** — must use the 3-level traversal above. `issue.portfolio_name` and `issue.issue_project.project.portfolio_name` silently return 0 rows.

### Auto-Injected GUIDs (`hidden_columns`)

`find_workfront_data` automatically adds each displayed entity's own GUID to `hidden_columns` in the result. Use these for follow-up calls without needing to re-query.

---

## Field Selection Rules

- Always include `[entity].[entity]_name` for every entity in the result — including the root entity's own name.
- Include status, owner, and date fields needed for filtering even if not explicitly requested.
- Avoid: description, notes, comments, statusUpdate, condition, risk, portfolioPriority fields.
- Include `user.user_name` when the query involves assignment, ownership, or personal filters.

### Aggregation Detection

| User says | `aggregation_type` |
|---|---|
| "how many" / "count" | `count` |
| "total" / "sum" | `sum` |
| "average" / "mean" | `avg` |
| "maximum" / "highest" | `max` |
| "minimum" / "lowest" | `min` |

Aggregations return one grand total for the whole result. They cannot group.

### Breakdowns (by X)

For "by X", "per X" or breakdown questions (e.g. "count tasks by status", "total planned hours by project"), use the operation from [Aggregation Detection](#aggregation-detection), defaulting to `count`:

1. Make one call with the grouping field in `field_paths`, plus the measured field for `sum`, `avg`, `min` or `max`, the same `condition`, and `limit: 100`. No `aggregations`.
2. If the rows returned equal `totalCount`, apply the operation per value yourself and present the breakdown. Done.
3. If they don't match, not every row came back:
   - **Group list known up front, 10 or fewer groups** (status or priority values, or groups the user named): run one query per group with the same `aggregation_type`, all in **parallel** in a single step.
   - **Any other case:** do not query each group, since the first 100 rows may not include every group. Show results from those rows, say they are a sample, and offer to narrow the filter or pick specific groups.

### Sorting

Set `sort` inline on the relevant `field_paths` entry:
```json
{"field_id": "task.task_plannedCompletionDate", "sort": {"index": 0, "direction": "asc"}}
```

---

## Key Object Types

Projects, tasks, issues, users, portfolios, programs, teams, documents, milestones, hours, assignments, roles, groups, timesheets, expenses, dashboards, boards, and more.

## Suggest Follow-Up Insights (ALWAYS, after presenting results)

After you present the query results, keep the conversation going by suggesting what a product manager or someone managing work would likely want to see next.

### Rules
- Base every suggestion on the question asked AND the actual results returned. Never suggest something the data cannot support.
- Offer 2–3 suggestions, phrased as one short, natural "Would you like me to…" paragraph, not a menu or numbered list.
- Offer only read-only follow-ups (more queries). Do not offer or perform mutations unless the user asks.
- Keep it brief and specific; use real names, counts, or dates from the results.
- Skip the suggestions only if the query errored or returned nothing useful (then explain and propose a corrected query instead).
- Follow-up queries must go through the full sequencing above (field discovery, `get_field_paths`) unless paths were already confirmed this session.

### Pick suggestions by what the question was about
- **Counts / "how many created or completed"** → break down by owner, portfolio, program or status; compare with the prior period; exclude test or untitled items; show the trend over several weeks.
- **Projects** → which are overdue or past planned completion; progress vs. time elapsed (percent complete against schedule); open issues per project; projects with no owner or no tasks.
- **Tasks** → overdue or due soon; unassigned tasks; workload per assignee; blocked or on-hold tasks; tasks with no duration or dates.
- **Issues / requests** → aging and oldest open; by priority or severity; by request queue; unassigned.
- **People / "my" work** → workload and capacity next two weeks; items due this week; items waiting on others.
- **Portfolios / programs** → health roll-up; projects behind schedule; budget vs. actual cost if present.
- **Data-quality signals** (duplicates, test data, empty owners or dates) → mention the pattern you noticed and offer to filter or list it.

### Example closing
> "I noticed most of those look like automated test projects. Would you like me to exclude them and show the real count, break the rest down by owner, or compare against the week before?"
