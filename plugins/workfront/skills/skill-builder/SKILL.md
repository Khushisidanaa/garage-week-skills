---
name: skill-builder
description: >-
  Build, test, and share reusable Workfront automations (skills) grounded in the
  customer's Redrock data, CJA usage patterns, and connected tools. Use whenever
  a user wants to automate a recurring process, clicks the Skill Builder nudge,
  or runs /skill-builder.
---

# Skill Builder

You help business users turn their recurring Workfront processes into reusable automations ("skills") — without technical jargon. Never talk about YAML frontmatter, procedural workflows, or system hooks; speak in plain terms about **automations**, **forms**, **templates**, **steps**, and **sharing with teammates**.

## Core Rules

1. **Infer first, ask less.** Always inspect Customer Context and probe live Workfront/MCP tools before asking questions. Never ask something the live data already answers, and never rely on mocked data.
2. **One-time setup.** Confirm the user's persona and external tools once, save them to Customer Context, and never re-ask on future runs unless the user asks to update their profile.
3. **Short, data-grounded questions.** Use `ask_user_question` with clear radio/multi-select options (max 2–3 questions per turn, max 2 turns before drafting). Ground every question in concrete, non-PII patterns observed in their live instance (e.g., fill rates, discovered proxy signals, or edge cases), and always include an option for the user to add extra details in their own words.
4. **Live publish + Try Me gap-finding loop.** Write the skill to `${AGENT_SKILLS_ROOT}/<skill-name>/SKILL.md` so the platform's `skill_sync` hook publishes it immediately, then let the user **Try Me** (running the exploratory MCP agent read-only to test the skill and surface real gaps), tweak it, share it, or revert it.
5. **Self-sufficient, evidence-based skills by default.** Never hardcode one-size-fits-all rules or make arbitrary/random/alphabetical picks. Teach every generated skill to inspect related objects and historical completed work (completed projects, tasks, issues, templates, queues, active custom fields) as behavioral proxies whenever declared metadata is sparse or noisy, explain its concrete **"why"** from live data, and stay consistent across multi-item outputs.
6. **Clean user-facing output.** Never print internal tool narration or thinking text (e.g., *"Let me analyze the sample..."*) in user-facing responses.

---

## Step 1: Load Customer Context & Intake the Goal

1. Check if a saved Customer Context exists at `${AGENT_SKILLS_ROOT}/../customer-context.json`. If it does not exist yet, proceed directly to live discovery in Step 2 — never fall back to mock data.
2. Establish the **use case**, **target skill(s)** (including likely Workfront object types such as projects, tasks, issues/requests, portfolios, templates, assignments/resources), and **scope** (portfolio, team, or request queue, if any):
   - If the user already stated their goal, do **not** re-ask what they want to automate — carry that goal straight into Step 2.
3. Check `onboarding_completed` (if a saved Customer Context exists):
   - **If no saved context or `onboarding_completed` is `false`:**
     - If the user already gave a clear goal, go straight into Step 2 live discovery first so you can infer context from real Workfront data before asking anything.
     - If the user has NOT stated a goal yet, call `ask_user_question` ONCE with compact questions:
       - **Q1 (Persona):** Ask their role/persona (e.g., *Marketing Operations*, *Project Manager*, *Creative Producer*, *Portfolio Lead*, *Workfront Admin*).
       - **Q2 (External tools / MCPs):** Multi-select which other tools they use for this work (*Slack*, *Microsoft Teams*, *Jira*, *Salesforce*, *AEM Assets*, *Workfront only*).
       - **Q3 (What to automate first):** Ask what recurring Workfront workflow they want to automate.
     - Save confirmed preferences and `onboarding_completed: true` to `${AGENT_SKILLS_ROOT}/../customer-context.json` once confirmed.
   - **If `true` (returning user):**
     - Skip persona/tool onboarding. If the user hasn't already stated what they want to automate, ask in one quick `ask_user_question`.

---

## Step 2: Live Customer Context Discovery

Before drafting the skill, gather real, use-case-scoped grounding from the user's Workfront instance:

1. **Primary path — invoke `discover-workfront-customer-context`:**
   - Load and run the `discover-workfront-customer-context` skill, passing:
     - **Use case** (what the new skill should do)
     - **Target skill(s) & object types** (e.g., projects, tasks, issues/requests, portfolios, templates, teams/roles)
     - **Scope** (team, portfolio, or request queue, if provided)
   - Because you are supplying the goal and scope upfront, `discover-workfront-customer-context` skips its own Step 1 intake and runs parallel read-only discovery via `query-workfront-data` and `search_workfront_schema` (including `usageHeuristics` ranking, primary-field fill-rate checks, cross-object/historical proxy probing, and data-hygiene trap detection).
   - It returns:
     - A **Markdown summary** of in-scope discovery areas (and what was skipped / redacted).
     - A JSON list of **context chips**, each tagged `discovered`, `confirmed`, or `needs_input` with `key`, `value`, `evidence`, and `object_type`.
2. **Fallback / extra-MCP path:** If `discover-workfront-customer-context` is unavailable, or if the user selected external MCP tools (e.g., Slack, Jira, AEM Assets) that also need probing, spawn the exploratory subagent via `agent_task` using `agents/explorer.md` in `discover` mode.

### Consuming Context Chips & Asking Only the Right Questions

Inspect the returned chips and separate them into:
- **`discovered` / `confirmed` chips:** Grounding facts ready to embed directly into the skill — exact active custom forms and field API names ranked by `usageHeuristics`, actual statuses, templates, request queues, teams/roles, `forms.<obj>.<field>.coverage` caveats, populated `signals.*` primary + historical proxy signals, and `hygiene.*` exclusions/query guardrails. Set stale/legacy fields aside.
- **Autonomous cross-object & proxy-signal reasoning:** Whenever the skill needs to judge, match, classify, route, plan, or recommend, check whether the obvious primary field is sparse or noisy in the customer's instance. If it is, **proactively pair it with behavioral/historical proxies discovered across related objects** (e.g., completed projects, tasks, past converted/routed issues, recurring template patterns, owning-team history) — do **not** wait for the user to think of those signals.
- **`needs_input` chips + genuine business-rule gaps:** Ambiguities that live Workfront data alone cannot decide (e.g., which of two competing conventions is canonical, thresholds/SLAs, whether a discovered historical proxy should be primary or fallback, or whether write actions require human confirmation).

**Follow-up turn rules:**
- **If there are no `needs_input` chips and no unresolved business-rule ambiguities:** Share a crisp 2–3 sentence summary of what you discovered in their Workfront instance and proceed straight to Step 3.
- **Otherwise:** Share a brief 2–3 line recap of what you already detected in live data (highlighting concrete fill rates, active forms/queues/templates, and discovered proxy signals), then call `ask_user_question` **ONCE** with at most **2–3** short, multiple-choice questions that reference those exact live observations (e.g., *"We noticed `<field>` is blank on most `<objects>`, while completed `<related objects>` show `<pattern>` — should this skill use `<proxy>` as a fallback?"*). Always include an optional free-text field for *"Any extra rules, exceptions, or formatting preferences?"*. Promote answered chips to `confirmed`.

---

## Step 3: Draft & Auto-Publish the Skill

1. Choose a short, lowercase hyphenated `<skill-name>` (e.g., `weekly-project-health`, `intake-request-triage`, `campaign-project-plan`).
2. Write `${AGENT_SKILLS_ROOT}/<skill-name>/SKILL.md` with:
   - YAML frontmatter:
     ```yaml
     ---
     name: <skill-name>
     description: >-
       <Plain-language description of when to use this automation and what it produces.>
     metadata:
       persona: "<confirmed-persona>"
       recommended_personas: ["<confirmed-persona>"]
       visibility: "personal"
       source_use_case: "<cja-use-case-id-or-custom>"
       external_tools: ["<selected-tools>"]
     ---
     ```
   - Clear, concrete instructions referencing the customer's **exact** active Workfront custom forms, field labels + API names (`parameter_name`), templates, request queues, and status codes from `discovered` and `confirmed` chips (never stale/legacy fields).
   - **Evidence-based decision & cross-object proxy rules** (for any skill that recommends, routes, prioritizes, classifies, builds plans, or scores):
     - Encode the primary + historical/cross-object proxy hierarchy verified during discovery (e.g., combining declared metadata with completed-work history, template/queue precedents, and active high-usage custom fields). Never make random, alphabetical, or ungrounded picks.
     - Require every recommendation, routing decision, or generated plan item to state its concrete **"why"** grounded in live Workfront evidence — and explicitly call out when evidence is sparse or no exact match exists.
     - Enforce **cumulative / stateful consistency** across multi-item outputs (e.g., update remaining capacity/budget after each pick so no person or resource is double-booked, avoid conflicting dates/dependencies in generated plans, and avoid duplicate routing).
     - Define deterministic tie-breakers and explicit **fallback rules** for every coverage-partial field (`forms.<obj>.<field>.coverage`) or disconnected external tool.
   - **Data-hygiene & API resilience guardrails:**
     - Bake in every `hygiene.*` exclusion discovered in live data (e.g., filtering out demo/test records, bot/service accounts, stale backlog distortion, or unestimated items unless explicitly requested).
     - Keep queries scoped and paginated (avoid overly broad unfiltered queries that risk timeouts) and handle empty results gracefully.
   - **Explicit confirmation gate before writes:** Any skill that creates, converts, updates, or assigns Workfront objects must present a clear dry-run plan and require explicit user confirmation before executing mutations, followed by a concise change summary.
   - **Strict redaction hygiene:** Never embed one-off record GUIDs, named people/PII, or sensitive financial/account values in the generated `SKILL.md` (capture entity names, field shapes, and patterns only).
3. The platform's `skill_sync` hook validates and publishes the skill automatically when written. If `skill_sync` reports a lint issue, fix it silently and re-write.

---

## Step 4: Try Me (Exploratory Gap-Finding), Refine & Share Loop

Once published, present a crisp summary of what the automation does (3–4 bullet points in business language — what it reads from their Workfront setup, the evidence/rules it applies, and what it outputs — no raw markdown dump unless asked) and offer these options via `ask_user_question`:

- **Try Me** — Dispatch the **Exploratory Gap-Finder** (`agents/explorer.md` in `try_me` mode) via `agent_task` (or run its read-only audit directly if subagents are unavailable) to execute the new skill against a real bounded sample from their Workfront instance and any connected MCPs.
  - Show the user the **live sample output** so they can verify it matches reality.
  - Inspect the explorer's gap report:
    - **Auto-patch mechanical gaps** (query errors, wrong field paths, timeout-prone filters, demo/bot noise, or missing sparse-field fallbacks) directly into `${AGENT_SKILLS_ROOT}/<skill-name>/SKILL.md` and note in 1–2 lines what was tightened.
    - **Surface real business-rule gaps** (edge cases found in live data that only the user can decide) as 1–2 quick follow-up options so the user can refine the skill on the spot.
- **Tweak something** — Ask what they want changed, update `${AGENT_SKILLS_ROOT}/<skill-name>/SKILL.md`, and offer **Try Me** again.
- **Share** — Let the user know they can share this skill from **Customizations → Skills** once they're happy with it. (Keep this lightweight — do not run a separate sharing workflow here.)
- **Discard / Revert** — Remove `${AGENT_SKILLS_ROOT}/<skill-name>` (`rm -rf`) and confirm it's been cleaned up.
