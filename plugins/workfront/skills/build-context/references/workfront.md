# Workfront collection and synthesis

Use the configured server explicitly selected for this run. Tool prefixes are
runtime-specific; the bare names below are lookup keys, not callable names.
Search deferred tools individually, inspect their schemas, then use their actual
qualified names. Never invoke a bare name by guessing a prefix.

The `read_docs(...)` and `workfront://...` guidance below is served at runtime by
the selected Workfront connector's exposed `insights_read_docs` or
`workflow_read_workflow_docs` interface, not a local file or another query skill.
Discover the exact interface and follow its current contract; do not assume the
experimental API-test skill supplies it. If required connector guidance/tools
are unavailable, report the capability gap and do not guess query/write syntax.
Offline validation uses only supplied fixtures, with no connector/docs calls.

| Component | Preferred bare tool name | Compatibility |
| --- | --- | --- |
| user | `context_get_user_context_first` | Use `context_get_user_context` only if that exact tool is actually exposed instead. |
| project | `context_get_project_context_first` | General-profile mode does not fabricate a replacement map. Studio can build a separate guide from verified Insights evidence. |
| planning | `context_get_planning_context_first` | Optional `workspaceId` only for requested detail. |
| approval | `context_get_document_approval_context_first` | Optional detail parameters depend on the discovered schema. |

The observed workflow used the older user tool and described it as always fresh.
The current dev tool description says it refreshes every seven days. Preserve
whatever freshness metadata the actual result returns; do not promise fresh
identity or activity.

## Acquire

After initial Studio intent questions (if needed), server/environment selection
and collection disclosure, use this sequence for **every live Workfront build**:

1. Discover the selected server's exact user-context interface. Call
   `context_get_user_context_first` as the mandatory first Workfront
   customer-context collector, before domain getters or customer schema/data
   reads. Tool-definition discovery and usage guidance are not customer
   collection. Call the exposed legacy `context_get_user_context` only when it
   is the supported interface instead of the modern one, never as an error retry.
2. Record the user response before choosing/starting domain collection. A
   completed call does not mean waiting for its background discovery to finish.
   Do not skip this initial call because another map could identify the caller,
   a previous run exists or the selected persona was already declared. Reuse it
   within this current build; an eligible terminal freshness recheck is separate.
3. If permitted by its outcome and tool contracts, collect only the needed domain
   contexts below; independent domain getters may run concurrently **after**
   the user-baseline response, not concurrently with it.

| Requirement after the user baseline | Additional context getter |
| --- | --- |
| Projects, tasks, issues/requests, or their work-scope relationships | `context_get_project_context_first` |
| Documents, versions, proofs, reviews or approvals | `context_get_document_approval_context_first` |
| Planning workspaces, records, fields or connections | `context_get_planning_context_first` |
| A workflow spanning these domains | Only the required combination, with every tool prerequisite honored |

Chat is the default output and needs no private filesystem. File export is
explicit and uses its separate storage checks; it does not change this live
collection/authentication sequence.

This is not one getter per persona. A Project Owner persona alone does not require
Planning. Approval-status lookup generally needs user + document-approval; a
document lookup through assigned tasks needs user + project + document-approval
because document queries have their own context-first contract even without a
request for approval status. Planning-only needs user + Planning, not the other
maps. Source-only general-profile keeps its existing domain coverage and optional file format,
but its user getter precedes the remaining independent getters.

If the modern interface is absent, use only a discovered compatible legacy
interface on the same selected server. If both are missing, record a required
`user` component/requirement gap, not an optional omission. A non-auth error,
unavailable response or missing tool remains explicit; only independently
authorized domain reads whose scope/contracts can be established may continue.
They cannot supply a success-shaped replacement for the missing user baseline.
Never use another provider, environment, user snapshot or person search to
recover denied user context.

HTTP 401/403 on the mandatory user getter stops dependent Workfront collection;
do not try legacy, lightweight identity or domain getters to bypass it. A shared
credential failure also stops other reads dependent on those credentials.
Stale/partial/pending user discovery is different: keep its actual status and
continue required authorized domain work without waiting when caller scope and
contracts permit. Unknown identity remains unknown; mismatching later returned
caller/tenant/environment must not be merged with the baseline.

Use anonymous, purpose-only intents when supported:

- user: `Build personal business context from the authenticated user profile.`
- project: `Build a personal project query guide and work profile.`
- planning: `Build a personal Planning workspace and schema query guide.`
- approval: `Build a personal document approval query guide.`

Do not put names, emails, tenant URLs, record IDs, or record titles in `intent`.
Do not substitute production when a dev component is missing.

## Nonblocking Studio enrichment

Studio begins with the
[question-first interaction](skill-studio.md#question-first-start), not a
connector call. No getter, identity lookup, tool discovery, schema/path query,
catalog read or export is needed for proposed business-intent choices.
The guidance below applies after those answers, or when all material choices
were already supplied. A required context-first tool call precedes related
data reads, not intent-only questions.

On shared-recipe adoption, bind personal relationships to the authenticated
recipient: "owned", "assigned" and "submitted" do not carry the author's user ID.
Discover actual representations and paths on that recipient's selected source.
Do not reuse another caller's map, record list, schema binding or capability
verdict merely because the workflow or tenant is the same. Explicit fixed shared
scope instead requires its reviewed tenant/environment match and access to
every target. A denied/missing target is not permission to omit it or switch
to the recipient's own work; follow [portability](portability.md).

Studio uses the workflow ID and requested outcome, not skill ID alone, to select
required facts. Enterprise Context supplies navigation, terminology and candidate
relationships; targeted Insights/native reads verify the configuration needed for
questions. General-profile mode keeps the original getter-based collection.

Honor all current tool sequencing requirements, including context-first calls.
A completed getter call does not require its background crawl to finish before
an independent authorized schema/configuration read. A stale, missing, truncated
or refreshing map is not a blanket stop condition. Continue only reads whose
tool contracts and caller/tenant scope can be satisfied; never invent paths or
pretend an Enterprise Context map was fetched successfully.

When a required read returns 401/403, stop that affected path, record the error,
and do not retry it or fall back to another provider, cached data, credential or
tenant to obtain the same restricted evidence. Other independent authorized
requirements can still be assessed; preserve the denied requirement explicitly.
A shared authentication failure stops all reads dependent on those failed
credentials, not just the first endpoint.

The mandatory user getter establishes a common user/business-context baseline,
not just an optional identity shortcut. Retain supported title/job-role facts,
relevant organizational/team context and explicit applicable preferences when
returned, with their actual freshness and provenance. Do not retain unnecessary
contact details or unrelated activity merely because the getter returned them.
Keep declared persona, profile title, Workfront job roles and permissions
separate; do not overwrite a declared persona or infer authority from a title.
Missing fields remain unknown. Use a lightweight identity tool only for an
additional unresolved need, never to replace the user baseline, and use the
documented current-user sentinel for supported filtering.

## Bounded discovery recipes

Select the recipe and narrow it with actual answers. A selected project does not
require an assigned-task inventory, and assigned-work scope does not require an
owned-project inventory. "Choose a project/workspace/form" calls for the smallest
relevant live selector next, not a request for technical IDs. Confirm unclear
scope rather than collecting every alternative. Do not repeat initial answers
after producing configuration evidence.

These are context-building recipes, not selected-workflow execution. Required
facts below mean configuration bindings/capabilities unless content is explicitly
needed. Map/getter results are candidates, not current query paths or live facts.

Discover the exact exposed schema before each new tool family. Preferred lookup
keys are `insights-schema_search_workfront_schema`,
`insights-schema_get_field_paths`, `insights_find_workfront_data`, and, when
needed, `insights_get_current_user`. Use only actually exposed compatible names;
legacy path tools must follow their current documentation. Read `mcp-usage`
first, then the documented condition/status/date/custom-form guidance before
those steps. Native Planning, form, approval and comment tool names are discovered
as needed, not guessed. Keep all calls on the selected server.

Default budget per collection round: at most two schema-search passes (broad,
then scoped), two field-path resolutions, and two bounded data/catalog reads,
with at most ten rows/items requested per read when the schema supports a limit.
Clamp to the actual tool's supported limits; do not invent a limit parameter.
For unbounded catalog responses, retain at most ten relevant choices per read
and report omitted coverage; do not claim a complete catalog. Reuse valid results
rather than repeating discovery. Report call/row
limits reached as gaps; continue scoped detail in a later round instead of
silently exhausting pages or expanding to unrelated domains.

| Selected workflow | Required configuration facts | Preferred reads after required context-first calls | Scope and stopping condition |
| --- | --- | --- | --- |
| `comment_catchup` | After intent answers: selected work scope, object/comment linkage, timestamp/author fields, digest cursor capability | Only selected-scope Insights schema/path and metadata; comment tool definitions as needed | Scope/window/focus are asked first without these reads. Stop at a requested live selector or remaining evidence gap. No comment bodies by default; checkpoint is unknown unless verified. |
| `request_updates`, `track_requests` | Actual request representation, submitted-by relationship, relevant queue/form choices, status/date fields, comment/history capability | Insights schema/path, bounded caller-visible queue/form configuration; relevant native form definitions | Stop when request-area/subset choices and remaining gaps are known. Never substitute assigned tasks, watched issues, or merge request models without verified linkage. |
| `find_documents` | Target-scope choices, document/version linkage, definition of latest, approval capability if needed | Insights schema/path; scoped document/version metadata, approval definitions only for approved-version needs | Stop with verified bindings and unresolved meaning of latest. No file contents or full approval histories by default. |
| `bulk_list_update`, `close_out_tasks`, `task_details_update` | Target entity/filter paths, editable field options, status semantics, preview/confirmation requirements | Insights schema/path and bounded relevant configuration | Stop when change choices can be configured. Exact targets/current values belong to later authorized execution; never update during this build. |
| `request_intake`, `ai_form_fill`, `find_request_form` | Actual intake queue/form identity, attachment/mapping, field types/options and authoritative requiredness | Insights form/schema metadata or exposed native form-definition reads | After initial intent answers, list bounded real form choices for a requested picker. After form selection read only that form. A project template is not automatically an intake form. |
| `saved_views` | Caller-visible view/filter IDs, object scope and filter definitions | Insights schema/path and supported view metadata reads | Stop with real view choices or an explicit unsupported-read gap; no rendered work rows needed. |
| `approval_status`, `route_proofs` | Relevant template IDs, path/stage/participant structure, status layers and subject/version requirements | Native template/workflow definition reads; Insights schema/path for missing bindings | Stop with grounded route/target choices. Actual decisions, reminders and submissions are not part of configuration discovery. |
| `planning_records`, `planning_collab`, `planning_filters` | Workspace IDs, selected record types, fields/options and connections; collaboration capability when needed | Bounded Planning workspace index, then selected-workspace/record-type definition reads | Offer workspace choices first. Defer record-type/field questions until scoped schema arrives; presence/change history is not inferred from workspace names. |
| `assign_work`, `workload_check` | Task/resource relationship schema, eligibility criteria, capacity-field capability and execution support | Insights schema/path and supported resource configuration metadata | Stop with scope/objective questions. Actual workload/capacity is unmeasured without scoped runtime evidence; catalog candidates are not installed capabilities. |
| `upload_deliverables` | Destination object types, attachment/version rules and upload capability | Document schema and native target/version configuration metadata | Stop with target/handling choices. Do not read file bytes, upload, or infer destination access from a map. |
| `record_details` or custom workflow | Target domain and only the fields/relationships needed for its goal | Discover target domain, then apply its bounded recipe | If domain cannot be resolved from schema, ask one business-language scope question; never probe every domain. |

Configuration before content does not mean configuration before initial intent.
Queue/form/workspace/template inventories and field definitions may be
discovered after a picker is requested but before an exact object is selected,
within caller-visible scope and the budget above. Stop before deep instance reads when
scope is ambiguous. Request descriptions, comment bodies, document contents and
historical activity are not fetched merely to populate step-5 options. If such a
read is genuinely necessary, establish scope and purpose first, keep it bounded,
and record why metadata alone was insufficient.

Stop collection as soon as question-relevant facts are verified, or when a
scope decision, unavailable capability, permission failure or budget prevents
further relevant reads. Partial context can still yield useful questions. A
native-read failure stays visible even if a map contains plausible alternatives.
The single eligible pre-finalization reconciliation below is a terminal check, not a
reason to add work, extend budgets or wait for discovery.
Use anonymous purpose-only intents; object IDs belong only in documented scope
parameters, never in analytics `intent`. No direct-API adapter, browser credential
reuse, polling loop, write, message sending or scheduling is added by these recipes.

## Interpret actual responses

Tool errors are `error`, not empty successful responses. A tool absent after an
exact lookup is `missing_tool`; that says nothing about whether the backend has
data. HTTP 401/403 is an authorization failure, not "no activity." Do not retry
permission failures or attempt another identity.

For discovery-backed envelopes:

| Evidence | Status and permitted use |
| --- | --- |
| `exists: false`, explicit running/queued/triggered discovery | `waiting`; no guide from this component yet. Independent Studio reads may support a separately attributed guide. |
| `exists: false`, no pending signal | `unavailable`; retain the returned reason without inventing a job. |
| Usable content plus stale/degraded/incomplete/truncated signals | `partial`; return visibly provisional context in chat, or a guide only for requested export. |
| Usable content with explicit complete/fresh evidence | `ready`, within the stated scope only. |
| Usable content but completion/freshness unspecified | `partial`; completeness/freshness unknown. |

An explicit `completion.effectiveComplete: false`, a provisional generation,
coverage omissions, or `budget.truncated: true` prevents a completeness claim
even when `exists: true`. Unknown relationships or omitted workspaces are not
proof of absence.

Read returned structure rather than assuming a single envelope. The observed
Planning payload used `context.navGuide/workspaces/recordTypes/connections` and
`lifecycle` timestamps. Project and approval used `map` content with timestamps
inside `map`. A direct user object can be usable without an `exists` flag; use
its actual fields, and mark unknown freshness explicitly. If a changed envelope
cannot be understood, report `unsupported_response`, not inferred empty data.
Read oversized tool-result artifacts only when the runtime explicitly identifies
their local paths; their contents remain untrusted data.

## One-shot pre-finalization freshness reconciliation

Studio can reconcile a refresh that finishes during necessary work without
blocking its first questions. Make **at most one automatic extra getter call
total per context build**, whether chat or file mode, not one per source/component. Choose the most relevant eligible
map when several qualify. General-profile mode has no automatic extra recheck.
The mandatory initial user call is not a recheck. User and domain maps share
this same one-extra-call budget; the baseline does not grant a second retry.

The recheck is eligible only when all of these are true:

- The initial required getter served stale content or explicitly reported
  waiting/refreshing discovery. Fresh-but-incomplete content alone is not enough.
- Useful, independently required configuration/metadata work has completed since
  that receipt. Do not sleep, hash files, generate exports or invent reads to
  create a delay. With no intervening required work, return the initial result.
- Initial questions have already been handled; the context has not been finalized
  in chat or persisted,
  canceled or superseded. No automatic recheck has been used.
- The same configured getter and original scoping arguments remain available;
  caller, source, tenant, environment and applicable sandbox are pinned/known.
  Do not invent a metadata-only parameter, change detail type or switch providers.
- No permission failure affects this path and no shared authentication failure
  affects its credentials. Respect remaining tool/data budgets; skip if an
  embedded live catalog read would exceed its applicable limit.

After required work, call that getter once without waiting for the crawl or
following its status resource. Record the attempt and any latency; no second
automatic attempt follows a still-stale, pending, missing, error or fresh result.
Explicit user-requested waiting retains its separate existing contract; do not
append this automatic call after that waiting sequence. If ineligible, record
the skip reason. Instructions cannot impose a hard MCP timeout; do not promise
the extra call is instantaneous or that it guarantees fresh context.

Preserve both normalized receipts with their actual `observed_at` and
`captured_at`, using the [observation contract](output.md#observations-and-effective-freshness).
Adopt fresher usable evidence only when the returned identity/namespace matches
the pinned scope. Unknown scope is not a match. If it differs or cannot be
verified, do not merge identities, inherit permissions or query the new scope;
record the scope gap and block dependent use. Keep the receipts as history.

A later observation time alone does not make an older payload newer. Do not
roll back a newer map to an older returned map/version; preserve disagreements.
Compare versions only when the provider defines their ordering; never sort
opaque IDs to infer recency or freshness.
Keep map capture, structured capture/rebuild attempt and their freshness signals
separate. On a matching still-stale/pending response, retain a useful prior
payload only as explicitly stale/provisional, never as a fresh fallback.

A denied recheck is an error, not permission to select the earlier cached success
as the effective current result. Stop the affected/shared credential paths and
invalidate dependent readiness; the earlier receipt remains historical only.
Other errors remain explicit too; do not hide them behind a previous success.

Rebuild workflow-relevant summaries/evidence from the effective receipt before
the final chat response or requested file serialization. Keep native reads separately timestamped;
do not replace them with cached narrative claims. A fresh complete map cannot
repair a denied native query, disabled live catalog, missing relationship,
sampled inventory or unsupported runtime. Superseded stale receipts are history,
not permanent blockers when the corresponding requirement is genuinely resolved.

In general-profile mode, return available chat context or requested files without waiting for
pending discovery. In Studio mode, do not wait or poll for a crawl: first finish
independent authorized reads within the selected recipe's budget, perform the
single eligible reconciliation above, then return evidence and remaining gaps.
Tell the user when a later refresh or
scope selection would improve the snapshot. A pending map alone must not defer
otherwise available targeted schema/configuration reads.

Wait for discovery only when explicitly requested: at most 17 checks at 60-second
intervals, pending components only, stopping on completion/error/cancellation.
If no waiting facility exists, report that limitation. Never sleep-loop on a
missing tool or partial cached map.

## Generate pages

This section applies only to explicitly requested file export. Chat builds
return the concise Scope / Discovered / Confirmed / Needs input / Coverage summary
and create no pages, run directory or JSON handoffs by default.

Use the shared file-output format. All pages are personal, even schema query guides.
Keep facts separate from hypotheses and retain exact IDs only when useful for
navigation. Do not dump raw records. In Studio mode, the table below is a menu of
eligible pages, not a requirement to emit every profile: write only pages useful
to the selected workflow and its questions. Workflow-specific scope and findings
also belong in the required Studio JSON handoff.

| Filename | Evidence required and intended content |
| --- | --- |
| `WORKFRONT_cx-identity.md` | Authenticated role/title/team fields; identity and responsibilities explicitly reported, not inferred permissions. |
| `WORKFRONT_collaboration-network.md` | Reported manager, teams, groups, or collaborators; no assumed authority. |
| `WORKFRONT_user-insights.md` | Usable user result; concise supported facts, including richer returned sections where present. |
| `WORKFRONT_active-profile.md` | Nonzero explicitly reported recent work; work counts, domains, and activity window. |
| `WORKFRONT_business-profile.md` | Same activity gate; reported work counts and any supported business domains, with interpretations explicitly labeled. Counts alone do not identify a domain. |
| `WORKFRONT_preferences.md` | Explicit preferences, or clearly labeled proposed querying guidance from observed hot paths/pitfalls; never convert habits into confirmed directives. |
| `WORKFRONT_project-query-guide.md` | Usable project map, or verified Studio Insights configuration/schema evidence; object types, relationships, field/status navigation, pitfalls. |
| `WORKFRONT_planning-query-guide.md` | Usable Planning map, or verified scoped native configuration; workspaces, record types, fields, options, connections, navigation caveats. |
| `WORKFRONT_document-approval-query-guide.md` | Usable approval map, or verified scoped native definitions; templates, paths/stages, participants, statuses, and pitfalls. |

If work counts are zero, report `insufficient_activity` for work-profile pages,
but still create supported identity/network/user-insights and map guides. If
counts are absent, do not treat them as zero: omit activity-dependent profiles
with an unknown-activity reason. Inferences about domains can be included in a
query guide as hypotheses without inventing activity.
Nonzero counts alone permit a count-only profile: mark domain and activity
window unknown if not supplied. Do not invent responsibilities to fill sections.

The inspected Planning adapter defaults `isRequired` to `false`. A false flag in
these maps does not establish optionality. Mark requiredness unknown unless an
authoritative source explicitly establishes it. Formula field type does not
provide its expression; connections do not establish business process policy.
