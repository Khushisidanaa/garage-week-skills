# Skill Studio: selected workflow to context and questions

## Selection contract

For shared/generated skills, use the
[portable recipe and recipient-binding contract](portability.md). The selected
skill's logical needs drive discovery; a persona or catalog match is optional.
Accept custom requirements without inventing a catalog entry or claiming an
unsupported provider works. Keep creator-specific descriptions in private
evidence; derive neutral portable requirements rather than copying free text.

Step 4 supplies the selected workflow and reusable skill, its intended outcome,
declared persona when provided, and any selected object/workspace scope. A custom
workflow is valid: keep its supplied description, use `workflow_id: "custom"`,
and derive requirements from the goal rather than inventing a catalog entry.
For a known workflow, retain its ID separately from its mapped skill ID.
If a supplied skill ID conflicts with the mapping, ask whether this is an
intentional customization; do not silently rewrite the user's selection.

When selection is incomplete, ask a scope/goal question first. Do not collect
every domain to compensate. A persona is a recommendation signal, not evidence
of individual activity, expertise, approval authority, or access. Confirm persona
intent only when it is genuinely ambiguous, not merely because the returned
job title differs from an explicitly chosen persona. Do not silently substitute
the profile title/job role for the user's declared persona.

## Question-first start

The first useful interaction does not wait for a context build. After workflow
selection, ask at most three unanswered business-intent questions using the
confirmed selection and any explicitly supplied answers. Use the host's question
tool, then wait. No MCP/tool discovery, caller/profile resolution, schema/path
lookup, catalog query, export or snapshot validation precedes this interaction.
Do not load the collection/output references to prepare it.

On recipe adoption, show its scope meaning and suggested defaults as proposals.
Ask only what the recipient has not explicitly accepted or needs to customize.
Do not treat creator-confirmed choices as recipient confirmation. Recipe review
or fixed-binding gaps do not authorize discovery on the creator's behalf.

State: "No live context has been collected for this run; these are proposed choices."
Initial options have basis `proposed` or `control`; they establish desired scope
and outcome, not observed customer configuration or verified capabilities.
Include Other and Not sure for selectors. Never turn a project, queue, form,
field, approver or workspace guess into a discovered option. Do not offer
last-read/previous-digest windows without an actually verified checkpoint.

Use workflow-specific starter topics, not a fixed three-question form:

| Workflow | Intent-only starter topics / proposed choices |
| --- | --- |
| `comment_catchup` | Scope: owned projects / assigned tasks / choose a project or task. Window: 24 hours / 7 days / custom range. Focus: decisions and actions / blockers and questions / updates in the chosen window. |
| `request_updates`, `track_requests` | Scope: submitted requests as a group / choose a request area / choose a particular request. Window: 24 hours / 7 days / custom range. Emphasis: replies / status / both. Never substitute assigned work. |
| `find_documents` | Scope: assigned work / choose a work item. Latest meaning: newest upload / latest approved / choose a version. Desired output: links / version differences / approval state. Approval support remains unverified. |
| `bulk_list_update`, `close_out_tasks`, `task_details_update`, `assign_work`, `workload_check` | Intended work scope; desired change or workload question; relevant business constraints. Assignment eligibility, capacity and editable fields require later evidence; no writes are authorized. |
| `request_intake`, `ai_form_fill`, `find_request_form` | Request purpose; choose a request area/form; desired preparation or form-finding outcome. Actual forms/required fields are later live selectors. |
| `saved_views`, `record_details` | Object/work scope; desired saved-view or detail outcome; material filters expressed in business language. Actual views/fields require later discovery. |
| `approval_status`, `route_proofs`, `upload_deliverables` | Intended subject/work scope; desired check/routing/upload outcome; material handling constraints. Actual templates, destinations and participants require later discovery and execution confirmation. |
| `planning_records`, `planning_collab`, `planning_filters` | Planning goal; choose a workspace / use a supplied workspace; desired search, collaboration or filtering outcome. Actual record types/fields wait for the selected workspace. |
| Custom workflow | Resolve the intended outcome/domain and scope in business language first; do not probe unrelated schemas. |

Skip supplied answers, including a target, window or focus. With all material
choices supplied, go directly to their scoped enrichment; do not manufacture
questions. A choice such as "choose a workspace" is a navigation intention:
retrieve its bounded live options next, then present the real selector. Do not
ask a nontechnical user for record IDs, schema paths or a list of existing forms.
An unclear/Not sure scope needs a focused follow-up or a proposed scope for
confirmation, not both owned-project and assigned-task inventories by default.
If the user cancels or declines without usable scope, pause; invent no answers
and initiate no collection merely to fill the gap.

This is a preliminary interaction, not a completed context snapshot. It needs no
run directory or handoff JSON. Authentication, data access and readiness remain
unverified; do not label them ready or claim work is running in the background.
Once the user answers, disclose live-collection implications, read the selected
recipe/output contract, and gather only the configuration that answer requires.
The default handoff is a concise in-chat summary after enrichment. No private
filesystem is required. Only explicit file export creates/validates an immutable
snapshot; do not make persistence a prerequisite for useful chat context.

Target first useful questions within a few seconds, but do not claim a latency
guarantee from these instructions. Record available timings; distinguish agent
preparation, user waiting, enrichment and persistence/validation. True background
jobs, streaming selectors and enforced API timeouts require host/UI support;
this standalone skill implements none of those facilities.

## Static recommendation evidence

Source: user-provided `persona-workflows-discovery.html`, generated 2026-12-08.
This is a portable synopsis, not a dependency on a Downloads path or another
person's scripts. The source describes aggregated Workfront UI events from CJA
Workfront App - Prod, not MCP execution: reach window 2026-11-07 through
2026-12-07; frequency window 2026-11-08 through 2026-12-05.

The six groups are Project Manager, Requestor, Project Owner, Designer, Graphic
Designer, and Copywriter. The research merged role values containing project
manager or program manager for PM; other groups used exact role matches.
Those analytic matching rules are not an identity classifier for this runtime.

| Persona | Leading skill-fit workflows, in order |
| --- | --- |
| Project Manager | `comment_catchup`, `bulk_list_update`, `find_documents` |
| Requestor | `request_updates`, `find_documents`, `track_requests` |
| Project Owner | `comment_catchup`, `find_documents`, `bulk_list_update`; Planning search `planning_records` is fourth |
| Designer | `comment_catchup`, `find_documents`, `bulk_list_update` |
| Graphic Designer | `comment_catchup`, `find_documents`, `bulk_list_update` |
| Copywriter | `comment_catchup`, `find_documents`, `bulk_list_update` |

These are suggestions, not exhaustive choices or proven user needs. Reach uses
the maximum people count among grouped events, not a deduplicated workflow
completion count. Frequency uses a primary-event proxy; workflow grouping was
not validated with users. Skill-fit combines reach and regularity with
product-chosen weighting; its ranking differs from reach ranking. This is a
single cross-org snapshot, with a Thanksgiving week in the frequency window.
No new CJA collection is needed to use these static suggestions.

Frequency may inform a proposed recurring versus on-demand interaction; it
never enables scheduling or establishes personal habits. Product reuse of
customer analytics requires the privacy/legal review noted by the source.
Do not package the full analytics report as an individual customer's context.

## Workflow-to-skill mapping

All mappings below are research inferences. "Existing" means recorded in that
snapshot's catalog, not verified installed or executable now. Check the actual
runtime/registry before claiming availability. The three "candidate" skills were
marked new, not in the source catalog; context/questions may still be prepared
for building them, without claiming their execution is supported.

| Workflow ID | User-facing workflow | Reusable skill ID | Source catalog |
| --- | --- | --- | --- |
| comment_catchup | Daily comment catch-up | comment_digest | Existing |
| request_updates | Updates on submitted requests | comment_digest | Existing |
| find_documents | Find and review latest documents | my_work_lookup | Existing |
| bulk_list_update | Bulk update work from a list | find_then_update | Existing |
| assign_work | Assign work to the right people | assign_work | Candidate |
| close_out_tasks | Close out finished tasks | find_then_update | Existing |
| request_intake | Submit or triage requests | create_from_template | Existing |
| ai_form_fill | AI-assisted request form fill | create_from_template | Existing |
| find_request_form | Find the right request form | create_from_template | Existing |
| track_requests | Track submitted requests | my_work_lookup | Existing |
| saved_views | Check work through saved filters/views | my_work_lookup | Existing |
| task_details_update | Update task details | find_then_update | Existing |
| workload_check | Check team workload/capacity | workload_check | Candidate |
| approval_status | Check approval status and reviewers | approval_routing | Existing |
| route_proofs | Route proofs for approval | approval_routing | Existing |
| upload_deliverables | Upload deliverables to work | upload_deliverables | Candidate |
| planning_records | Search and browse Planning records | planning_records | Existing |
| planning_collab | Collaborate in a Planning workspace | planning_records | Existing |
| planning_filters | Filter Planning views | planning_records | Existing |
| record_details | Review record/object details | my_work_lookup | Existing |

## Build only the required context

This is the enrichment phase, after the question-first answers, or immediately
when the invocation already supplies all material choices.

1. Translate the selected workflow into requirements: target objects,
   relationships, fields/options, business choices, expected output, and
   execution capabilities. Mark whether each requirement is needed for scope
   questions, drafting, or eventual execution.
2. For live builds that select Workfront, after intent answers and disclosure
   collect its mandatory user baseline first; other identity evidence does not
   replace it. Then select its domain getters from workflow requirements and tool
   prerequisites, with persona as a relevance signal, not a blanket reason to
   fetch every map. Select the
   [Workfront bounded discovery recipe](workfront.md#bounded-discovery-recipes).
   This Workfront-only port rejects other-source-only goals/recipes as
   unsupported, without activating another source. Offline/preview requests
   collect no live data.
   Relevant Enterprise Context is nonblocking enrichment, not a requirement to
   wait for a crawl. Do not emit broad profile pages for a narrow workflow.
   Record response observation time separately from map capture time. After
   necessary work, use the single eligible pre-finalization freshness reconciliation;
   never put it ahead of initial questions or treat it as a polling loop.
3. Gather configuration before content, but after initial intent answers. Verify
   only the answer-selected schema,
   relationships, forms, fields/options, templates and capabilities through
   targeted Insights/native MCP reads, even when maps are stale or refreshing.
   Discover bounded caller-visible configuration choices when the user requests
   an actual selector, before asking them to select an object. Do not retrieve
   owned-project and assigned-task inventories when only one scope was chosen.
   Zero activity does not block configuration discovery.
4. Ask for scope before deep instance/content reads, not before every metadata
   lookup. After selection, retrieve only that target's relevant detail.
   Technical gaps are tool discovery work, not questions for nontechnical users
   to supply IDs or paths. Missing options stay unknown; report errors/budgets,
   and never bypass authorization, borrow browser credentials, change tenant or
   silently expand sources. No direct-API adapter is introduced.
5. Return the chat handoff in `output.md`: Scope, Discovered, Confirmed, Needs
   input and Coverage & freshness. Include relevant user-baseline evidence,
   not raw profile dumps; a domain identity receipt does not waive that baseline.
   Missing/failed baseline remains explicit. Reconcile effective same-scope
   receipts before the final summary; freshness cannot erase other gaps.
   Answers are draft requirements, not observed facts, access grants or policy.
   Ask only unresolved questions; none may remain even while runtime is unverified.
   Create private files only on explicit export, following the unchanged export
   contracts. An explicitly requested recipe may instead be shown inline;
   preserve reviewed relative/fixed meaning and never copy private evidence.

## Generate step-5 questions

Ask only about unresolved business choices, not discoverable technical facts or
choices already supplied by the user. The question-first start precedes live
discovery and the final handoff; the handoff does not gate that interaction.
Present at most three ready questions per interaction; fewer or none is correct
when less is unresolved. Rank them by dependency:
scope first, then choices that materially affect the draft. Prefer verified
configuration selectors once available over a generic "which form exists?" text
question. Before discovery, "choose a form" is only a proposed navigation choice.

For Requestor updates, prioritize request area/subset, update window and update
types. Presentation can be a clearly labeled proposed default or a later question
when material; do not ask five generic questions simply because a template lists
five possible topics. Never default permissions, business policy, recipients,
writes, sending or scheduling.

Each question explains why it is needed and what requirement its answer resolves.
Classify options as `discovered` (with evidence), `proposed` business choices, or
`control` (Other/Not sure). Include Other and Not sure for selectable questions.
A partial catalog is not an exhaustive option list. Do not preselect policy from
role, aggregate usage, stage names, activity scores, or adapter defaults.

Question dependencies are explicit. If choosing a workspace must precede schema
discovery, defer record-type/field questions with empty options until that read
succeeds; do not show fabricated field choices. Any additional useful question
beyond the initial three is deferred with empty options and a real answer/evidence
prerequisite. After answers and necessary scoped reads, reassess remaining gaps
and expose at most three ready questions in the next round. Do not create
arbitrary dependency links merely to hide an oversized initial questionnaire.
Keep unsupported execution capabilities separate from useful business questions.

User answers become user-confirmed requirements for this skill draft, not
observed configuration, permission grants, or tenant-wide policy. Team/org
policies need confirmation from the appropriate owner. A draft can record a
desired write action without executing it or treating it as authorized.

### Worked question patterns

These are proposed patterns, not newly collected customer facts.

| Persona / workflow | Context required | Questions and proposed options |
| --- | --- | --- |
| PM / `comment_catchup` | None for starter intent. After scope: work/comment linkage and metadata. Actual accessible comments, timestamps/authors and checkpoints are execution evidence. | Immediate scope/window/focus choices from the starter table. After answers, verify only the selected work scope. |
| Requestor / `request_updates` | None for starter intent. Then actual request representation, submitter schema and requested area/form choices. Later: selected request IDs and authorized runtime content. | Immediate submitted-request scope/window/update-type choices. If an area picker was requested, discover real area choices next. Format only later if material. |
| Designer / `find_documents` | None for starter intent. Then selected work and document/version linkage; the document-context getter is required for document queries, while approval-state detail is conditional on the goal. | Ask scope/latest meaning/output first. Discover only the chosen target and verify any requested approved-version capability. |
| Project Owner / `planning_records` | None for starter intent. Then a bounded workspace selector, followed by selected-workspace record types and fields. | Ask goal and workspace intention first. Retrieve real workspace choices if requested; defer record-type/field selectors until that choice and detail reads succeed. |

"Since I last looked" needs a verified read cursor; a previous successful digest
checkpoint is a different explicit option, offered only when available.
"Latest approved" requires current subject/version linkage and approval evidence,
not just the newest upload. Unverified paths become requirements, not facts.

For `find_then_update`, assignment, approval routing, upload, or request creation,
record write capabilities as unverified until supported. Eventual execution
requires exact targets, current validation, a change preview, and explicit
confirmation. Sending approval reminders or digests and scheduling are separate
side effects. Context building performs none of them.

## Handoff and common mistakes

The next skill-building step can use the current conversation's scoped context,
but that is not automatic builder invocation, publishing or guaranteed cross-chat
memory. Re-establish missing/stale/caller-specific evidence rather than silently
merging workflows or recipients. For explicit saved-file use, select the exact
run and read its report first; preserve all old files unchanged.
Neither private chat evidence nor a private file handoff is a sharing bundle.
A recipient adopts the explicitly selected safe recipe and resolves their own
bindings. An absent legacy recipe never implies shareability.

- Role alone is not consent to choose a workflow or access another user's work.
- One reusable skill does not mean one context recipe: request updates must not
  silently use assigned-task comments.
- Planning collaboration requires change/presence evidence, not workspace names.
- A partial map is not an empty tenant, and question readiness is not execution
  readiness or inventory completeness.
