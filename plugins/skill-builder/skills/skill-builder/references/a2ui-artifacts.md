# A2UI Visual Artifacts & Interactive Cards (Skill Builder)

Use this guide when rendering inline Spectrum A2UI cards in `skill-builder`.
Three focused cards cover the entire journey — **what I found → workflow ready →
try & iterate**:

1. **Template 1 — Workspace Snapshot Card** (Step 2B: immediately after live
   Workfront discovery, showing only what was found — no upfront workflow
   pitch; adapts cleanly to rich OR sparse workspace context).
2. **Template 2 — Workflow Ready Card** (Step 4A: right after saving or
   updating the workflow, with **Try in chat** and **Iterate more**).
3. **Template 3 — Post-Try Follow-Up Card** (Step 4B: immediately after a live
   **Try in chat** run).

## Layout & Delivery Rules

- **Always load the `visual-artifacts` skill before your first `add_artifact`
  call.**
- **Always call the `add_artifact` tool directly** — NEVER call `add_artifact`
  inside `execute_code` (Python). `add_artifact` is a direct agent tool and is
  NOT exposed in the Python code sandbox.
- **Pass literal values inline in `components`** for these compact cards (no
  `execute_code` or `data_file` needed). Only use `data_file` when rendering
  large chart/table datasets written to disk.
- **Single-column vertical `Column` layout** for card sections. Use `Grid`
  (`columns: 2` or `3`) **only** for compact numeric `MetricCard` tiles with
  non-zero counts. Never place wide text blocks or `InlineAlert`s side-by-side
  in a `Row`.
- **Keep prose outside each card to 1–2 warm sentences.** Never repeat the
  card's contents as a bulleted wall of text above or below it.
- **Always include a clear `text_fallback`.** If `add_artifact` returns a
  validation error, fix the schema field and retry once.

---

## Verified Component Reference (Strict `z.strictObject` Schemas)

Only pass fields listed below:

- **`Column` / `Row`**: `id`, `component`, `children`, `gap` (`0|4|8|12|16|24|32`), `padding` (`0|4|8|12|16|24|32`), `wrap` (`"nowrap"|"wrap"`), `align`, `justify`, `borderWidth` (`0|1|2|4`), `borderRadius` (`"none"|"sm"|"md"|"lg"|"xl"`), `borderColor` (`"gray-200"|"gray-300"|"blue-900"`).
- **`Grid`**: `id`, `component`, `columns` (integer `2` or `3`), `children`.
- **`MetricCard`**: `id`, `component`, `label`, `value` (**must be a number** — never a string).
- **`TagGroup`**: `id`, `component`, `label`, `items` (`[{"id": "...", "label": "..."}]`).
- **`Disclosure`**: `id`, `component`, `title`, `child` (**singular** child ID — NOT `children`).
- **`StatusLight`**: `id`, `component`, `label`, `variant` (`"positive"|"informative"|"notice"|"negative"|"neutral"`).
- **`Text`**: `id`, `component`, `text`, `font` (`"heading-sm"|"heading-xs"|"title-sm"|"body"|"body-sm"|"detail"|"code-sm"`), `color` (`"heading"|"body"|"neutral-subdued"|"accent"|"code"`).
- **`Badge`**: `id`, `component`, `label`, `variant` (`"accent"|"informative"|"neutral"|"positive"|"notice"|"negative"`), `fillStyle` (`"bold"|"outline"|"subtle"`), `size` (`"S"|"M"|"L"|"XL"`).
- **`LabeledValue`**: `id`, `component`, `label`, `value`.
- **`InlineAlert`**: `id`, `component`, `variant` (`"informative"|"positive"|"notice"|"negative"|"neutral"`), `title`, `message`.
- **`Divider`**: `id`, `component` (no other props).
- **`Button`**: `id`, `component`, `label`, `variant` (`"accent"|"primary"|"secondary"|"negative"`), `fillStyle` (`"fill"|"outline"`), `action`.
- **`LinkButton`**: `id`, `component`, `label`, `href`, `variant`, `fillStyle`, `openInNewTab`.

### Verified Working Actions

Only use these verified actions (never use unregistered custom action names):

| Component / Action | Usage | Behavior |
|---|---|---|
| `Button` + `sendToChat` | `{"call": "sendToChat", "args": ["<message>"]}` | Sends `<message>` directly as the user's next turn. |
| `LinkButton` | `href: "/customizations?tab=skills&skill=<skill-name>"` | Navigates directly to the skill in **Customizations → Skills** (where full sharing & editing live). |
| `Button` + `copyToClipboard` | `{"call": "copyToClipboard", "args": ["/<skill-name>"]}` | Copies text to clipboard. |

*(Note: Coworker also renders native **Share with team**, **Try in chat**, and
**View in Skills** controls below created skills automatically.)*

---

## Template 1: Workspace Snapshot Card (Step 2B — Rich OR Sparse Discovery)

Adapts gracefully whether Workfront discovery returned rich data or only
partial/sparse context:
- Drops any `MetricCard` with `value == 0` (and omits the `Grid` if none are > 0).
- Includes a colorful `Row` of semantic `Badge` pills (`positive`, `informative`,
  `notice`, `negative`, `accent`) highlighting key data signals found (e.g.,
  populated vs. blank fields, overload/risk highlights, active scopes).
- Omits `TagGroup` if no named workspace entities were found.
- Switches the header `StatusLight` and adds a calm `InlineAlert` when context
  is partial (`is_sparse = True`).
- Whenever discovery surfaces quantitative breakdowns (e.g., workload/allocation
  by person or team, active items by status/portfolio, field fill rates), **also
  call `add_artifact` directly to render a companion chart/graph** alongside
  this card so the user sees the discovered data visually.

Call the **`add_artifact` tool directly** with arguments like:

```json
{
  "surface_id": "skill-builder-discovery",
  "title": "Workfront Workspace Snapshot",
  "display_mode": "inline",
  "components": [
    {
      "id": "root",
      "component": "Column",
      "gap": 12,
      "padding": 16,
      "borderWidth": 1,
      "borderRadius": "md",
      "borderColor": "gray-200",
      "children": ["header", "summary", "kpi_grid", "signal_row", "tags", "more_details"]
    },
    {
      "id": "header",
      "component": "Row",
      "gap": 8,
      "align": "center",
      "wrap": "wrap",
      "children": ["title", "status"]
    },
    {
      "id": "title",
      "component": "Text",
      "text": "What I found in your Workfront workspace",
      "font": "heading-xs"
    },
    {
      "id": "status",
      "component": "StatusLight",
      "label": "Connected to Workfront",
      "variant": "positive"
    },
    {
      "id": "summary",
      "component": "Text",
      "text": "<1 concise sentence summarizing what you observed in Workfront>",
      "font": "body-sm"
    },
    {
      "id": "kpi_grid",
      "component": "Grid",
      "columns": 3,
      "children": ["kpi1", "kpi2", "kpi3"]
    },
    {
      "id": "kpi1",
      "component": "MetricCard",
      "label": "<Real metric label, e.g. Open 2026 tasks>",
      "value": 224
    },
    {
      "id": "kpi2",
      "component": "MetricCard",
      "label": "<Real metric label, e.g. Active projects>",
      "value": 18
    },
    {
      "id": "kpi3",
      "component": "MetricCard",
      "label": "<Real metric label, e.g. Teams>",
      "value": 3
    },
    {
      "id": "signal_row",
      "component": "Row",
      "gap": 8,
      "wrap": "wrap",
      "children": ["sig1", "sig2", "sig3"]
    },
    {
      "id": "sig1",
      "component": "Badge",
      "label": "<Real positive signal, e.g. Planned Hours populated (84%)>",
      "variant": "positive",
      "fillStyle": "subtle",
      "size": "S"
    },
    {
      "id": "sig2",
      "component": "Badge",
      "label": "<Real notice/risk signal, e.g. 210 overdue 2026 tasks>",
      "variant": "notice",
      "fillStyle": "subtle",
      "size": "S"
    },
    {
      "id": "sig3",
      "component": "Badge",
      "label": "<Real scope signal, e.g. 3 active teams>",
      "variant": "informative",
      "fillStyle": "subtle",
      "size": "S"
    },
    {
      "id": "tags",
      "component": "TagGroup",
      "label": "Found in your workspace",
      "items": [
        { "id": "e1", "label": "<Real portfolio/team/template name>" },
        { "id": "e2", "label": "<Real portfolio/team/template name>" }
      ]
    },
    {
      "id": "more_details",
      "component": "Disclosure",
      "title": "See full workspace details",
      "child": "details_text"
    },
    {
      "id": "details_text",
      "component": "Text",
      "text": "<Brief plain-English notes on active fields, statuses, fill rates, or naming patterns>",
      "font": "body-sm",
      "color": "neutral-subdued"
    }
  ],
  "text_fallback": "Workfront workspace check complete: <1-sentence summary of what was discovered>."
}
```

**Conditional rules for Template 1:**
- Omit any `kpi*` whose count is `0` (and remove `"kpi_grid"` from
  `root.children` if all counts are `0`; use `columns: 2` if there are 2 KPIs).
- Omit `"signal_row"` if you have no verified signals; use semantic variants
  `"positive"` (green), `"informative"` (blue), `"notice"` (amber),
  `"negative"` (red), or `"accent"` (purple).
- Omit `"tags"` if no named workspace entities were found.
- If discovery is sparse (`0` KPIs and `<= 1` named entity), set `status` to
  `{"label": "Partial workspace context", "variant": "notice"}` and add an
  `InlineAlert` (`variant: "informative"`, `title: "Good starting point"`) to
  `root.children`.

---

## Template 2: Workflow Ready Card (Step 4A — After Saving or Updating)

Render immediately after writing `${AGENT_SKILLS_ROOT}/<skill-name>/SKILL.md`
by calling the **`add_artifact` tool directly**. Use `"Ready"` on first
creation, or `"Updated"` after an iteration. Keep actions to the two clear
choices: **Try in chat** and **Iterate more**.

```json
{
  "surface_id": "skill-builder-ready",
  "title": "Your Workfront Workflow is Ready",
  "display_mode": "inline",
  "components": [
    {
      "id": "root",
      "component": "Column",
      "gap": 12,
      "padding": 16,
      "borderWidth": 1,
      "borderRadius": "md",
      "borderColor": "gray-200",
      "children": ["header", "summary", "what_it_does", "grounding", "safety", "tip", "div1", "actions"]
    },
    {
      "id": "header",
      "component": "Row",
      "gap": 8,
      "align": "center",
      "wrap": "wrap",
      "children": ["title", "badge"]
    },
    {
      "id": "title",
      "component": "Text",
      "text": "<Plain-language workflow title>",
      "font": "heading-xs"
    },
    {
      "id": "badge",
      "component": "Badge",
      "label": "Ready",
      "variant": "positive",
      "fillStyle": "subtle",
      "size": "S"
    },
    {
      "id": "summary",
      "component": "Text",
      "text": "<1 warm sentence describing what this workflow does>",
      "font": "body-sm"
    },
    {
      "id": "what_it_does",
      "component": "LabeledValue",
      "label": "What it does",
      "value": "<Concise plain-English summary of the steps & visual output>"
    },
    {
      "id": "grounding",
      "component": "LabeledValue",
      "label": "Using from your workspace",
      "value": "<Real Workfront portfolios, templates, forms, or teams it uses>"
    },
    {
      "id": "safety",
      "component": "StatusLight",
      "label": "Read-only — won't modify Workfront",
      "variant": "positive"
    },
    {
      "id": "tip",
      "component": "InlineAlert",
      "variant": "informative",
      "title": "Run anytime with /<skill-name>",
      "message": "Type /<skill-name> in any chat whenever you want to run this again."
    },
    {
      "id": "div1",
      "component": "Divider"
    },
    {
      "id": "actions",
      "component": "Row",
      "gap": 8,
      "wrap": "wrap",
      "children": ["try_btn", "iterate_btn"]
    },
    {
      "id": "try_btn",
      "component": "Button",
      "label": "Try in chat",
      "variant": "accent",
      "fillStyle": "fill",
      "action": {
        "call": "sendToChat",
        "args": ["Try /<skill-name> on real Workfront data"]
      }
    },
    {
      "id": "iterate_btn",
      "component": "Button",
      "label": "Iterate more",
      "variant": "secondary",
      "fillStyle": "outline",
      "action": {
        "call": "sendToChat",
        "args": ["Iterate more on /<skill-name>"]
      }
    }
  ],
  "text_fallback": "Your Workfront workflow (/<skill-name>) is ready! Reply 'Try in chat' to test it live, or 'Iterate more' to dial in the deeper details."
}
```

*(If the workflow creates or updates Workfront records, set `safety` to
`{"label": "Always shows a preview before updating Workfront", "variant": "notice"}`.)*

---

## Template 3: Post-Try Follow-Up Card (Step 4B — After Live Sample Run)

Render right after showing the live sample output by calling the
**`add_artifact` tool directly** so keeping or iterating feels effortless.

```json
{
  "surface_id": "skill-builder-try-me-followup",
  "title": "How did that look?",
  "display_mode": "inline",
  "components": [
    {
      "id": "root",
      "component": "Column",
      "gap": 12,
      "padding": 16,
      "borderWidth": 1,
      "borderRadius": "md",
      "borderColor": "gray-200",
      "children": ["header", "guidance", "actions"]
    },
    {
      "id": "header",
      "component": "Row",
      "gap": 8,
      "align": "center",
      "wrap": "wrap",
      "children": ["title", "badge"]
    },
    {
      "id": "title",
      "component": "Text",
      "text": "What would you like to do next?",
      "font": "heading-xs"
    },
    {
      "id": "badge",
      "component": "Badge",
      "label": "Sample run complete",
      "variant": "positive",
      "fillStyle": "subtle",
      "size": "S"
    },
    {
      "id": "guidance",
      "component": "InlineAlert",
      "variant": "informative",
      "title": "Keep or iterate",
      "message": "Happy with how /<skill-name> ran? Keep it and share it with your team. Want to dial in thresholds, edge cases, or formatting? Click 'Iterate more' to refine it."
    },
    {
      "id": "actions",
      "component": "Row",
      "gap": 8,
      "wrap": "wrap",
      "children": ["keep_btn", "refine_btn"]
    },
    {
      "id": "keep_btn",
      "component": "Button",
      "label": "Looks great — keep it",
      "variant": "accent",
      "fillStyle": "fill",
      "action": {
        "call": "sendToChat",
        "args": ["Looks great — keep /<skill-name>"]
      }
    },
    {
      "id": "refine_btn",
      "component": "Button",
      "label": "Iterate more",
      "variant": "secondary",
      "fillStyle": "outline",
      "action": {
        "call": "sendToChat",
        "args": ["Iterate more on /<skill-name>"]
      }
    }
  ],
  "text_fallback": "Sample run complete for /<skill-name>. Reply 'Looks great — keep it' or 'Iterate more'."
}
```

---

## Testing & Publishing Changes

1. **Test locally:** Copy the edited skill folder to `aep-ai/.ao/skills/skill-builder-wip/`
   (with `SKILL.md` + `references/`), point `skills.sources` in your local manifest
   to it, and test in local Coworker chat. Revert local manifest edits before committing.
2. **Publish plugin updates:** Bump the version in both
   `.claude-plugin/marketplace.json` and `plugins/skill-builder/.claude-plugin/plugin.json`
   so Coworker clients pick up the updated skill.
