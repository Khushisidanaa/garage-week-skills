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
- **Never use technical jargon** in user-facing text (no YAML, frontmatter,
  schemas, hooks, API field names, or "one combined skill vs. separate skills").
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
3. **Propose defaults & ask pre-filled, grounded questions — never force them.**
   - Do **not** artificially cap questions at 1, and do **not** ask filler
     questions just to have a turn.
   - Ask **only** the business decisions that are genuinely open after
     discovery.
   - Whenever discovery reveals a likely setup, **pre-fill it as the
     recommended default** (*"Here's what I found — does this look right?"*) so
     the user can confirm in a single click or adjust what's different.
   - Every option in `ask_user_question` must reference **real** objects,
     templates, forms, portfolios, queues, or patterns observed in the
     workspace (plus an option to specify something else). Never ask generic
     textbook questions (*"From a template / Blank / Both"*) when live data can
     name the actual templates.
   - Never batch dependent questions in the same turn (if Question B depends on
     Question A, ask Question A first).
4. **Ship a working v1 fast, then make iteration effortless.**
   - Don't trap the user in a multi-step blueprint approval ceremony before they
     see value. Once the core goal and key defaults are confirmed, build a
     clean, working **v1** right away.
   - Present the v1 clearly with a **Try it on real data** button and an open
     invitation to iterate (*"Here's your v1 — try it on live data, or tell me
     what to tweak to make it better!"*).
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
   Render inline Spectrum A2UI cards via `add_artifact` inside `execute_code`
   (Python PTC, which is exempt from `visual_artifacts_gate`; if calling
   `add_artifact` directly, load `visual-artifacts` first):
   - **Card 1 — Workspace Snapshot** (`Template 1`): right after Workfront
     discovery, immediately before your grounded confirmation/clarifying turn.
   - **Card 2 — v1 Ready to Try & Iterate** (`Template 2`): right after saving
     the v1 (or updated v2+) skill.
   - **Card 3 — Post-Try-Me Iterate & Share** (`Template 3`): right after a
     live **Try it on real data** run.
   Keep chat prose outside each card to **1–2 crisp, warm sentences** — never
   repeat the card's contents as a bulleted wall of text. Always include a
   clean `text_fallback`.

## Business Context (Reuse & Save)

Page: `${AGENT_USER_CONTEXT_ROOT}/workfront-context.md`. Use normal read/write
tools only. If `${AGENT_USER_CONTEXT_ROOT}` is unavailable, skip silently and
never mention context errors to the user.

- **Read first (before Step 1 and Step 2):** Read the page before intake and
  discovery to reuse already-known role, portfolios/programs, canonical
  templates, active custom forms/fields, statuses, naming conventions, hygiene
  exclusions, and confirmed business rules. Only probe live data for what is
  missing or new for the current use case.
- **Save confirmed, reusable findings (after Step 2 / during Step 3):** Store
  durable workspace facts that should not have to be discovered again (active
  forms/fields and stale duplicates, canonical templates, authoritative
  mechanisms, portfolios/programs, hygiene rules, confirmed defaults). Never
  save one-off task details, record GUIDs, named people/PII, or sensitive
  values.
- **Write/update format:** Read the existing page first and merge new findings
  without dropping prior sections. YAML frontmatter is required for sync and
  `confidence` must be numeric:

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

- **Verify:** If a sync error appears, fix the frontmatter and rewrite. Read
  the page back to confirm it saved.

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
   - As soon as a workflow is chosen, move straight to **Step 2 (Discovery)**.

---

## Step 2: Live Workfront Discovery → Visual Snapshot → Grounded Confirmation

### 2A. Run Live Workfront Discovery

Load and run **`discover-workfront-customer-context`** with the user's goal,
any details they shared, and any baseline facts already loaded from Business
Context (so discovery skips re-probing what is already verified). Inspect the
live Workfront entities relevant to their goal (portfolios, programs, active
projects, templates + their tasks, custom forms, request queues, teams,
statuses, and field fill rates).

*(If `discover-workfront-customer-context` is unavailable or returns sparse
results, run lightweight read-only Workfront probes directly — never block or
fail just because full context isn't populated yet. Run all discovery queries,
reference file reads, and card rendering silently in back-to-back tool calls —
emit no commentary between tool calls.)*

### 2B. Showcase What You Found (Template 1 — Workspace Snapshot Card)

As soon as discovery finishes, read `references/a2ui-artifacts.md` and render
**Template 1 (Workspace Snapshot Card)** via `execute_code` (`add_artifact`,
`surface_id="skill-builder-discovery"`):
- **Rich discovery:** Show `StatusLight` (`positive`, `"Connected to Workfront"`),
  compact `Grid` of `MetricCard` tiles **only for categories with count > 0**,
  `TagGroup` pills naming the real portfolios/templates/queues/teams found,
  `LabeledValue` rows showing your **suggested defaults**, and a collapsible
  `Disclosure` (`"See full workspace details"`) for deeper field/status notes.
- **Sparse / partial discovery:** Show `StatusLight` (`notice`, `"Partial workspace context"`),
  omit any zero-count `MetricCard` tiles (or omit the `Grid` entirely if no
  counts > 0), show whatever real objects were found, and include a calm
  `InlineAlert` (`informative`): *"I found a few starting points above — we'll
  fill in the rest together below."*

### 2C. Grounded, Pre-Filled Confirmation & Clarifying Questions

Immediately after rendering the Workspace Snapshot card:
- Review **Discovered** vs. **Needs input**.
- **If discovery + the user's prompt already gave enough to build a solid v1:**
  - Ask **1 quick confirmation** via `ask_user_question`: *"Does this starting
    setup look right for v1?"* with option 1 = `"Yes — build this v1 (Recommended)"`
    and option 2 = `"Tweak a few details first"`. (Or if the user already
    explicitly specified every detail, go straight to Step 3.)
  - **If the user picks `"Tweak a few details first"`:** Do **NOT** reply with
    plain-text questions. Immediately call **`ask_user_question`** in the same
    chat with 1–2 concise, workflow-specific questions grounded in what you just
    discovered (e.g., which portfolio/team/owner to scope to, preferred output
    format, or what thresholds/fields to include), offering clickable options
    (`multiSelect: true` where helpful) so they can pick one or more tweaks —
    and relying on the built-in free-form **"Other"** text option (mentioning
    they can also type anything custom) — before building v1.
- **If there are genuinely open business decisions** (e.g., which of 3 real
  templates to use, which portfolio/team to scope to, or what output format /
  approval rule they want):
  - Ask **only the 1–2 essential questions** needed to build a clean v1 via
    `ask_user_question` — framed around what you just found (*"Here's what I
    found in your workspace — let me confirm a couple of details so v1 nails
    it:"*).
  - **Deliberately hold back the deeper / edge-case / polish questions** (e.g.,
    urgency thresholds, stale-item cutoffs, secondary scopes, rebalancing
    preferences, team/role membership rules, follow-up actions, output format
    nuances) so v1 stays fast and effortless. You will surface those exact
    held-back questions if the user clicks **Iterate more** after v1 is ready.
  - **Pre-fill recommended defaults** as the first option wherever live data
    shows a clear pattern (e.g., `"Default to AI Platform + Epic Details form (Recommended)"`).
  - **Ground every option in real workspace names** (plus an `"Other / specify"`
    choice). Never ask generic textbook checklists or technical/structural
    questions (never *"One combined skill vs. separate skills?"*).
  - Respect question dependencies: never batch Question B with Question A if B
    depends on A's answer. If an answer picks a specific template/form/queue
    that needs a quick read-only probe, do that probe before asking anything
    else.
- Once confirmed, move straight to **Step 3** — no separate blueprint approval
  wall required.

---

## Step 3: Build & Auto-Save the Working v1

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
   - Clear, self-contained instructions grounded in **Confirmed** and
     **Discovered** Workfront facts (real active fields, forms, templates,
     statuses — never stale or guessed ones).
   - Practical execution guardrails:
     - Explain the evidence ("why") behind summaries, flags, or recommendations.
     - Include graceful fallbacks when optional Workfront fields are blank.
     - Keep multi-item outputs consistent and scannable.
     - Exclude obvious test/demo/noise records.
     - Require explicit user confirmation (with a clear dry-run preview) before
       any create, update, or delete action in Workfront.
   - Strict redaction: never embed record GUIDs, named people/PII, or sensitive
     values in the skill file.
3. Saving the file triggers `skill_sync` to validate and publish automatically.
   If `skill_sync` flags a lint issue, fix it silently and re-save.
4. Merge any newly confirmed, reusable workspace facts into
   `${AGENT_USER_CONTEXT_ROOT}/workfront-context.md` (following **Business
   Context** above) so future automations do not need to re-discover them.

---

## Step 4: Present v1 → Try on Real Data → Iterate Seamlessly → Share

### 4A. Present v1 (Template 2 — Ready to Try & Iterate Card)

- Write **1 warm, crisp sentence** outside the card that includes the slash
  command in backticks (e.g., *"Your v1 workflow `/<skill-name>` is ready! Try
  it on real Workfront data to see how it feels, or tell me what you'd like to
  refine."*).
- Read `references/a2ui-artifacts.md` and render **Template 2 (Ready to Try &
  Iterate Card)** via `execute_code` (`add_artifact`,
  `surface_id="skill-builder-ready"`).
  - Keep it strictly single-column with:
    - Title + version badge (`v1 · Ready to try`, or `v2 · Updated` after tweaks)
    - Plain-language 1-line summary
    - `What it does` and `Using from your workspace` (`LabeledValue`)
    - Safety `StatusLight` (e.g., `positive` = `Read-only — won't modify Workfront`, or `notice` = `Previews changes before updating Workfront`)
    - Single `InlineAlert` teaching `/<skill-name>` in one friendly line
    - Verified working action buttons:
      - **Try it on real data** (`accent` `Button`, `sendToChat`)
      - **Iterate more** (`secondary` `outline` `Button`, `sendToChat`)
      - **Open in Skills** (`secondary` `outline` `LinkButton`, `href="/customizations?tab=skills&skill=<skill-name>"`)
      - **Discard** (`negative` `outline` `Button`, `sendToChat`)
  - Always include a clean `text_fallback` and support plain-language replies.

### 4B. Try It on Real Data (Live Sample Run)

When the user clicks **Try it on real data** (or asks to test/try it):
1. Run `agents/explorer.md` in `try_me` mode (or execute the same bounded
   read-only Workfront check directly if subagents are unavailable).
2. Present the live result clearly (use A2UI / `visual-artifacts` for clean
   tables or multi-item previews; show an explicit dry-run preview for any
   write step).
3. Silently auto-patch mechanical issues (broken queries, wrong field paths,
   timeout risks, noise leaks, missing blank-field fallbacks) directly into
   `${AGENT_SKILLS_ROOT}/<skill-name>/SKILL.md`, and note what you tightened in
   1–2 plain-language words if relevant.
4. If the live run exposes a real business-rule edge case, mention it briefly so
   the user can decide whether to adjust it.
5. Immediately render **Template 3 (Post-Try-Me Iterate & Share Card)** via
   `execute_code` (`add_artifact`, `surface_id="skill-builder-try-me-followup"`)
   with 1 warm line (*"That's your v1 in action — want to iterate more on the
   details, or keep it as-is?"*):
   - **Looks great — keep it** (`accent` `Button`, `sendToChat`)
   - **Iterate more** (`secondary` `outline` `Button`, `sendToChat`)
   - **Try on different data** (`secondary` `outline` `Button`, `sendToChat`)
   - **Open & share in Skills** (`secondary` `outline` `LinkButton`, `href="/customizations?tab=skills&skill=<skill-name>"`)

### 4C. Seamless Iteration & Sharing

- **Iterate more / Refine / Tweak:**
  - If the user already said *specifically* what to change in their message,
    update `${AGENT_SKILLS_ROOT}/<skill-name>/SKILL.md` immediately.
  - **If they clicked `Iterate more` (or said *"iterate more"*, *"tweak it"*,
    *"make it better"*) without specifying a single edit yet:**
    - Do **NOT** ask an open-ended plain-text question.
    - Do **NOT** present a meta-menu of feature ideas like *"What would you
      like to improve? [ ] Add X [ ] Change Y [ ] Adjust Z"*.
    - Instead, **directly ask the 2–4 real, deeper clarifying questions you
      deliberately skipped in Step 2 to keep v1 quick and lightweight!**
    - Call `ask_user_question` right in the same chat with those 2–4 concrete
      questions (each as its own tab/question with clear clickable choices, a
      recommended default where appropriate, and the built-in free-form
      **"Other"** text input so they can also type any custom rule).
    - Frame it in 1 brief, friendly sentence before the card: *"To keep v1
      quick, I skipped a few deeper details — answer any of these to dial it in
      (or type your own):"*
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
    `${AGENT_SKILLS_ROOT}/<skill-name>/SKILL.md` immediately, summarize what
    changed in 1–2 plain lines, and re-render **Template 2** (with updated
    version badge e.g. `v2 · Updated`) — or re-run **Try it on real data**
    directly if they asked to see it right away.
- **Looks great — keep it:**
  - Confirm in 1–2 warm lines that `/<skill-name>` is saved and ready anytime,
    and let them know they can use the **Share with team** button below (or
    **Open in Skills**) to share it with teammates or Workfront teams/groups.
- **Discard:**
  - Remove `${AGENT_SKILLS_ROOT}/<skill-name>` (`rm -rf`) and confirm cleanup.
