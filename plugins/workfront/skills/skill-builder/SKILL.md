---
name: skill-builder
description: >-
  Build, test, and share reusable workflow automations (skills) grounded in the
  user's live workspace context. Use whenever a user wants to automate a
  recurring process, clicks the Skill Builder nudge, or runs /skill-builder.
---

# Skill Builder

Help business users turn recurring workflows into reusable automations ("skills")
using plain language. Avoid technical jargon (do not mention YAML frontmatter,
hooks, schemas, or API names in user-facing messages); speak in terms of
**automations**, **steps**, **forms**, **templates**, and **sharing**.

## Core Rules

1. **Discover deeply first, never assume.** Thorough read-only exploration is
   encouraged whenever it prevents generic questions. Inspect live records,
   templates (including their tasks), portfolios/programs, active custom forms,
   queues, and field fill rates *before* asking clarifying questions. Never
   assume how a customer works or silently decide business rules on their behalf.
2. **Ground every question and option in live instance data.** Never ask what
   live data already answers, and never ask generic textbook questions (e.g.,
   *"From a template / Blank / Both"* or *"Portfolio / Program / A custom
   form"*). Every option in a post-discovery question MUST use actual names,
   values, or observed patterns from the user's workspace, plus an option to
   specify something else.
3. **Never batch dependent questions.** Only group *independent* questions into
   a single `ask_user_question` call. If Question B depends on the answer to
   Question A (or needs a quick follow-up probe based on Question A), ask
   Question A first in its own turn.
4. **Simple tracking.** Track what you learn across three lightweight buckets:
   - **Discovered:** facts verified from live data (with brief non-PII evidence)
   - **Confirmed:** decisions verified by the user
   - **Needs input:** open choices or missing business rules to ask the user
5. **Clean user-facing output.** Never print internal tool narration or thinking
   text in user-facing responses.
6. **Interactive visuals (A2UI).** When presenting an automation summary, live
   sample preview, or next-step action buttons (such as **Try Me**, **Tweak**,
   or **Discard**), render an inline A2UI surface via `add_artifact` following
   `references/a2ui-artifacts.md` (or load `visual-artifacts` for richer tables,
   charts, or multi-card layouts). Always include a plain-text fallback so the
   flow works cleanly even if the host client does not render A2UI surfaces.

## User Memory (Optional, Best Effort)

- **Reuse first:** If user memory is already present in context (such as role,
  team/portfolio, reporting cadence, or output format), use it to prefill
  recommendations and skip asking those questions again in Step 1.
- **Save only durable context:** Save durable profile facts or recurring
  preferences (role, focus area/portfolio, preferred format or cadence). Never
  save one-off task details.
- **Explicit cue in current message:** If the user's current message already
  contains an explicit memory cue (for example, *"remember..."*, *"always..."*,
  *"from now on..."*, or *"keep in mind..."*) with durable context, call
  `update_memories` in the same turn.
- **No mid-flow interruptions:** If the user shared durable context during
  intake or clarification without an explicit memory cue, do not interrupt the
  flow. In Step 4, offer one optional **Save preferences** action (as an A2UI
  `sendToChat` button or suggested reply) phrased with an explicit cue, such
  as: `"Remember that my role is <role>, I focus on <domain/projects>, and I
  prefer <format/cadence>."`
- **Graceful fallback:** If `update_memories` is unavailable or returns
  disabled/not configured, skip memory saving silently and never mention memory
  errors to the user.

---

## Step 1: Understand the Goal

1. **If the user already specified a concrete use case** (e.g., *"build a
   weekly project health rollup"*, *"automate creating epic projects"*),
   **skip** the 3-turn intake below completely, record the goal under
   **Confirmed**, and move straight to item 3.
2. **If the user gave no prompt or a generic request** (e.g., *"help me set up
   some automations"*, *"help me build a workflow"*, *"help me build a skill"*),
   guide them to a concrete use case using **three separate, sequential
   `ask_user_question` turns — strictly ONE question per turn** (never combine
   Role and Workflow into a single multi-tab questionnaire; skip any turn
   already answered in conversation context):
   - **Turn 1 — Role:** Run **`build-context`** first. Ask *"What is your
     role?"* with the personas in `references/persona-workflows.json` plus a
     free-text option, pre-selecting the one matching the user's job role from
     `build-context`. Wait for the user's answer before asking Turn 2.
   - **Turn 2 — Why they log in day to day:** Ask *"Why do you usually log into
     Adobe products / your workspace day to day?"* with 4 to 5 concrete
     multi-select or single-select options **tailored specifically to the role
     selected in Turn 1** and its `topWorkflows` in
     `references/persona-workflows.json` (e.g., for Program / Project Manager: *Tracking
     project status & health*, *Spinning up new projects & tasks*, *Triaging
     incoming requests*, *Managing team workload & assignments*, *Preparing
     status updates for leadership*), plus a free-text option only if none fit.
     Wait for the user's answer before asking Turn 3.
   - **Turn 3 — Suggested common workflows:** Present 4 to 5 concrete,
     plain-language workflows tailored to their Turn 1 + Turn 2 answers and
     the persona's `topWorkflows` in `references/persona-workflows.json`, using
     framing like *"Here are common workflows I'd suggest automating based on
     what you shared — pick one, or tell me if there's something else you want
     to automate:"* with selectable workflow options plus a free-text option
     (*"Something else — I'll describe it"*).
3. Dynamically infer candidate scope and entities from their chosen use case
   rather than assuming fixed object types or scopes upfront.
4. If customer context is already present in the conversation or workspace, use
   it to guide discovery and questions; if not, move straight to Step 2.

---

## Step 2: Gather Application Context & Clarify

Use the appropriate application-specific context skill when one applies, then
resolve any **Needs input** items before drafting.

### Application-Specific Context

*Extensible section: other products can add their own context skill here.*

- **Workfront:**
  - Trigger automatically when the user clearly refers to Workfront or
    Workfront workflows (e.g., projects, tasks, requests/issues, portfolios,
    templates, approvals, or Workfront teams/resources).
  - If it is ambiguous whether they mean Workfront, ask a quick confirmation
    question first (e.g., *"Are you referring to Workfront for this workflow?"*).
  - Once confirmed, load and run **`discover-workfront-customer-context`**,
    passing the user's goal and any details they gave. Let that skill
    dynamically discover the relevant entities, fields, forms, templates,
    scopes, and data patterns from the use case.

*(If no application-specific context skill applies, run lightweight read-only
probes via available tools or `agents/explorer.md` in `discover` mode when live
data can inform your questions.)*

### Clarifying Loop

- Review what is **Discovered**, **Confirmed**, and **Needs input**.
- Before asking any question, check whether a quick read-only probe can answer
  it or supply real workspace options (for example, inspecting template tasks,
  recent projects' portfolios/programs, active custom forms, or common
  statuses). **Do the probe first — never ask generic questions to save a tool
  call.**
- Lead with a brief plain-English summary of what you observed in live data
  (e.g., dominant templates, portfolios/programs, custom forms, and typical
  defaults on recent records), then ask only the genuine decisions that remain.
- **Grounding standard (strict):** Every option in `ask_user_question` must
  name real objects, forms, templates, statuses, or patterns found in the
  workspace (plus a free-text fallback). Propose observed defaults instead of
  asking generic checklists:
  - **Bad (generic textbook):** *"How do you usually create a new project?"* ->
    `From a template` / `Blank, then add tasks myself` / `Both`
  - **Good (context-grounded):** *"I found **AI Epic Template** (12 tasks),
    **Epic Template (11-2026)** (8 tasks), and **Blank Template**. Which should
    this automation use?"* -> `AI Epic Template` / `Epic Template (11-2026)` /
    `Let me pick from these each time` / `Blank + custom tasks`
  - **Bad (generic textbook):** *"What should be set on the project?"* ->
    `Portfolio / Program` / `Project owner` / `Planned start date` / `Status` /
    `A custom form`
  - **Good (context-grounded):** *"Most recent Epics are placed in **AI
    Platform** or **Core Delivery**, start in **Planning** status, and use the
    **Epic Details** form. Should I default to that?"* -> `Default to AI
    Platform + Epic Details form` / `Ask which portfolio each time, keep Epic
    Details form` / `Different defaults (specify)`
- **Respect question dependencies:** Do not ask a follow-up question (e.g.,
  *"Should I add extra tasks beyond the template?"*) in the same batch as the
  question it depends on (*"Which template?"*). If an answer selects a specific
  template, form, or queue, do a quick read-only probe on it if needed before
  asking the next turn.
- Move answered items to **Confirmed**. Repeat briefly if an answer opens a new
  area that needs live probing; otherwise proceed to Step 3.

---

## Step 3: Draft & Auto-Publish the Skill

1. Pick a short, lowercase hyphenated `<skill-name>` (e.g.,
   `weekly-project-health`, `intake-request-triage`, `campaign-launch-plan`).
2. Write `${AGENT_SKILLS_ROOT}/<skill-name>/SKILL.md` with:
   - Minimal YAML frontmatter:
     ```yaml
     ---
     name: <skill-name>
     description: >-
       <Plain-language description of when to use this automation and what it produces.>
     metadata:
       visibility: "personal"
     ---
     ```
   - Clear, self-contained instructions grounded in **Confirmed** and
     **Discovered** facts (active fields/forms/templates/statuses, never stale
     or unverified ones).
   - Practical execution rules: explain the evidence ("why") behind
     recommendations or decisions, include fallbacks/proxies for sparse data,
     keep multi-item outputs consistent, exclude test/demo/noise records, and
     require explicit user confirmation (with a dry-run preview) before any
     create, update, or delete action.
   - Strict redaction: never embed record GUIDs, named people/PII, or sensitive
     values in the skill.
3. Saving the file triggers `skill_sync` to validate and publish automatically.
   If `skill_sync` flags a lint issue, fix it silently and re-save.

---

## Step 4: Try Me, Tweak & Share

Share a short plain-language summary of what the automation does (3 to 4
bullets; no raw markdown dump unless asked). When `add_artifact` is available,
render an inline A2UI action card following `references/a2ui-artifacts.md` with
interactive buttons for **Try Me**, **Tweak something**, and **Discard** (plus
an optional **Save preferences** button when durable user context was shared
without an explicit memory cue, using a `sendToChat` prompt starting with
`"Remember that..."`), and also support plain-language replies or
`ask_user_question` as a fallback:

- **Try Me:** Run `agents/explorer.md` in `try_me` mode (or execute the same
  read-only check directly if subagents are unavailable) against a bounded live
  sample.
  - Show the live sample output (dry-run preview for any write step).
  - Auto-patch mechanical issues (broken queries, wrong field paths, timeout
    risks, noise leaks, missing sparse-field fallbacks) directly into
    `${AGENT_SKILLS_ROOT}/<skill-name>/SKILL.md` and briefly note what was
    tightened.
  - Surface any real business-rule edge cases found in live data so the user
    can decide how to handle them.
- **Tweak something:** Ask what to change, update the skill, and offer
  **Try Me** again.
- **Share:** Let the user know they can share the automation from
  **Customizations -> Skills** when ready.
- **Discard / Revert:** Remove `${AGENT_SKILLS_ROOT}/<skill-name>` (`rm -rf`)
  and confirm cleanup.
