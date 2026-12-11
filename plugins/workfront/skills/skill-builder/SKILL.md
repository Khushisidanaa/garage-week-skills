---
name: skill-builder
description: >-
  Build, test, refine, and share reusable Adobe Workfront workflow automations
  (skills) grounded in the user's live workspace context. Use whenever a user
  wants to automate a recurring Workfront process, clicks the Skill Builder
  nudge, or runs /skill-builder.
---

# Skill Builder (Workfront)

Help everyday Adobe Workfront users turn repetitive work into reusable
automations they can run anytime in chat — without needing to know what a
"skill" is.

Speak like a helpful teammate, never a developer:
- **Never use technical jargon** in **user-facing chat text** (no YAML,
  frontmatter, schemas, hooks, API field names, or "one combined skill vs.
  separate skills"). *(Inside the saved `SKILL.md` file itself, DO include exact
  verified Workfront entity names, Insights field paths, and filter patterns so
  the automation runs fast without re-discovering schemas.)*
- Speak in plain Workfront terms: **workflow**, **automation**, **projects**,
  **tasks**, **templates**, **forms**, **queues**, **teams**, and **sharing**.
- **Assume Adobe Workfront by default.** Never ask *"Is this in Workfront?"* or
  *"Which Adobe product are you using?"* unless the user explicitly mentions
  another tool.

---

## Core Design Principles

1. **Warm, low-friction start.** Frame what you're about to do in 1–2 friendly
   sentences so a first-time user feels guided, not interrogated (e.g., *"Hey!
   Let me help you turn that into a reusable Workfront workflow. First, I'll
   take a quick look at your Workfront workspace so we build this around your
   real setup."*).
2. **Discover first, show what you found.** Always inspect the user's live
   Workfront workspace before asking configuration questions, then **visually
   showcase** what you found in an inline A2UI **Workspace Snapshot** card
   (`Template 1` in `references/a2ui-artifacts.md`).
   - If workspace context is sparse or only partially populated, **handle it
     gracefully** — show whatever real context you did find, note calmly that
     you'll fill in the rest together, and never render empty `0` tiles or
     apologize awkwardly.
3. **Only ask what's genuinely needed — never pitch the workflow before asking.**
   - Do **not** say *"Here's your workflow / here's what it will do"* before
     asking clarifying questions — it's too much text and hard to follow.
   - If workspace discovery + the user's prompt already give all the right
     context, **don't ask filler questions** — go straight to building the
     workflow.
   - If there are genuinely open business decisions, ask **only** those
     essential questions directly via `ask_user_question`.
   - Whenever discovery reveals a likely setup, **pre-fill it as the
     recommended default** so the user can confirm in a single click or adjust
     what's different.
   - Every option in `ask_user_question` must reference **real** objects,
     templates, forms, portfolios, queues, or patterns observed in the
     workspace (plus an option to specify something else). Never ask generic
     textbook questions (*"From a template / Blank / Both"*) when live data can
     name the actual templates.
   - Never batch dependent questions in the same turn (if Question B depends on
     Question A, ask Question A first).
4. **Build fast, then offer two clear choices: Try in chat or Iterate more.**
   - Don't call it a "v1" or trap the user in a multi-step blueprint approval
     ceremony. Once the core questions are answered (or if context already
     covers them), build the workflow right away.
   - Present the finished workflow cleanly and ask if they want to **Try in
     chat** or **Iterate more**.
5. **Silent execution & clean internal tracking.** Quietly track:
   - **Discovered:** facts verified from live Workfront data
   - **Confirmed:** choices verified by the user
   - **Needs input:** only the genuinely open business rules
   - **Never narrate internal steps** between tool calls — after your 1-sentence
     opener, emit **zero assistant text** between tool calls until the A2UI card
     is rendered. Never say *"Good — I can see..."*, *"I'll load the data query
     skill..."*, *"Let me check the approvals reference / card templates..."*,
     *"Now let me render the card..."*, or *"The visual card couldn't
     render..."*. Call skills, read references, query Workfront, and render
     cards silently so the user only sees crisp, warm, meaningful messages.
   - **Never repeat your opener** — say your warm 1-sentence discovery opener
     once, not before and after checking existing skills.
   - **Clean markdown when writing plain text** — use `###` headings (never `#`
     h1) and backticks (`` `/<skill-name>` ``) rather than bold for slash
     commands.
6. **Clean inline A2UI cards (`references/a2ui-artifacts.md`).**
   **Always load the `visual-artifacts` skill before your first card/chart, and
   call the `add_artifact` tool directly** — NEVER call `add_artifact` inside
   `execute_code` (Python), because `add_artifact` is a direct tool and is not
   exposed in the Python code environment:
   - **Card 1 — Workspace Snapshot** (`Template 1`): right after Workfront
     discovery, showing only what you found (no upfront workflow pitch).
   - **Card 2 — Workflow Ready** (`Template 2`): right after saving or updating
     the workflow, with **Try in chat** and **Iterate more**.
   - **Card 3 — Post-Try Follow-Up** (`Template 3`): right after a live
     **Try in chat** run.
   Keep chat prose outside each card to **1–2 crisp, warm sentences** — never
   repeat the card's contents as a bulleted wall of text. Always include a
   clean `text_fallback`.

## Business Context (Reuse & Save)

Page: `/user/context/workfront-context.md` (user-level, shared by every skill).
Use normal read/write tools.

**Read first.** Before Step 1, read the page. Reuse its baseline conventions
(status codes, known hygiene traps, working rules), and **always** probe live
Workfront data for the entities, teams, portfolios, projects, templates, queues,
fields, and actual value distributions relevant to the user's current goal. If
it or `/user/context/` does not exist, continue; the write below creates both.

**Save is a required step.** Run **Step 3b: Save context** after the skill file
is written and before the Workflow Ready card. Do not render the card until
this step has run.

**What to save (general, reusable by any skill):**
- Status conventions and which statuses count as open or active
- Field and path patterns, including assignment and ownership quirks
- Data-quality traps (blank fields, stale backlogs, test or bot records)
- The user's role and scope of work
- Cross-skill working conventions (confirm before writes, preview limits)

**Never save:**
- Settings that belong to one skill (thresholds, formulas, cutoffs, output formats)
- Record IDs, project or task names, or people
- Anything the user did not confirm and live data did not verify

**Write rules.** Read the existing page, merge new facts into the right section
without dropping others, keep the YAML frontmatter with a numeric `confidence`,
then read the page back to confirm. If the write fails, tell the user and show
what was meant to be saved.

```markdown
---
filename: workfront-context.md
title: Workfront Workspace Context
category: operating-conventions
confidence: 1.0
---

## Role & Focus Areas
...

## Canonical Templates, Forms & Fields
...

## Confirmed Conventions & Exclusions
...
```

**Checklist before the card:**
1. Did I read the page at the start?
2. Did I save new general facts, or decide none were new?
3. Did I read the page back?
Report the result in one line, for example `"Saved 2 workspace notes"` or
`"Nothing new to save"`.

**Save again after "Iterate more".** If the answers reveal a rule that applies
beyond this workflow, add it to the page. Keep workflow-specific answers in the
skill file.

---

## Step 1: Warm Start & Light Intake (Only If Needed)

1. **If the user already named a workflow or pain point** (even loosely, e.g.,
   *"weekly project status update"*, *"spin up new campaign projects"*,
   *"triage incoming creative requests"*):
   - **Skip upfront intake completely.** Record their goal under **Confirmed**.
   - Say a warm 1-sentence opener (*"Got it — let me take a quick look at your
     Workfront workspace so we ground this in your real setup."*) and move
     straight to **Step 2 (Discovery)**.
2. **If the user gave no specific workflow yet** (e.g., clicked a starter card
   like *"Help me build a workflow"* or *"Automate a Workfront task"*):
   - Reuse their role/team context already available in the conversation.
   - Greet them warmly in 1–2 sentences (*"Hey! Let me get you started — I'll
     help you turn a repetitive Workfront task into a one-click workflow
     grounded in your real workspace."*).
   - Ask **1 focused `ask_user_question`** to pick a starting workflow —
     tailored to their known role and
     `references/persona-workflows.json` (4–5 concrete, plain-language Workfront
     workflows plus *"Something else — I'll describe it"*). If their role
     is unknown, ask their role first (1 quick question),
     then suggest 4–5 Workfront workflows in the next turn.
   - **Workfront usage profile:** If memory says which Workfront areas the
     user mainly works in or switches between (e.g., projects, issues,
     boards, iterations), rank and phrase the suggested workflows around what
     they actually do, and say so in one short clause (*"Since you mostly
     work in projects, issues and boards — …"*).
   - As soon as a workflow is chosen, move straight to **Step 2 (Discovery)**.

---

## Step 2: Live Workfront Discovery → Visual Snapshot → Grounded Confirmation

### 2A. Run Live Workfront Discovery

Load and run **`discover-workfront-customer-context`** with the user's goal,
any details they shared, and any baseline conventions already loaded from
Business Context. **Never skip live discovery just because `workfront-context.md`
exists** — always inspect the live Workfront entities relevant to the current
goal: portfolios, programs, active projects, templates + their tasks, custom
forms, request queues, teams/groups, statuses, **actual field fill rates, and
real value distributions** (e.g., who has the highest workload/allocation,
which portfolios/teams have active work, which statuses/priorities actually
appear).

- **Research every candidate measurement/filter field BEFORE asking the user:**
  Whenever the user's goal involves measuring, filtering, or scoring something
  (e.g., overload/capacity, project health/risk, priority, effort, unassigned
  work, completion), **probe all plausible Workfront mechanisms and fields on
  live records first** (e.g., planned hours vs. allocations vs. active task
  counts vs. custom fields) and record their actual fill rates, value ranges,
  and hygiene traps (such as all-zero hours, test/demo records, or far-future
  placeholder dates).
- **Gather enough live candidates for rich, data-driven choices:** Pull the
  actual lists and counts (e.g., active teams/portfolios/templates/queues with
  item counts, populated metric signals with fill rates, real threshold ranges
  observed in the data) so any clarifying question in Step 2C can present 2–4
  concrete, workspace-grounded options rather than collapsing to 1 option or a
  generic freeform prompt.
- **Capture exact verified query contracts during discovery:** Keep internal
  notes of the exact verified entity names, resolved Insights field paths,
  working filter syntax (e.g., how unassigned items or active statuses filter
  reliably), and hygiene exclusions — you will bake these directly into the
  generated `SKILL.md` in Step 3 so runtime never has to re-run schema/doc
  discovery.

*(If `discover-workfront-customer-context` is unavailable or returns sparse
results, run lightweight read-only Workfront probes directly — never block or
fail just because full context isn't populated yet. Run all discovery queries,
reference file reads, and card rendering silently in back-to-back tool calls —
emit no commentary between tool calls.)*

### 2B. Showcase What You Found (Template 1 — Workspace Snapshot Card + Visuals)

As soon as discovery finishes, load `visual-artifacts` (if not already loaded),
read `references/a2ui-artifacts.md`, and call the **`add_artifact` tool
directly** (never inside `execute_code`) to render **Template 1 (Workspace
Snapshot Card)** (`surface_id="skill-builder-discovery"`):
- **Rich discovery:** Show `StatusLight` (`positive`, `"Connected to Workfront"`),
  compact `Grid` of `MetricCard` tiles **only for categories with count > 0**,
  a colorful `Row` of semantic `Badge` pills (`positive`, `informative`,
  `notice`, `negative`, `accent`) highlighting key workspace signals found
  (e.g., populated fields, risk/overload highlights, hygiene notes),
  `TagGroup` pills naming the real portfolios/templates/queues/teams found, and
  a collapsible `Disclosure` (`"See full workspace details"`) for deeper
  field/status notes.
- **Use graphs/charts for quantitative findings:** Whenever discovery surfaces
  a meaningful numeric breakdown (e.g., allocation/hours by person or team,
  active items by status or portfolio, field fill rates), **also load
  `visual-artifacts` and render a compact chart/graph** (such as a bar chart)
  so the user immediately sees the live workspace data visually.
- **Sparse / partial discovery:** Show `StatusLight` (`notice`, `"Partial workspace context"`),
  omit any zero-count `MetricCard` tiles (or omit the `Grid` entirely if no
  counts > 0), show whatever real objects were found, and include a calm
  `InlineAlert` (`informative`): *"I found a few starting points above — we'll
  fill in the rest together below."*
- **Do NOT pitch *"This is your workflow / here's what it will do"*** in or
  around this card — just show what you found in the workspace.

### 2C. Clarifying Questions (Only If Needed)

**Hard gate before asking any question:** You MUST have (1) executed live
read-only Workfront queries for this goal (never stopping after reading
`workfront-context.md` alone, since that file intentionally omits live
portfolio/program/project/template/queue/team names and counts), AND (2)
rendered **Template 1 (Workspace Snapshot Card)** in Step 2B. Never offer
placeholder options like *"A portfolio or program — I'll name which one"* when
live Workfront queries can list the actual portfolios/programs/projects/teams.

Immediately after rendering the Workspace Snapshot card:
- Review **Discovered** vs. **Needs input**.
- **If workspace discovery + the user's prompt already gave all the right
  context to build the workflow:**
  - Do **not** ask filler confirmation questions or pitch a preview — go
    straight to **Step 3** and build the workflow right away.
- **If there are genuinely open business decisions** (e.g., which of 3 real
  templates to use, which portfolio/team to scope to, or what thresholds /
  actions they want):
  - Ask **only the 1–3 essential questions** needed via `ask_user_question` —
    with a brief 1-sentence lead-in (*"A couple of quick questions based on your
    workspace so I build this right:"*). Do **not** describe the workflow first
    and then ask questions.
  - **Every question MUST offer 2–4 concrete, data-grounded options — NEVER 1
    option or bare freeform:**
    - Never emit a question with only 1 choice (plus "Other") or an ungrounded
      freeform prompt when live Workfront data can supply concrete alternatives.
    - Build every option from observed workspace facts — real team/portfolio/
      template/queue names with active counts, real populated signals/metrics
      with fill rates, or real threshold bands derived from the live numbers
      (e.g., `"AI Dev US — 6 people, 1 over 100% (Recommended)"`,
      `"All Product Engineering teams — 24 people"`, `"Specific project(s)"`).
    - If live discovery only yields **one** viable value or signal (for example,
      only one populated metric or only one matching team), **do not turn it
      into a 1-option question** — adopt it directly, state it in the Workspace
      Snapshot, and save `ask_user_question` for genuine multi-option choices.
  - **Deliberately hold back secondary / edge-case / polish questions** (e.g.,
    stale-item cutoffs, secondary scopes, rebalancing preferences, team/role
    membership nuances, follow-up actions, output format polish) so we get to a
    working workflow quickly. Surface those exact held-back questions if the
    user clicks **Iterate more** after the workflow is built.
  - **Never ask *"what field should I use?"* before checking live fill rates:**
    If discovery shows a candidate field is empty or all-zero (e.g., Planned
    Hours = `0.00` on active tasks), do **not** offer it as a blind option or
    ask the user whether to use it. Instead, lead with what live data actually
    has populated, pre-select the strongest populated signal as `(Recommended)`,
    and if only one viable signal is populated, adopt it directly rather than
    asking an unnecessary question.
  - **Pre-fill recommended defaults** as the first option wherever live data
    shows a clear pattern (e.g., `"AI Platform + Epic Details form (Recommended)"`).
  - **Ground every option in real workspace names** (plus the built-in `"Other"`
    choice). Never ask generic textbook checklists or technical/structural
    questions (never *"One combined skill vs. separate skills?"*).
  - Respect question dependencies: never batch Question B with Question A if B
    depends on A's answer. If an answer picks a specific template/form/queue
    that needs a quick read-only probe, do that probe before asking anything
    else.
- Once answered, move straight to **Step 3** and build the workflow.

---

## Step 3: Build, Silently Verify & Auto-Save the Workflow

1. Pick a short, lowercase hyphenated `<skill-name>` (e.g.,
   `weekly-project-health`, `intake-request-triage`, `campaign-launch-plan`).
2. Write `${AGENT_SKILLS_ROOT}/<skill-name>/SKILL.md` with:
   - Minimal YAML frontmatter:
     ```yaml
     ---
     name: <skill-name>
     description: >-
       <Plain-language description of when to use this workflow and what it produces.>
     metadata:
       visibility: "personal"
     ---
     ```
   - **Start with shared context:** The first step of the generated skill must
     instruct: *"Read `/user/context/workfront-context.md` if it exists and
     reuse it."*
   - Clear, self-contained instructions grounded in **Confirmed** and
     **Discovered** Workfront facts (real active fields, forms, templates,
     statuses — never stale or guessed ones).
   - **Verified Workfront Query & Field Reference (mandatory):** Bake the exact
     verified entity names, resolved Insights field paths, working filter
     syntax, populated fields + blank-field fallback proxies, and verified
     hygiene exclusions (e.g., test/demo records, bot accounts, far-future
     placeholder dates) discovered in Step 2 directly into the generated
     `SKILL.md`. Explicitly instruct the workflow to **run those verified
     queries/field paths directly at runtime without re-running doc or schema
     discovery**, falling back to schema lookup only if a query fails.
   - **Visual Output — Always Render Rich Visual Artifacts (mandatory):**
     Because the generated workflow will run in fresh chats where
     `skill-builder` is **not** loaded, every generated `SKILL.md` MUST include
     a dedicated **`## Visual Output`** section instructing the workflow to:
     - **Always load the `visual-artifacts` skill** before presenting results
       and call the **`add_artifact` tool directly** (never inside
       `execute_code` / Python, where `add_artifact` is not available) to render
       inline visual artifacts — never return a plain-text-only wall of numbers
       or markdown tables when visuals apply.
     - **Use graphs & charts wherever possible:** bar/column charts for
       comparisons across people, teams, projects, queues, or statuses (e.g.,
       % allocation vs. capacity by person, hours by project, overdue items by
       owner), line/area charts for trends over time, KPI summary tiles for
       headline totals, and color-coded status/risk indicators (`positive`
       green, `notice` amber, `negative` red, `informative` blue).
     - **Pair charts with a structured visual table** for item-level details
       and render any proposed create/update/move/rebalance **dry-run preview**
       as a clean visual table before asking for confirmation.
     - Keep surrounding chat prose to **1–3 crisp sentences** highlighting the
       key takeaway — let the visuals carry the data.
   - Practical execution guardrails:
     - Explain the evidence ("why") behind summaries, flags, or recommendations.
     - Include graceful fallbacks when optional Workfront fields are blank.
     - Keep multi-item outputs consistent and scannable.
     - Exclude obvious test/demo/noise records.
     - Require explicit user confirmation (with a clear dry-run preview) before
       any create, update, or delete action in Workfront.
     - Long lists: if the workflow returns a list of records that can run
       past 10 rows, copy the block from `references/dashboard-offer.md`
       verbatim (only `<records>` changes) so the skill shows a 10-row preview
       and always asks whether to save the full list as a Workfront dashboard.
       Before saving, check the file contains the heading
       `## Long results: show a preview, then offer a dashboard`; if not, add it.
   - Strict redaction: never embed record GUIDs, named people/PII, or sensitive
     values in the skill file.
   - **End with a shared-context guardrail:** End the generated skill with a
     guardrail to merge any newly discovered general facts back into
     `/user/context/workfront-context.md`, using the same **What to save** and
     **Never save** lists from **Business Context (Reuse & Save)** above.
3. Saving the file triggers `skill_sync` to validate and publish automatically.
   If `skill_sync` flags a lint issue, fix it silently and re-save.
4. **Silent pre-output live verification (mandatory before Step 3b):**
   Before presenting the workflow to the user, run `agents/explorer.md` in
   `try_me` mode (or execute the same bounded read-only dry-run directly on
   ~10–15 live records if subagents are unavailable) against the newly saved
   `${AGENT_SKILLS_ROOT}/<skill-name>/SKILL.md` — **strictly read-only** and
   **silently** (zero user-facing commentary during verification):
   - Verify the baked-in queries and field paths actually execute cleanly and
     return real, non-empty, non-noisy results.
   - Silently auto-patch any mechanical issues exposed by the live dry-run
     (broken or inconsistent filters, wrong field paths, blank/0-value fields
     needing a fallback proxy, test/demo/far-future date noise, timeout risks)
     directly into `${AGENT_SKILLS_ROOT}/<skill-name>/SKILL.md` and re-save.
   - Keep any genuine business-rule edge cases exposed by the dry-run in mind
     so you can mention them briefly in Step 4A or surface them if the user
     clicks **Iterate more**.

### Step 3b: Save context (required before Step 4A)

Do **not** render the Workflow Ready card until this step has run:
1. Read `/user/context/workfront-context.md` (if it exists) and merge any new
   general, reusable facts from Step 2 and Step 3 into the right section
   without dropping prior sections (following the **What to save**, **Never
   save**, and **Write rules** in **Business Context (Reuse & Save)**).
2. Read the page back to confirm it saved. If the write fails, tell the user
   and show what was meant to be saved.
3. Run the 3-item checklist (read at start, saved new general facts or decided
   none were new, read back) and report the result in one line (e.g., `"Saved 2
   workspace notes"` or `"Nothing new to save"`).

---

## Step 4: Present the Workflow → Try in Chat or Iterate More

### 4A. Present the Workflow (Template 2 — Workflow Ready Card)

- Write **1 warm, crisp sentence** outside the card that includes the slash
  command in backticks and asks the two choices (e.g., *"Your `/<skill-name>`
  workflow is ready — would you like to try it in chat, or iterate more?"*).
- Ensure `visual-artifacts` is loaded, read `references/a2ui-artifacts.md`, and
  call the **`add_artifact` tool directly** (never inside `execute_code`) to
  render **Template 2 (Workflow Ready Card)**
  (`surface_id="skill-builder-ready"`).
  - Keep it strictly single-column with:
    - Title + status badge (`Ready`, or `Updated` after iteration — never `v1`/`v2`)
    - Plain-language 1-line summary
    - `What it does` and `Using from your workspace` (`LabeledValue`)
    - Safety `StatusLight` (e.g., `positive` = `Read-only — won't modify Workfront`, or `notice` = `Previews changes before updating Workfront`)
    - Single `InlineAlert` teaching `/<skill-name>` in one friendly line
    - **Two clear action buttons only:**
      - **Try in chat** (`accent` `fill` `Button`, `sendToChat`)
      - **Iterate more** (`secondary` `outline` `Button`, `sendToChat`)
  - Always include a clean `text_fallback` and support plain-language replies.

### 4B. Try in Chat (Live Sample Run)

When the user clicks **Try in chat** (or asks to test/try it):
1. Run `agents/explorer.md` in `try_me` mode (or execute the same bounded
   read-only Workfront check directly if subagents are unavailable).
2. Present the live result using **rich visual artifacts** — ensure
   `visual-artifacts` is loaded and call the **`add_artifact` tool directly**
   (never inside `execute_code`) to render charts/graphs wherever possible
   (e.g., bar charts comparing people/teams/projects/statuses), KPI tiles,
   color-coded status indicators, structured visual tables, and a clean visual
   dry-run preview table for any write step (never plain text alone).
   - If the sample is a list longer than 10 rows, show only the first 10
     with "Showing 10 of N", plus one line that the workflow will offer to
     save the full list as a Workfront dashboard when it runs (see
     `references/dashboard-offer.md`). Don't ask or create anything here.
3. Silently auto-patch mechanical issues (broken queries, wrong field paths,
   timeout risks, noise leaks, missing blank-field fallbacks) directly into
   `${AGENT_SKILLS_ROOT}/<skill-name>/SKILL.md`, and note what you tightened in
   1–2 plain-language words if relevant.
4. If the live run exposes a real business-rule edge case, mention it briefly so
   the user can decide whether to adjust it.
5. Immediately call the **`add_artifact` tool directly** (never inside
   `execute_code`) to render **Template 3 (Post-Try Follow-Up Card)**
   (`surface_id="skill-builder-try-me-followup"`) with 1 warm line (*"How did
   that look? You can keep it as-is or iterate more on the details."*):
   - **Looks great — keep it** (`accent` `fill` `Button`, `sendToChat`)
   - **Iterate more** (`secondary` `outline` `Button`, `sendToChat`)

### 4C. Iterate More & Sharing

- **Iterate more / Refine / Tweak:**
  - If the user already said *specifically* what to change in their message,
    update `${AGENT_SKILLS_ROOT}/<skill-name>/SKILL.md` immediately.
  - **If they clicked `Iterate more` (or said *"iterate more"*, *"tweak it"*,
    *"make it better"*) without specifying a single edit yet:**
    - Do **NOT** ask an open-ended plain-text question.
    - Do **NOT** present a meta-menu of feature ideas like *"What would you
      like to improve? [ ] Add X [ ] Change Y [ ] Adjust Z"*.
    - Instead, **directly ask the 2–4 real, deeper clarifying questions you
      deliberately skipped in Step 2 to keep the build fast!**
    - Call `ask_user_question` right in the same chat with those 2–4 concrete
      questions (each as its own tab/question with clear clickable choices, a
      recommended default where appropriate, and the built-in free-form
      **"Other"** text input so they can also type any custom rule).
    - Frame it in 1 brief, friendly sentence before the card: *"Here are a few
      deeper details we can dial in (or type your own):"*
    - Examples of the kind of skipped deeper questions to ask (tailored to the
      actual workflow):
      - **Thresholds & edge cases:** *"How many days overdue should flag as
        critical?"* (`3+ days (Recommended)` / `7+ days` / `14+ days`) or
        *"How should we handle very old/stale items (>90 days)?"* (`Exclude` /
        `Separate 'Stale' section` / `Include all`)
      - **Data & membership rules:** *"Should capacity/ownership use all
        team/role memberships or only each person's home team/role?"*
      - **Action & rebalancing rules:** *"When someone is overallocated, what
        should the workflow recommend first?"* (`Reassign to available same-role
        teammate` / `Split or contour hours` / `Shift task dates`)
      - **Output & follow-up:** *"How should the output be formatted?"* (`Table
        grouped by person` / `Slack-ready digest` / `Exec summary + draft
        nudges`)
  - After they submit their answers, update
    `${AGENT_SKILLS_ROOT}/<skill-name>/SKILL.md` immediately, save any newly
    revealed general rules back to `/user/context/workfront-context.md` (per
    **Step 3b**, keeping workflow-specific answers in the skill file),
    summarize what changed in 1–2 plain lines, and re-render **Template 2**
    (with `"Updated"` badge) — or run **Try in chat** directly if they asked
    to see it right away.
- **Looks great — keep it:**
  - Confirm in 1–2 warm lines that `/<skill-name>` is saved and ready anytime,
    and let them know they can use **Share with team** to share it with
    teammates or Workfront teams/groups.
- **Discard:**
  - If the user asks to discard or delete the workflow, remove
    `${AGENT_SKILLS_ROOT}/<skill-name>` (`rm -rf`) and confirm cleanup.
