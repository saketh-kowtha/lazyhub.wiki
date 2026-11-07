# First Run and Authentication

Connect lazyhub to your existing GitHub CLI session and choose a repository.

The GitHub CLI must be authenticated to read GitHub; complete its login flow first.

```bash
gh auth login
gh auth status
lazyhub
```

On an interactive first launch, the repository picker leads into Focus.
To rerun it or open a reference directly:

```bash
lazyhub --onboarding
lazyhub owner/repo#123
```

These entry points are available on `main`; check `lazyhub --help` for your installed release.
Completing onboarding saves a fallback repository in TOML; cancelling does not save the selection.
Running inside a checkout takes precedence over that saved fallback.

If gh is missing, normal startup prints installation instructions and exits with code 1.
If unauthenticated, interactive startup can run the GitHub CLI login flow; failed authentication exits with code 1.
MCP preflight never prompts or starts login: it prints one stderr line and exits non-zero if gh is missing or unauthenticated.
The day-one error mockup includes **Planned** screens; it is not a promise that each screen exists.

**See also:** [[Installation]], [[CLI and MCP]], [[Troubleshooting and FAQ]]

**Derived from:** [README.md](https://github.com/saketh-kowtha/lazyhub/blob/main/README.md), [docs/CONFIG_REFERENCE.md](https://github.com/saketh-kowtha/lazyhub/blob/main/docs/CONFIG_REFERENCE.md), [docs/CONTRACT.md](https://github.com/saketh-kowtha/lazyhub/blob/main/docs/CONTRACT.md), [docs/mockups/day-one-errors.md](https://github.com/saketh-kowtha/lazyhub/blob/main/docs/mockups/day-one-errors.md), [src/bootstrap.js](https://github.com/saketh-kowtha/lazyhub/blob/main/src/bootstrap.js)
