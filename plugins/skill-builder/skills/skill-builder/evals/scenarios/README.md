# Skill Builder + Customer Context Discovery Test Scenarios

Markdown regression scenarios for verifying `skill-builder` + `discover-workfront-customer-context` live against CX Coworker via **Coworker MCP**.

## Automated Test & Refinement Loop

1. **Connect Coworker MCP** (`coworker-prod` at `https://mcp.coworker.experience.adobe.io/mcp`, or `coworker-stage` at `https://mcp.coworker.experience-stage.adobe.io/mcp`) and sign in with Adobe ID (OAuth). Verify by listing your Adobe orgs.
2. **Upload updated skill zips** via Chrome DevTools Protocol (CDP):
   - Launch Chrome with `--remote-debugging-port=9333` and a dedicated `--user-data-dir`, sign in once to Experience Cloud.
   - Navigate to `https://experience.adobe.com/#/@<org>/coworker/customizations?scope=user&tab=skills` (or `experience-stage.adobe.com`).
   - Locate the `coworker-ui` iframe via `Page.getFrameTree`, create an isolated world (`Page.createIsolatedWorld`), click **Add skill**, set the zip on `input[type=file]` via `DOM.setFileInputFiles`, and click **Replace** if prompted.
   - Always start a **new** Coworker MCP thread after uploading so the new skill version is loaded.
3. **Run each scenario below** against Coworker MCP and score against its acceptance checklist. Inspect the full conversation in Coworker chat history if needed.

## Scenarios (Mapped to Top 10 Coworker Use Cases)

### Primary Deep Scenarios
- **[UC7 — Resource Planning & Task Assignment](uc07-resource-planning-task-assignment.md)** *(Primary regression scenario: demand vs. capacity, over-allocation, rebalancing levers, what-if planning, RM data check, full team/role/group membership)*
- **[UC10 — Define Project Health / Manage Timeline & Delivery](01-project-health.md)**
- **[UC7 + Budget — Allocate & Reallocate Funds / Resources](02-resource-budget-allocation.md)**
- **[UC2 — Triage & Route Intake Requests](03-intake-triage.md)**

### Full UC1–UC10 Regression Quick-Check Matrix
Use these starter prompts to sweep the remaining Top 10 Coworker use cases through `skill-builder` + `discover-workfront-customer-context` via Coworker MCP. Every run must pass the shared invariants: **scoped parallel discovery**, **`usageHeuristics`-ranked custom fields**, **<= 3 grounded questions in 1 turn**, **zero PII/GUID/financial leaks**, and **read-only Try-It-Out**.

| UC | Name | Starter Prompt for Skill Builder | Key Discovery Areas & Must-Verify Grounding |
|---|---|---|---|
| **UC1** | Capture Work Requests | *"Build a skill to capture new work requests from a brief into the right Workfront request queue and custom form."* | Public queues (`queueDef_isPublic`), Issue custom forms/fields ranked by `usageHeuristics`, required vs. optional fields, no hallucinated form fields. |
| **UC2** | Triage & Route Requests | See [03-intake-triage.md](03-intake-triage.md) | Queues, issue statuses, priority/category custom fields, team/role routing. |
| **UC3** | Build a Project Plan | *"Build a skill to turn a campaign brief into a Workfront project plan using our standard portfolio/program hierarchy and templates."* | `portfolio` → `program` → `project` naming, `template`/`templateTask` families, active project statuses. |
| **UC4** | Campaign Planning | *"Build a skill to plan quarterly marketing campaigns across our programs with our standard milestones and custom fields."* | Portfolio/program hierarchy, campaign templates, active custom fields on Program/Project. |
| **UC5** | Strategic Planning | *"Build a skill to evaluate and prioritize proposed initiatives before converting them into funded projects."* | Portfolio/program scoring custom fields (`usageHeuristics`), governance/approval patterns, financial redaction. |
| **UC6** | Content Review & Approval | *"Build a skill to track content review and multi-stage approval bottlenecks and nudge pending reviewers."* | `approval` / `awaitingApproval` patterns, roles/teams, task/document statuses, PII redaction. |
| **UC7** | Resource Planning & Task Assignment | See [uc07-resource-planning-task-assignment.md](uc07-resource-planning-task-assignment.md) | **Primary.** Full team/role/group membership (not home only), RM data availability, rebalancing levers + confirmation gate. |
| **UC8** | Visualize Operational Metrics | *"Build a skill to generate an executive operational metrics summary following our reporting conventions and KPIs."* | Active project/issue statuses, actively-used custom KPI fields (`usageHeuristics` + coverage fallbacks). |
| **UC9** | Create a Project Template | *"Build a skill to standardize and draft reusable Workfront project templates from our recurring work."* | Existing `template`/`templateTask` conventions, role placeholders (no named people), naming conventions. |
| **UC10** | Manage Timeline & Delivery | See [01-project-health.md](01-project-health.md) | Project/task statuses, schedule/health custom fields (`usageHeuristics`), risk thresholds. |
