# Issue tracker

Track issues and specs in GitHub Issues for `RafyTime/faltamar-portfolio`. Use `gh` from this checkout.

## Issues

- Publish a spec or ticket with `gh issue create --title "..." --body-file <file>`.
- Fetch a ticket with `gh issue view <number> --comments`.
- List issues with `gh issue list`. Use `--label` and `--state` to filter the list.
- Comment with `gh issue comment <number> --body-file <file>`.
- Apply or remove triage labels with `gh issue edit <number> --add-label <label>` or `--remove-label <label>`.
- Resolve a ticket with `gh issue close <number> --reason completed`.

## Wayfinder

- Create the map as an issue with the `wayfinder:map` label.
- Create a child ticket with `gh issue create --parent <map-number>` and its `wayfinder:<type>` label. Types are `research`, `prototype`, `grilling`, and `task`.
- Record blockers with `gh issue edit <child-number> --add-blocked-by <blocker-number>`. A ticket is unblocked when all its blockers are closed.
- Choose the first open, unblocked, unassigned child in map order. Claim it with `gh issue edit <number> --add-assignee @me` before starting work.
- To resolve a ticket, comment with the answer, close the issue, and add a summary and issue link to the map's Decisions so far section.

**PRs as a request surface: no.**

## Migrated work

Resume the player website exploration in [the GitHub planning map](https://github.com/RafyTime/faltamar-portfolio/issues/1). The discovery notes, questionnaire, and research are under `docs/.work/player-website/`.
