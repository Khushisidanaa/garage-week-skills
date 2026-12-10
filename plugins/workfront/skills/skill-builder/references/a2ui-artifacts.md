# A2UI Visual Artifacts & Interactive Buttons

Use this guide when rendering rich cards or interactive action buttons in
`skill-builder` (for example, automation summary cards, **Try Me** / **Tweak** /
**Share** / **Discard** buttons, or live sample previews).

## Prerequisites

- The host manifest (`cx-coworker.yaml`) already has `artifact_catalog.enabled: true`,
  so `add_artifact` / `update_artifact` and the `visual-artifacts` system skill are
  available automatically — no `SKILL.md` frontmatter changes are needed.
- Always provide a clear `text_fallback` so the experience still works cleanly in
  clients or channels that do not render A2UI surfaces.

## Two Ways to Render A2UI

1. **Dynamic rich layouts (tables, charts, cards, KPI summaries):**
   Load the system **`visual-artifacts`** skill (`coworker-core`), read the
   needed component schemas under
   `${AGENT_SANDBOX_ROOT}/resources/visual-artifacts/components/<Name>.json`, and
   call `add_artifact` / `update_artifact`.
2. **Deterministic inline cards & buttons (recommended for fixed action bars):**
   Do **not** load `visual-artifacts`. Call `add_artifact` directly inside
   `execute_code` (Python PTC) using the flat A2UI format below.

---

## Flat A2UI Contract (Python PTC)

- Pass a flat list of component records in `components=[...]` with a `"root"` node.
- Do **not** pass `catalog_id`, `props_file`, or legacy nested `type`/`props` objects.
- `add_artifact` has no inline `data` parameter: write any bound values to a JSON
  file under `os.environ.get("AGENT_WORKING_DIR", "/workspace")`, pass
  `data_file=<path>`, and reference fields via JSON Pointer (`{"path": "/key/subkey"}`).
- `add_artifact` can **return** `"Validation errors: ..."` without raising an
  exception — always `print(result)` and wrap the call in `try/except`.

---

## Button Component Schema

```json
{
  "id": "try_me_btn",
  "component": "Button",
  "label": "Try Me",
  "variant": "primary",
  "fillStyle": "fill",
  "action": {
    "call": "sendToChat",
    "args": ["Run Try Me on my weekly-project-health automation"]
  }
}
```

Supported `Button` properties:
- `id` *(required)*: unique string ID referenced by parent `children`.
- `component` *(required)*: `"Button"`.
- `label`: string or `{"path": "/..."}`.
- `variant`: `"accent"` | `"genai"` | `"negative"` | `"premium"` | `"primary"` | `"secondary"`.
- `fillStyle`: `"fill"` | `"outline"`.
- `isDisabled`: boolean or `{"path": "/..."}`.
- `icon`: optional catalog icon name.
- `action`: see Action Types below.

### Action Types

#### 1. Chat follow-up & built-in platform actions (no UI code changes needed)

Use `action: {"call": "<name>", "args": [...]}` with **positional `args`**:

| Action (`call`) | `args` | Behavior |
|---|---|---|
| `sendToChat` | `["<message>"]` | Submits `<message>` directly back into the active chat as the user's next turn. Best choice for **Try Me**, **Tweak**, **Discard**, or follow-up workflow buttons. |
| `copyToClipboard` | `["<text>"]` | Copies `<text>` to the clipboard. |
| `showToast` | `["<message>"]` | Shows a toast notification in the host UI. |
| `openUrl` | `["<url>"]` | Opens an allowlisted external URL. |

#### 2. Custom host/shell event actions (requires UI handler)

Use `action: {"event": {"name": "<event_name>", "context": {"key": {"path": "/..."}}}}`
only when triggering a custom shell navigation or host-handled event wired in
`coworker-ui-experience` (`ArtifactSurfaceRenderer.tsx`). Values in `context`
must be `{"path": "/..."}` bindings backed by `data_file`.

---

## Copy-Paste Template: Inline Action Bar with `sendToChat` Buttons

```python
import json, os

try:
    working_dir = os.environ.get("AGENT_WORKING_DIR", "/workspace")
    data_path = os.path.join(working_dir, "skill-builder-actions.json")
    with open(data_path, "w") as f:
        json.dump(
            {
                "skill": {
                    "name": "<skill-name>",
                    "summary": "<one-line plain-language summary>",
                }
            },
            f,
        )

    result = add_artifact(
        surface_id="skill-builder-next-steps",
        title="Automation Ready",
        display_mode="inline",
        components=[
            {"id": "root", "component": "Column", "children": ["summary", "actions"]},
            {"id": "summary", "component": "Text", "text": {"path": "/skill/summary"}},
            {
                "id": "actions",
                "component": "Row",
                "children": ["try_me", "tweak", "discard"],
            },
            {
                "id": "try_me",
                "component": "Button",
                "label": "Try Me",
                "variant": "accent",
                "action": {
                    "call": "sendToChat",
                    "args": ["Run Try Me on <skill-name>"],
                },
            },
            {
                "id": "tweak",
                "component": "Button",
                "label": "Tweak something",
                "variant": "secondary",
                "fillStyle": "outline",
                "action": {
                    "call": "sendToChat",
                    "args": ["I want to tweak <skill-name>"],
                },
            },
            {
                "id": "discard",
                "component": "Button",
                "label": "Discard",
                "variant": "negative",
                "fillStyle": "outline",
                "action": {
                    "call": "sendToChat",
                    "args": ["Discard <skill-name>"],
                },
            },
        ],
        data_file=data_path,
        text_fallback=(
            "Your automation is ready. Reply with 'Try Me', 'Tweak something', "
            "or 'Discard' to continue."
        ),
    )
    print(f"Skill Builder artifact result: {result}")
except Exception as error:
    print(f"Skill Builder artifact failed to render: {error}")
```

---

## Testing & Shipping Changes

1. **Test locally:** Copy the edited skill folder to `aep-ai/.ao/skills/skill-builder-wip/`
   (with `skill.md` + `references/`), point `skills.sources` in your local manifest
   to it, and test in local Coworker chat. Revert local manifest edits before committing.
2. **Publish plugin updates:** Bump the version in both
   `.claude-plugin/marketplace.json` and `plugins/workfront/.claude-plugin/plugin.json`
   so Coworker clients pick up the updated skill.
