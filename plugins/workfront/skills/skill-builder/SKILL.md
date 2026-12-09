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

1. **Discover first, never assume.** Use available context and live read-only
   probing to guide your clarifying questions. Never assume how a customer works
   or silently decide business rules on their behalf.
2. **Ask what is needed, grounded in live data.** Never ask what live data
   already answers, and never rely on mocked data. Ask as many logical
   clarifying questions as needed to build real, usable logic rather than
   guessing, while keeping questions concise and grouped cleanly so they are
   never overwhelming.
3. **Suggest real options, not blank prompts.** Whenever live context surfaces
   concrete candidates (such as existing templates, forms, queues, statuses, or
   fields), present those options for the user to choose from alongside an
   option to specify something else.
4. **Simple tracking.** Track what you learn across three lightweight buckets:
   - **Discovered:** facts verified from live data (with brief non-PII evidence)
   - **Confirmed:** decisions verified by the user
   - **Needs input:** open choices or missing business rules to ask the user
5. **Clean user-facing output.** Never print internal tool narration or thinking
   text in user-facing responses.

---

## Step 1: Understand the Goal

1. **If the user already specified a use case** (what recurring workflow they
   want to automate), skip the discovery questions below (or ask only what is
   still relevant and missing), record the goal under **Confirmed**, and move
   to item 3.
2. **If the user gave no prompt or a generic request** (e.g., *"help me set up
   some automations"*, *"help me build a workflow"*, *"help me build a skill"*),
   guide them to a concrete use case with three short, product-agnostic steps
   via `ask_user_question` (skipping any step already answered in conversation
   context):
   - **Role:** Ask *"What is your role?"* with 5 common roles (e.g.,
     **Program / Project Manager**, **Marketer**, **Analyst**, **Operations
     Manager**, **Creative / Content Lead**) plus a free-text option.
   - **Day-to-day work:** Ask *"What do you spend most of your time on day to
     day?"* with concrete options tailored to the role they picked, plus a
     free-text option to describe anything else they do.
   - **Recommended workflows:** Based on their role and day-to-day answers,
     recommend concrete plain-language workflows they can choose from, plus a
     free-text option to describe their own workflow if none of the
     recommendations fit.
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
- Use discovered context only to inform and sharpen your questions, never to
  override the user's intent.
- Use `ask_user_question` (with concrete options grounded in live data plus a
  free-text option) to resolve **Needs input** items and any unclear business
  rules, thresholds, edge cases, or confirmation preferences.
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
bullets; no raw markdown dump unless asked) and offer via `ask_user_question`:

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
