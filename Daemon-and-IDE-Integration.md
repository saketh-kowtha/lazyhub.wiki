# Daemon and IDE Integration

Locate the optional helper process and the editor integration sources.

The TUI is one process; an optional detached helper starts lazily after the first frame in a trusted interactive session.
It serves typed reads from a cache. Read failures can fall back to direct gh with a visible notice.
This helper is not the **Planned** policy/approval service in the roadmap.

Disable helper autostart through the documented environment setting or configuration:

```toml
[agent]
auto_spawn_daemon = false
```

```bash
LAZYHUB_NO_DAEMON=1 lazyhub
lazyhub serve --status
```

The separate editor socket supports state and navigation. Replying to or resolving threads requires local opt-in through the IPC allow_writes setting, default false.
Neovim sources include floating-terminal, IPC, review and statusline modules, plus commands for opening lazyhub, the current branch's PR, blame lookup, diagnostics and state.
VS Code sources register Open, Open PR for current branch, review diagnostics, IPC state and blame-to-PR commands.
These source integrations are not a promise of marketplace distribution; consult the repository for their current setup.
**Planned:** Neovim's proposed picker and health modules are absent from the integration tree; broad editor expansion remains frozen pending demand.

**See also:** [[CLI and MCP]], [[Configuration]], [[Roadmap]]

**Derived from:** [docs/ARCHITECTURE.md](https://github.com/saketh-kowtha/lazyhub/blob/main/docs/ARCHITECTURE.md), [docs/NVIM_INTEGRATION_SPEC.md](https://github.com/saketh-kowtha/lazyhub/blob/main/docs/NVIM_INTEGRATION_SPEC.md), [docs/ROADMAP.md](https://github.com/saketh-kowtha/lazyhub/blob/main/docs/ROADMAP.md), [src/daemon/lifecycle.js](https://github.com/saketh-kowtha/lazyhub/blob/main/src/daemon/lifecycle.js), [integrations/nvim/lua/lazyhub/init.lua](https://github.com/saketh-kowtha/lazyhub/blob/main/integrations/nvim/lua/lazyhub/init.lua), [integrations/vscode/package.json](https://github.com/saketh-kowtha/lazyhub/blob/main/integrations/vscode/package.json), [integrations/vscode/src/extension.js](https://github.com/saketh-kowtha/lazyhub/blob/main/integrations/vscode/src/extension.js), [docs/CONFIG_REFERENCE.md](https://github.com/saketh-kowtha/lazyhub/blob/main/docs/CONFIG_REFERENCE.md)
