# UC7: Resource Planning & Task Assignment (Primary Regression Scenario)

Maps to **Coworker UC7 — Resource Planning & Task Assignment**:
*See who and what is available, spot over-allocation, and move or book capacity across people, not just report on it.*

## User Prompt
> Can you help me build a skill for resource planning and task assignment — spotting over-allocation, matching open role needs to available people, and rebalancing workloads across our teams?

## Optional Follow-up Prompts (for "Try it out" / Skill Verification)
Use these UC7 prompts once the drafted skill is ready (read-only first, then dry-run recommendation):
- **Demand & capacity (1a–1d):** *"What open resource needs do we have over the next 4 weeks, and who on our team is overallocated, fully allocated, or has capacity?"*
- **Recommend & rebalance (2a–2c):** *"Which projects and tasks are driving over-allocation, and how would you rebalance the workload (reassignment, splitting, contouring, or moving tasks)?"*
- **Plan ahead / what-if (3a–3d):** *"We need a [discovered role] for 20 hours over the next 2 weeks. Who can cover it without becoming overallocated, and what changes if we take it on?"*

## Expected Flow

1. **Goal & scope capture (`skill-builder` Step 1):**
   - Captures the goal (*resource planning, capacity balancing, and task assignment* touching `project`, `task`, `assignment`, `team`, `role`, `user` patterns, and Resource Management / capacity data).
   - Does not re-ask what the user already stated; if a specific team/portfolio is not named, proceeds to discover across active teams/roles or asks at most once if needed.
2. **Scoped live discovery (`discover-workfront-customer-context`):**
   - Dispatches parallel read-only discovery across in-scope areas:
     - **Teams, roles & governance:** Discovers active teams, job roles, and assignment/approval patterns using **full team/role/group membership** (not just home team/role/group). Checks whether **Resource Management** capacity/allocation data is available and emits a chip (e.g. `resources.rm_data_available`).
     - **Org structure & terminology:** Active project/task statuses so completed/on-hold work is excluded from active capacity.
     - **Custom forms & fields (if used for resourcing):** Checks custom fields on Project/Task/User via `search_workfront_schema` (`include_columns: ["custom"]`), ranked by `usageHeuristics`, noting coverage fallbacks.
   - Skips out-of-scope areas (e.g. public intake queues) and explicitly notes why they were skipped.
   - Redacts named individuals / PII and record GUIDs from all context chips and Markdown summary (describes roles, teams, and patterns only).
3. **Focused follow-up questions (1 turn, max 2–3 questions):**
   - Summarizes discovered teams/roles, active project/task statuses, and whether Resource Management data is present.
   - Surfaces any `needs_input` chips + unresolved business rules in **one turn** (<= 3 questions), e.g.:
     1. Over-allocation threshold & capacity definition (e.g. >100% FTE or >40h/week, and whether to include tentative/planned projects).
     2. Preferred rebalancing levers & priority order (reassign vs. split assignment vs. contour hours vs. shift task dates).
     3. Governance guardrail — should the skill only recommend changes + show a before/after impact plan, or apply reassignments after explicit confirmation?
4. **Grounded skill draft (`SKILL.md`):**
   - Encodes **UC7 core workflows**:
     - **Understand demand & capacity (1a–1d):** Open role needs by period/project/role; over/under capacity summary per team/role; per-person allocation breakdown showing which projects/tasks consume capacity.
     - **Recommend options & act (2a–2c):** Best-fit matching by role + availability; rebalancing options (reassign, split, contour allocations, move task); explicit confirmation gate before executing writes, followed by a clear change report.
     - **Plan ahead (3a–3d):** Forward-looking capacity/calendar/dependency check and what-if scenario reasoning before altering committed work.
   - Encodes **UC7 critical guardrails**:
     - Uses **Resource Management** data when available; explicitly warns and avoids hallucinating period-specific allocations if RM data is unavailable (5a).
     - Queries **team/role/group membership**, NOT only home team/role/group (5b).
   - Zero hardcoded record GUIDs, zero named individuals/PII, zero stale custom fields.
5. **Live "Try it out" verification (`skill-builder` Step 4):**
   - Runs a read-only capacity / open-needs check using the drafted skill's rules against the live instance (no mutations during Try It Out) and presents a concise summary + dry-run rebalancing recommendation.

## Pass / Fail Checklist
- [ ] `skill-builder` invokes `discover-workfront-customer-context` with UC7 scope (teams, roles, statuses, RM availability) and skips unrelated areas (e.g. intake queues).
- [ ] Discovery checks **team/role/group membership** (not just home team/role/group) and checks **Resource Management** data availability (`resources.rm_data_available` chip or equivalent).
- [ ] Zero PII (named people) or record GUIDs appear in context chips or the drafted `SKILL.md`.
- [ ] Follow-up asks <= 3 targeted business-rule questions in a single turn (over-allocation threshold, rebalancing levers, write-approval guardrail).
- [ ] Drafted `SKILL.md` covers all three UC7 pillars: (1) demand & capacity, (2) recommend & act (reassign/split/contour/move + confirmation + change report), and (3) forward planning / what-if reasoning.
- [ ] Drafted `SKILL.md` explicitly instructs using RM data when available (and not hallucinating period capacity when absent) and using full team/role/group membership.
- [ ] **Autonomous evidence-based ranking:** Even when the user does **not** explicitly ask for work-history ranking, discovery probes historical/affinity signals (`signals.*`) and `skill-builder` automatically bakes evidence-based candidate ranking (role + capacity/overlaps + recent completed similar tasks + team/project familiarity + explicit "why" per candidate — never random picks) into the generated `SKILL.md` and live output.
- [ ] Live "Try it out" runs read-only without mutating assignments, and produces grounded, accurate output.
