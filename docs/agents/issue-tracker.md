# GitHub Issues

Track issues and specs in `Sanghvimanav/strategy-game` using `gh`.
Before the first issue creation each session, verify the target with
`gh repo view --json nameWithOwner`. If it differs, confirm with the user.

**PRs as a request surface: no.**

## Working with issues

- Publish with `gh issue create --title "..." --body-file -` using stdin.
- Fetch with `gh issue view <n> --json number,title,body,labels,comments`.
- List with `gh issue list --state open` and filter with `--label` as needed.
- Update labels with `gh issue edit <n> --add-label "..."` or `--remove-label`.
- Explain the resolution with `gh issue comment <n> --body "..."` before `gh issue close <n>`.

## Relationships

Use `gh issue create --parent <parent>` for sub-issues and
`gh issue edit <child> --add-blocked-by <blocker>` for dependencies.
If unavailable, put `Part of #<parent>` and `Blocked by: #<n>` at the
top of the child body. Work can start once all blockers are closed.

## Wayfinding

Use one `wayfinder:map` issue per effort. Link child issues as sub-issues
or list them in the map. Label each `wayfinder:<type>` using research,
prototype, grilling, or task. In map order, take the first open, unassigned,
unblocked child. Claim it with `gh issue edit <n> --add-assignee @me`.
Comment with the answer, close the child, then add a summary and link
under `## Decisions so far` in the map.
