# PR Review Workflow

Inspect a pull request before choosing a human-initiated review action.

1. Open Pull Requests and select a PR with Enter.
2. Read its detail and checks; open the diff with d.
3. Open the comments view with v and inspect review threads.
4. Use a to prepare a GitHub approval, or m to choose a merge method.

Approval opens a comment form and then an explicit approval confirmation, defaulting to No.
Merge method selection opens a separate confirmation, also defaulting to No.
Admin bypass additionally requires typing the PR number; the prompt names the bypass.
Cancel the dialog if the action is not intended. These actions use your gh permissions.
Comment composition has an explicit submit action; do not assume every write has an additional Yes/No prompt.

These existing GitHub actions are separate from the read-only observation reports.
**Planned:** the account-wide review queue mockup is not implemented as that design.
**Planned:** optional Lazyhub approval records and the App-pinned approval check have no current command or screen; they do not enforce today's reviews.

**See also:** [[Navigation and Keyboard Reference]], [[Security Model]], [[Roadmap]]

**Derived from:** [README.md](https://github.com/saketh-kowtha/lazyhub/blob/main/README.md), [src/features/prs/detail.jsx](https://github.com/saketh-kowtha/lazyhub/blob/main/src/features/prs/detail.jsx), [src/components/dialogs/ReviewDialog.jsx](https://github.com/saketh-kowtha/lazyhub/blob/main/src/components/dialogs/ReviewDialog.jsx), [src/components/dialogs/ConfirmDialog.jsx](https://github.com/saketh-kowtha/lazyhub/blob/main/src/components/dialogs/ConfirmDialog.jsx), [docs/mockups/review-queue-account-wide.md](https://github.com/saketh-kowtha/lazyhub/blob/main/docs/mockups/review-queue-account-wide.md), [docs/ROADMAP.md](https://github.com/saketh-kowtha/lazyhub/blob/main/docs/ROADMAP.md)
