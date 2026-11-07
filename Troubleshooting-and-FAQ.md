# Troubleshooting and FAQ

Collect local diagnostics and resolve common setup or display problems.

## What should I collect?

```bash
gh auth status
lazyhub --debug-state
lazyhub doctor --coverage
lazyhub feedback --print
```

Debug state writes under ~/.cache/lazyhub/. Review every report before sharing it, even when redaction is applied.
Doctor reports coverage evidence and gaps; it does not fix or enforce anything. Feedback prepares redacted diagnostics.

## Garbled terminal after a crash?
The crash handler attempts terminal restoration. If needed, run the standard shell reset utility after exiting lazyhub; this is not a lazyhub subcommand.

```bash
reset
```

## Colours or terminal size?
A non-empty NO_COLOR disables colours; TOML ui.no_color does the same. COLORTERM/TERM determine colour depth, with FORCE_COLOR honoured.
The responsive layout requires at least 40 columns and 10 rows. Below that it shows a size warning; grow the terminal to restore the frame.

## Rate limits?
The executor bounds gh concurrency and reports rate-limit errors. It spawns once per call without automatic retries; the degraded banner offers retry.
Cached data may remain visible while reads fail. Watch-only reports mark incomplete or rate-limited observation as gaps, not coverage.

## GitHub Enterprise Server?
Use your existing gh login for that host. GH_HOST is inherited by gh and an explicit value wins over automatic host selection.

```bash
gh auth login --hostname example.invalid
GH_HOST=example.invalid lazyhub --repo OWNER/REPO
```

Replace the placeholder host. A saved fallback repository from another host is ignored.

**See also:** [[First Run and Authentication]], [[Configuration]], [[CLI and MCP]]

**Derived from:** [README.md](https://github.com/saketh-kowtha/lazyhub/blob/main/README.md), [docs/CONTRACT.md](https://github.com/saketh-kowtha/lazyhub/blob/main/docs/CONTRACT.md), [docs/CONFIG_REFERENCE.md](https://github.com/saketh-kowtha/lazyhub/blob/main/docs/CONFIG_REFERENCE.md), [docs/mockups/responsive-layout.md](https://github.com/saketh-kowtha/lazyhub/blob/main/docs/mockups/responsive-layout.md), [src/crash.js](https://github.com/saketh-kowtha/lazyhub/blob/main/src/crash.js), [src/cli/usage.js](https://github.com/saketh-kowtha/lazyhub/blob/main/src/cli/usage.js), [src/bootstrap.js](https://github.com/saketh-kowtha/lazyhub/blob/main/src/bootstrap.js), [src/executor/core.js](https://github.com/saketh-kowtha/lazyhub/blob/main/src/executor/core.js), [src/executor/classify.js](https://github.com/saketh-kowtha/lazyhub/blob/main/src/executor/classify.js), [SECURITY.md](https://github.com/saketh-kowtha/lazyhub/blob/main/SECURITY.md)
