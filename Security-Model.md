# Security Model

Read the published access model and use the private disclosure channel.

Use GitHub's private vulnerability reporting for this repository:

1. Open the repository's **Security** page.
2. Select **Advisories**.
3. Select **Report a vulnerability**.

Do not post exploit steps, credentials or private repository content in public issues.
Until the first stable gateway release, security fixes target the latest npm release and current main branch.

lazyhub inherits the access of your gh session and stores no credentials of its own.
Local config and cache files can contain private repository content and use private permissions.
For least privilege, limit the gh credential to the repositories and read permissions you need; writes then fail with GitHub permission errors.
Follow SECURITY.md for the full permission guidance rather than sharing credentials here.

AI features send nothing until invoked. Model- and agent-originated GitHub writes are disabled in review Alpha; human-initiated pane actions retain their gh access.
lazyhub has no telemetry. It does not claim to secure a fully compromised same-user operating system.
Current doctor coverage is advisory or ungoverned; it never reports managed_gateway or github_enforced in this Alpha.

The [security policy](https://github.com/saketh-kowtha/lazyhub/blob/main/SECURITY.md) is authoritative. The [threat model](https://github.com/saketh-kowtha/lazyhub/blob/main/docs/THREAT_MODEL.md) provides the detailed claims and exclusions.

**See also:** [[AI Review]], [[CLI and MCP]], [[Troubleshooting and FAQ]]

**Derived from:** [SECURITY.md](https://github.com/saketh-kowtha/lazyhub/blob/main/SECURITY.md)
