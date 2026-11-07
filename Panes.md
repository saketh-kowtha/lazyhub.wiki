# Panes

Choose a pane for the GitHub work you want to inspect.

## Focus
The default starting pane is a TOML dashboard: review-requested PRs, your open PRs and assigned issues.
## Pull Requests
Browse and filter PRs, then open details, diffs, comments and checks.
## Issues
Browse issues and their conversations; the pane also offers human-initiated triage actions.
## Branches
Inspect branches and use the available checkout and management actions.
## Actions
Inspect workflow runs and open their logs.
## Notifications / Inbox
Open notification targets and mark notifications read.
## Custom panes
The default TOML demonstrates a custom dashboard through top-level tabs array entries, with id, label, order, key and panes fields.
Each dashboard pane has a kind, filter, title and limit. The schema validates these declarations; filters become gh arguments.
The README also documents TOML custom panes. Consult the shipped defaults and schema before adding one; this is configuration, not an arbitrary plugin system.
**Planned:** the account-wide grouped review queue is a separate design; the current Focus dashboard is not that queue.

**See also:** [[Navigation and Keyboard Reference]], [[Configuration]], [[PR Review Workflow]]

**Derived from:** [README.md](https://github.com/saketh-kowtha/lazyhub/blob/main/README.md), [src/config/defaultConfig.toml](https://github.com/saketh-kowtha/lazyhub/blob/main/src/config/defaultConfig.toml), [src/config/schema.js](https://github.com/saketh-kowtha/lazyhub/blob/main/src/config/schema.js), [docs/mockups/review-queue-account-wide.md](https://github.com/saketh-kowtha/lazyhub/blob/main/docs/mockups/review-queue-account-wide.md), [src/features/tabs/filter-to-gh.js](https://github.com/saketh-kowtha/lazyhub/blob/main/src/features/tabs/filter-to-gh.js)
