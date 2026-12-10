# garage-week-skills

Plugin marketplace containing the Workfront Skill Builder, Customer Context
Discovery, and a standalone chat-first context builder with optional private exports.

## Structure

```text
.claude-plugin/
  marketplace.json
plugins/
  workfront/
    .claude-plugin/
      plugin.json
    skills/
      skill-builder/
      discover-workfront-customer-context/
      build-context/
```

## Standalone Build Context

[`build-context`](plugins/workfront/skills/build-context/SKILL.md) is an
opt-in companion, not a replacement for the existing discovery flow.
`skill-builder` still calls `discover-workfront-customer-context`; its behavior
is unchanged.

Ask explicitly to use `build-context` for a selected Workfront workflow or
portable Workfront recipe, for example:

> Use build-context for Workfront dev, persona Individual Contributor, to
> prepare context for a skill that drafts my task/issue time entries from notes.

It asks unanswered business-intent questions before live discovery, collects
the mandatory user baseline first, then only necessary domain contexts and
bounded configuration reads. One eligible terminal getter recheck may reconcile
freshness without waiting or polling.

**Chat is the default:** return scoped Discovered facts, Confirmed choices,
Needs input and freshness/coverage limits in the current conversation. No private
filesystem or automatic Markdown/JSON package is required. Context can ground
the next skill-building step in this thread, but is not guaranteed permanent
memory or automatic integration with the existing builder.

**Save/export is opt-in**, for example: "Use build-context for Workfront dev and
save a private context snapshot." Only then create the existing guides/report,
private handoffs and safe recipe in verified private storage. Never write private
context into `${AGENT_SKILLS_ROOT}`, installed skills or an auto-published
location. If export storage is unavailable, report that failure rather than
claiming a save or silently changing the requested mode.

A later "save this context" can serialize available same-scope chat evidence at
its original observation times, without silently querying again. A recipe can
also be shown inline on explicit request. Review it before sharing; recipients
bind their own identity, tenant and access. Neither private chat context nor a
private folder is a sharing bundle. Host chat/tool logging, temporary files and
service caches have separate retention; chat mode promises no deletion.
Context building performs no workflow writes, publishing, installation or
execution of the selected automation.

The package is Workfront-only, with all local references bundled; it does not
require the original project, customer snapshots, source captures or the
experimental API query skill. Runtime reads still require an available
Workfront connector and any query/operation guidance its tools serve.
Other source-family recipes are rejected as unsupported.

See the [offline regression scenarios](plugins/workfront/skills/build-context/evals/scenarios/01-standalone-context.md).
