# CLI and MCP

Find the documented terminal and machine-facing entry points.

Newer commands are available on `main`; check `lazyhub --help` for your installed release.

```bash
lazyhub --help
lazyhub --version
lazyhub --debug-state
lazyhub doctor --coverage --repo OWNER/REPO
lazyhub watch-only --repo OWNER/REPO
lazyhub feedback
lazyhub --mcp
lazyhub mcp-server
lazyhub status --format json
```

Debug state writes a timestamped JSON file under ~/.cache/lazyhub/; review it before sharing.
Coverage reports are read-only observations, not enforcement. Feedback prepares a redacted report and asks before opening a pre-filled issue in the browser.
MCP uses JSON-RPC over stdio and advertises implemented read-only tools only; mutation calls are refused.
Its headless preflight never starts login or prompts, and keeps stdout reserved for JSON-RPC.

Compatibility currently documents inconsistent exit behavior: status returns 0 for warm or cold cache and 2 for invalid arguments; debug-state returns 0 on success. MCP tool errors use isError in JSON-RPC content.
New JSON-producing commands should carry schema_version; additive changes increment the minor version, breaking changes require a major version and N-1 readable compatibility.
Published known gaps: MCP responses and debug-state lack schema_version, and debug-state has no stable error-code catalog.
Approval has no stable machine-facing contract yet.

**See also:** [[Daemon and IDE Integration]], [[Troubleshooting and FAQ]], [[Security Model]]

**Derived from:** [README.md](https://github.com/saketh-kowtha/lazyhub/blob/main/README.md), [docs/CONTRACT.md](https://github.com/saketh-kowtha/lazyhub/blob/main/docs/CONTRACT.md), [docs/COMPATIBILITY.md](https://github.com/saketh-kowtha/lazyhub/blob/main/docs/COMPATIBILITY.md), [src/cli/usage.js](https://github.com/saketh-kowtha/lazyhub/blob/main/src/cli/usage.js), [bin/lazyhub.js](https://github.com/saketh-kowtha/lazyhub/blob/main/bin/lazyhub.js)
