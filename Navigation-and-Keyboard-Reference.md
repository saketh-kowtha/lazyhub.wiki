# Navigation and Keyboard Reference

Find default keys by context and regenerate this compact table from the registry.

Bindings below are defaults on main; user TOML keymaps can change them.
Digits jump panes from list views only. Space is a leader; Space Space opens the palette.
The g prefix offers named pane jumps. Press ? in the current view for its full help.
See the [full keyboard reference](https://github.com/saketh-kowtha/lazyhub/blob/main/docs/keybindings.html) for the rest.

| Context / action | Default keys | Registry description |
|---|---|---|
| cursor.down | j / Down | Move the cursor down |
| cursor.up | k / Up | Move the cursor up |
| app.help | ? | Toggle contextual help |
| app.next-pane | Tab | Cycle panes forward |
| app.jump-pane | 1 / 2 / 3 / 4 / 5 / 6 / 7 / 8 / 9 | Jump to the Nth active pane (list views only) |
| command-palette.open | : / &lt;space&gt;&lt;space&gt; | Open the command palette |
| go.home | g h | Go to the Home (Focus) pane |
| go.prs | g p | Go to Pull Requests |
| go.issues | g i | Go to Issues |
| go.branches | g b | Go to Branches |
| go.actions | g a | Go to Actions |
| go.notifications | g n | Go to Notifications |
| pr.open-selected | Enter | Open PR detail |
| pr.diff | d | Open PR diff |
| pr.comments | v | Open the comments view |
| pr.approve | a | Approve selected PR |
| pr.merge | m | Merge selected PR |
| issue.open-selected | Enter | Open issue detail |
| issue.new | n | Create an issue |
| branch.checkout | Enter | Checkout selected branch |
| branch.delete | Ctrl+X | Delete selected branch |
| workflow.logs | Enter / l | Open workflow run logs |
| workflow.rerun | Ctrl+R | Re-run selected workflow run |
| notification.open | Enter | Open selected notification target |
| notification.mark-read | u | Mark selected notification as read |
| tab.next-section | ] | Next section |

**Planned:** the keymap design's manage jump and review-section/group shortcuts remain design work, not keys advertised here.

## How this table was generated

Read src/config/actions.js to confirm getAction resolves config.actions[id]. Parse src/config/defaultConfig.toml with Python 3.11+ tomllib. For the action IDs in the first column, emit keys joined with ` / ` and description verbatim, preserving this order. Escape Markdown pipe characters and HTML angle brackets. Do not load personal config. The throwaway generator is outside both repositories; these steps reproduce the table without it.

**See also:** [[Panes]], [[PR Review Workflow]], [[Configuration]]

**Derived from:** [src/config/actions.js](https://github.com/saketh-kowtha/lazyhub/blob/main/src/config/actions.js), [src/config/defaultConfig.toml](https://github.com/saketh-kowtha/lazyhub/blob/main/src/config/defaultConfig.toml), [docs/mockups/keymap-canonical.md](https://github.com/saketh-kowtha/lazyhub/blob/main/docs/mockups/keymap-canonical.md), [docs/keybindings.html](https://github.com/saketh-kowtha/lazyhub/blob/main/docs/keybindings.html)
