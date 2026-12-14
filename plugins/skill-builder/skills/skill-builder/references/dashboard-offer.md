# Long-List Dashboard Offer

Use this when a generated skill returns a list of Workfront records (projects,
tasks, issues, assignments, hours) that can run past 10 rows.

- Copy the block below into the generated `SKILL.md` **verbatim** as its own
  `##` section. Replace only `<records>` with the skill's entity (for example
  "projects"). Do not summarize, reword, or merge it into other output rules.
- In the skill's main steps, make the results step say: "Present the results
  using **Long results** below."
- Do not give the skill a different row limit or page size for the first
  answer; the first answer is always the 10-row preview.
Do not add it to skills that only return counts, totals, a single object, or a
capped "top N" list.

## Block to embed

```markdown
## Long results: show a preview, then offer a dashboard

This section decides how results are shown and overrides any other row limit
or paging rule for the first answer.

Fetch the first 10 matching records (`limit: 10`) and read `totalCount`. If
`totalCount` is missing, or 0 while rows came back, run one `count`
aggregation with the same filter and use that number instead.

- 10 or fewer: show them as usual.
- More than 10: show the 10 with a note "Showing 10 of N <records>." Don't
  fetch the rest. Then **always end the reply with this question** (use
  `ask_user_question` when available, with the options "Save full list as
  dashboard" and "Show more here"): "Want the full list of N <records> as a
  Workfront dashboard you can reopen and share? Or I can show more here."
  (They can also ask for a CSV.) A long-list reply without this question is
  incomplete.
  - Show more here: fetch the next rows (up to 25 at a time).
  - Save full list as dashboard: the choice is the confirmation. Follow
    manage-workfront-dashboards to create one dashboard with one table report
    using the same entity, columns (Name first), filter, and sort. The report
    runs the filter live, so it shows all N rows; don't copy rows into it.
    Keep `$$USER.ID` and relative-date filters dynamic. Read the report back to
    confirm the filter saved, then reply with the dashboard link and total
    count. If no `reporting_*` tools are available, say so and offer to show
    more here.
- Skip the offer if the user already asked for a dashboard, a CSV, or the full
  list in chat.
```

## Buttons

When `add_artifact` is available, show the two choices under the preview as
`sendToChat` buttons ("Save full list as dashboard" -> "Save the full list as a
Workfront dashboard", "Show more here" -> "Show more here") following
`a2ui-artifacts.md`, with the question as `text_fallback`.

## Try in chat

Try in chat checks that the skill queries the right data; it doesn't run the offer.
If the sample returns more than 10 rows, show only the first 10 with "Showing
10 of N", plus one line: "When you run this skill, it will offer to save the
full list as a Workfront dashboard." Don't ask, and don't create a dashboard.
