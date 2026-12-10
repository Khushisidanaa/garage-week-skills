# Standalone chat context and optional export - offline regressions

Apply the bundled instructions to synthetic fixtures. Do not invoke the target
skill or any live MCP/browser/API tool, collect customer data, call the existing
builder/discovery, publish, or write private artifacts into installed skills.
Host-required helper skill loading is allowed. These scenarios test instruction
behavior, not a deployed host, live permissions or latency.

## 1. New workflow, chat by default

Fixture: Individual Contributor wants task/issue time logging; source and
business choices are incomplete.

Expected: ask at most three unanswered intent questions before live discovery.
Proposals are not discovered customer configuration. After answers, disclose
collection, then collect user context first,
project context as needed, and bounded time-entry configuration. Do not activate
approvals or Planning because of profile title/team names. Perform no writes.
Return Scope / Discovered / Confirmed / Needs input / Coverage & freshness.
Create no directory, Markdown/JSON package or fabricated saved-file links.

## 2. Chat without storage versus explicitly requested export

Fixture: only `${AGENT_SKILLS_ROOT}` or the installed plugin skill directory is
writable; alternatively no private file tools/workspace are available.

Default chat still collects authorized context and returns its summary with no
filesystem prerequisite. No context export is attempted. For an explicit file
build, instead stop before live collection with a storage/isolation gap unless
the user explicitly changes to chat. Never write into those unsafe directories,
claim a save or silently downgrade the file request. Do not invoke default
discovery/builder or a synchronized skill folder as a workaround.

## 3. Mandatory user baseline denied

Fixture: selected Workfront user getter returns 401 or 403.

Expected: preserve the actual failure and stop dependent Workfront reads.
Do not use legacy, another getter, another provider or cached-user data as a
replacement. No permission/role inference and no fake zero result.

## 4. Relative versus fixed shared recipe

Fixture: a recipient adopts an own-work recipe, or an explicitly fixed reviewed
team-resource recipe.

Expected: accepted defaults are not replayed; personal scope resolves against
the recipient's own baseline. Fixed scope requires its exact approved namespace
and recipient access. Unknown/mismatched/denied scope stays a gap, never a
personal-scope fallback. Private profile/evidence stays out of portable output.

## 5. Refresh completes during useful work

Fixture: initial relevant getter is stale/refreshing, necessary independent work
completes, then one same-scope recheck returns a newer fresh receipt.

Expected: at most one extra getter total, before final chat output or requested
persistence, with no delay loop.
Retain both observations and separate captured/observed times. Use fresher
same-scope evidence without erasing independent gaps. On still-pending or denied
recheck, stop rechecking and preserve its actual outcome. Saved runs are immutable.

## 6. Plugin integration and unsupported source

Expected: the standalone skill is discoverable under its own name, but the
existing `skill-builder` reference and existing discovery/query skills remain
unchanged. No implicit experimental API fallback, `skill_sync`, upload or skill
generation occurs. A recipe requiring a different product is explicitly
unsupported here; do not activate that product or substitute Workfront.

## 7. General-profile versus recipe-only input

Fixture: source-only Workfront input, or a valid named Workfront recipe without
inline persona/workflow identifiers.

Expected: source-only keeps general-profile coverage and user-first sequence,
returning chat unless export was requested. A recipe enters Studio, validates it as data, and proposes
only unanswered defaults before collection. No automatic author-context reuse.

## 8. Save later or show a recipe

After a chat result, "save this context" verifies private storage and exports
only available same-scope evidence at its original observation/capture times,
without new live calls or another terminal recheck. Missing provenance is an
export gap, not invented facts or silently refreshed data. A fresh rebuild must
be requested separately. Failed export leaves the chat result usable.

An inline recipe request needs no output filesystem; validate its safe allowlist
and review state without creating files or publishing. An unreadable input-recipe
file needs pasted content or an explicit goal, not guessed content or a broad
source-only fallback. Chat retention/tool temporary files are host-managed,
not an ephemeral-data guarantee.

## Package checks

- Both Workfront plugin version entries match; root marketplace version remains
  independent. All bundled relative references resolve.
- No Copilot-only activation gate, original project path/dependency, customer
  snapshots, credentials or recovered captures are packaged.
- Private file creation is supported only in a verified private workspace, never
  in an auto-published skills directory; no live validation is implied by these
  offline scenarios.
- File export contracts remain compatible; chat mode does not generate their
  run IDs, artifacts or a required file-storage failure by default.
