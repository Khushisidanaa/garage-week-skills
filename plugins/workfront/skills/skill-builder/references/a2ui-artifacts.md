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

- **Single-column vertical `Column` layout** for card sections. Use `Grid`
  (`columns: 2` or `3`) **only** for compact numeric `MetricCard` tiles with
  non-zero counts. Never place wide text blocks or `InlineAlert`s side-by-side
  in a `Row`.
- **Keep prose outside each card to 1–2 warm sentences.** Never repeat the
  card's contents as a bulleted wall of text above or below it.
- **Prefer calling `add_artifact` inside `execute_code` (Python PTC)** using
  the templates below — Python PTC is exempt from `visual_artifacts_gate`. If
  calling `add_artifact` directly, load `visual-artifacts` first.
- **Always include a clear `text_fallback`** and wrap calls in `try/except`,
  printing `result` because `add_artifact` can return validation errors without
  raising.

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
  load `visual-artifacts` and render a companion chart/graph** alongside this
  card so the user sees the discovered data visually.

```python
import json, os

try:
    working_dir = os.environ.get("AGENT_WORKING_DIR", "/workspace")
    data_path = os.path.join(working_dir, "skill-builder-discovery.json")

    # Populate from live Workfront discovery (only non-zero metrics will render)
    raw_kpis = [
        ("Active projects", 0),   # Replace with real integer counts
        ("Templates", 0),
        ("Custom forms", 0),
    ]
    kpis = [(label, count) for label, count in raw_kpis if isinstance(count, (int, float)) and count > 0][:3]

    # Populate with 2-4 colorful semantic signal badges from live data:
    # variants: "positive" (green), "informative" (blue), "notice" (amber), "negative" (red), "accent" (purple/blue)
    signals = [
        # ("Planned Hours populated (84%)", "positive"),
        # ("1 person over 100% capacity", "negative"),
        # ("3 active portfolios", "informative"),
    ]

    # Populate with 2-6 real Workfront names found (portfolios, templates, queues, teams)
    entities = [
        # {"id": "e1", "label": "AI Platform Portfolio"},
        # {"id": "e2", "label": "Campaign Launch Template"},
    ]

    is_sparse = len(kpis) == 0 and len(entities) <= 1

    payload = {
        "discovery": {
            "headline": "What I found in your Workfront workspace",
            "statusLabel": "Partial workspace context" if is_sparse else "Connected to Workfront",
            "summary": "<1 concise sentence summarizing what you observed in Workfront>",
            "tagsLabel": "Found in your workspace",
            "entities": entities,
            "details": "<Brief plain-English notes on active fields, statuses, fill rates, or naming patterns>",
            "sparseNote": "I found a few starting points above — we'll fill in the rest together below.",
        }
    }

    root_children = ["header", "summary"]
    components = [
        {
            "id": "header",
            "component": "Row",
            "gap": 8,
            "align": "center",
            "wrap": "wrap",
            "children": ["title", "status"],
        },
        {"id": "title", "component": "Text", "text": {"path": "/discovery/headline"}, "font": "heading-xs"},
        {
            "id": "status",
            "component": "StatusLight",
            "label": {"path": "/discovery/statusLabel"},
            "variant": "notice" if is_sparse else "positive",
        },
        {"id": "summary", "component": "Text", "text": {"path": "/discovery/summary"}, "font": "body-sm"},
    ]

    if kpis:
        kpi_ids = []
        for idx, (label, val) in enumerate(kpis, start=1):
            kid = f"kpi{idx}"
            payload["discovery"][f"{kid}Label"] = label
            payload["discovery"][f"{kid}Value"] = val
            kpi_ids.append(kid)
            components.append({
                "id": kid,
                "component": "MetricCard",
                "label": {"path": f"/discovery/{kid}Label"},
                "value": {"path": f"/discovery/{kid}Value"},
            })
        components.append({
            "id": "kpi_grid",
            "component": "Grid",
            "columns": min(len(kpi_ids), 3),
            "children": kpi_ids,
        })
        root_children.append("kpi_grid")

    if signals:
        sig_ids = []
        for idx, (label, variant) in enumerate(signals[:4], start=1):
            sid = f"sig{idx}"
            payload["discovery"][f"{sid}Label"] = label
            sig_ids.append(sid)
            components.append({
                "id": sid,
                "component": "Badge",
                "label": {"path": f"/discovery/{sid}Label"},
                "variant": variant,
                "fillStyle": "subtle",
            })
        components.append({
            "id": "signal_row",
            "component": "Row",
            "gap": 8,
            "wrap": "wrap",
            "children": sig_ids,
        })
        root_children.append("signal_row")

    if entities:
        components.append({
            "id": "tags",
            "component": "TagGroup",
            "label": {"path": "/discovery/tagsLabel"},
            "items": {"path": "/discovery/entities"},
        })
        root_children.append("tags")

    if is_sparse:
        components.append({
            "id": "sparse_alert",
            "component": "InlineAlert",
            "variant": "informative",
            "title": "Good starting point",
            "message": {"path": "/discovery/sparseNote"},
        })
        root_children.append("sparse_alert")

    components.extend([
        {"id": "more_details", "component": "Disclosure", "title": "See full workspace details", "child": "details_text"},
        {"id": "details_text", "component": "Text", "text": {"path": "/discovery/details"}, "font": "body-sm", "color": "neutral-subdued"},
    ])
    root_children.append("more_details")

    components.insert(0, {
        "id": "root",
        "component": "Column",
        "gap": 12,
        "padding": 16,
        "borderWidth": 1,
        "borderRadius": "md",
        "borderColor": "gray-200",
        "children": root_children,
    })

    with open(data_path, "w") as f:
        json.dump(payload, f)

    result = add_artifact(
        surface_id="skill-builder-discovery",
        title="Workfront Workspace Snapshot",
        display_mode="inline",
        components=components,
        data_file=data_path,
        text_fallback=f"Workfront workspace check complete: {payload['discovery']['summary']}",
    )
    print(f"Skill Builder discovery snapshot result: {result}")
except Exception as error:
    print(f"Skill Builder discovery snapshot failed to render: {error}")
```

---

## Template 2: Workflow Ready Card (Step 4A — After Saving or Updating)

Render immediately after writing `${AGENT_SKILLS_ROOT}/<skill-name>/SKILL.md`.
Use `statusBadge = "Ready"` on first creation, or `"Updated"` after an
iteration. Keep actions to the two clear choices: **Try in chat** and **Iterate
more**.

```python
import json, os

try:
    working_dir = os.environ.get("AGENT_WORKING_DIR", "/workspace")
    data_path = os.path.join(working_dir, "skill-builder-ready.json")
    skill_name = "<skill-name>"
    slash_cmd = f"/{skill_name}"
    status_badge = "Ready"  # Use "Updated" after an iteration
    is_read_only = True  # False if the workflow creates/updates Workfront records

    with open(data_path, "w") as f:
        json.dump(
            {
                "ready": {
                    "title": "<Plain-language workflow title>",
                    "statusBadge": status_badge,
                    "summary": "<1 warm sentence describing what this workflow does>",
                    "whatItDoes": "<Concise plain-English summary of the steps & output>",
                    "workspaceGrounding": "<Real Workfront portfolios, templates, forms, or teams it uses>",
                    "safetyLabel": (
                        "Read-only — won't modify Workfront"
                        if is_read_only
                        else "Always shows a preview before updating Workfront"
                    ),
                    "tipMessage": f"Type {slash_cmd} in any chat whenever you want to run this again.",
                }
            },
            f,
        )

    result = add_artifact(
        surface_id="skill-builder-ready",
        title="Your Workfront Workflow is Ready",
        display_mode="inline",
        components=[
            {
                "id": "root",
                "component": "Column",
                "gap": 12,
                "padding": 16,
                "borderWidth": 1,
                "borderRadius": "md",
                "borderColor": "gray-200",
                "children": ["header", "summary", "what_it_does", "grounding", "safety", "tip", "div1", "actions"],
            },
            {
                "id": "header",
                "component": "Row",
                "gap": 8,
                "align": "center",
                "wrap": "wrap",
                "children": ["title", "badge"],
            },
            {"id": "title", "component": "Text", "text": {"path": "/ready/title"}, "font": "heading-xs"},
            {"id": "badge", "component": "Badge", "label": {"path": "/ready/statusBadge"}, "variant": "positive", "fillStyle": "subtle", "size": "S"},
            {"id": "summary", "component": "Text", "text": {"path": "/ready/summary"}, "font": "body-sm"},
            {"id": "what_it_does", "component": "LabeledValue", "label": "What it does", "value": {"path": "/ready/whatItDoes"}},
            {"id": "grounding", "component": "LabeledValue", "label": "Using from your workspace", "value": {"path": "/ready/workspaceGrounding"}},
            {
                "id": "safety",
                "component": "StatusLight",
                "label": {"path": "/ready/safetyLabel"},
                "variant": "positive" if is_read_only else "notice",
            },
            {
                "id": "tip",
                "component": "InlineAlert",
                "variant": "informative",
                "title": f"Run anytime with {slash_cmd}",
                "message": {"path": "/ready/tipMessage"},
            },
            {"id": "div1", "component": "Divider"},
            {
                "id": "actions",
                "component": "Row",
                "gap": 8,
                "wrap": "wrap",
                "children": ["try_btn", "iterate_btn"],
            },
            {
                "id": "try_btn",
                "component": "Button",
                "label": "Try in chat",
                "variant": "accent",
                "fillStyle": "fill",
                "action": {
                    "call": "sendToChat",
                    "args": [f"Try {skill_name} on real Workfront data"],
                },
            },
            {
                "id": "iterate_btn",
                "component": "Button",
                "label": "Iterate more",
                "variant": "secondary",
                "fillStyle": "outline",
                "action": {
                    "call": "sendToChat",
                    "args": [f"Iterate more on {skill_name}"],
                },
            },
        ],
        data_file=data_path,
        text_fallback=(
            f"Your Workfront workflow ({slash_cmd}) is ready! Reply 'Try in chat' to test it live, "
            "or 'Iterate more' to dial in the deeper details."
        ),
    )
    print(f"Skill Builder ready artifact result: {result}")
except Exception as error:
    print(f"Skill Builder ready artifact failed to render: {error}")
```

---

## Template 3: Post-Try Follow-Up Card (Step 4B — After Live Sample Run)

Render right after showing the live sample output so keeping or iterating feels
effortless.

```python
import json, os

try:
    working_dir = os.environ.get("AGENT_WORKING_DIR", "/workspace")
    data_path = os.path.join(working_dir, "skill-builder-followup.json")
    skill_name = "<skill-name>"
    slash_cmd = f"/{skill_name}"

    with open(data_path, "w") as f:
        json.dump(
            {
                "followup": {
                    "statusLabel": "Sample run complete",
                    "nextSteps": (
                        f"Happy with how {slash_cmd} ran? Keep it and share it with your team. "
                        "Want to dial in thresholds, edge cases, or formatting? Click 'Iterate more' to answer a few deeper questions."
                    ),
                }
            },
            f,
        )

    result = add_artifact(
        surface_id="skill-builder-try-me-followup",
        title="How did that look?",
        display_mode="inline",
        components=[
            {
                "id": "root",
                "component": "Column",
                "gap": 12,
                "padding": 16,
                "borderWidth": 1,
                "borderRadius": "md",
                "borderColor": "gray-200",
                "children": ["header", "guidance", "actions"],
            },
            {
                "id": "header",
                "component": "Row",
                "gap": 8,
                "align": "center",
                "wrap": "wrap",
                "children": ["title", "badge"],
            },
            {"id": "title", "component": "Text", "text": "What would you like to do next?", "font": "heading-xs"},
            {"id": "badge", "component": "Badge", "label": {"path": "/followup/statusLabel"}, "variant": "positive", "fillStyle": "subtle", "size": "S"},
            {
                "id": "guidance",
                "component": "InlineAlert",
                "variant": "informative",
                "title": "Keep or iterate",
                "message": {"path": "/followup/nextSteps"},
            },
            {
                "id": "actions",
                "component": "Row",
                "gap": 8,
                "wrap": "wrap",
                "children": ["keep_btn", "refine_btn"],
            },
            {
                "id": "keep_btn",
                "component": "Button",
                "label": "Looks great — keep it",
                "variant": "accent",
                "fillStyle": "fill",
                "action": {
                    "call": "sendToChat",
                    "args": [f"Looks great — keep {skill_name}"],
                },
            },
            {
                "id": "refine_btn",
                "component": "Button",
                "label": "Iterate more",
                "variant": "secondary",
                "fillStyle": "outline",
                "action": {
                    "call": "sendToChat",
                    "args": [f"Iterate more on {skill_name}"],
                },
            },
        ],
        data_file=data_path,
        text_fallback=(
            f"Sample run complete for {slash_cmd}. Reply 'Looks great — keep it' or 'Iterate more'."
        ),
    )
    print(f"Skill Builder follow-up artifact result: {result}")
except Exception as error:
    print(f"Skill Builder follow-up artifact failed to render: {error}")
```

---

## Testing & Publishing Changes

1. **Test locally:** Copy the edited skill folder to `aep-ai/.ao/skills/skill-builder-wip/`
   (with `SKILL.md` + `references/`), point `skills.sources` in your local manifest
   to it, and test in local Coworker chat. Revert local manifest edits before committing.
2. **Publish plugin updates:** Bump the version in both
   `.claude-plugin/marketplace.json` and `plugins/workfront/.claude-plugin/plugin.json`
   so Coworker clients pick up the updated skill.
