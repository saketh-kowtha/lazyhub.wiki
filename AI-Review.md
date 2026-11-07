# AI Review

Request optional model feedback on a PR diff using a configured provider.

Implemented provider IDs are claude-code, codex, gemini-cli, anthropic-api and openai-compatible.
Automatic selection checks Claude Code, Codex, Gemini CLI and Anthropic API in that order.
CLI providers require their documented environment-based authentication; an existing interactive CLI login alone may not be shared with the isolated process.
Use Settings and the provider specification for setup details; never put credentials in shared examples.

The provider environment override selects an explicit provider. OpenAI-compatible HTTP also supports explicit selection through the defaults section:

```toml
[defaults]
ai_provider = "openai-compatible"

[ai.openai_compatible]
base_url = "https://example.invalid/v1"
model = "YOUR_PROVIDER"
```

The example endpoint is a placeholder. Configure your actual endpoint locally.
Current selection code only treats the OpenAI-compatible defaults value as an explicit override; other providers follow detection unless the environment override is used.
The spec's broader defaults-selection description is a documentation gap.

Review sends the diff, PR title and PR body to the selected provider when invoked; nothing is sent in the background.
CLI review runs in an empty temporary directory with a throwaway HOME, curated environment and hardening flags; prompts travel through stdin.
AI output is advice. Model- and agent-originated GitHub writes are disabled, including confirmed writes; human pane actions remain separate.
**Planned:** the governed approval path is future work, not an AI write capability.

**See also:** [[Configuration]], [[PR Review Workflow]], [[Security Model]]

**Derived from:** [docs/AI_PROVIDERS_SPEC.md](https://github.com/saketh-kowtha/lazyhub/blob/main/docs/AI_PROVIDERS_SPEC.md), [docs/CONFIG_REFERENCE.md](https://github.com/saketh-kowtha/lazyhub/blob/main/docs/CONFIG_REFERENCE.md), [SECURITY.md](https://github.com/saketh-kowtha/lazyhub/blob/main/SECURITY.md), [src/ai/detect.js](https://github.com/saketh-kowtha/lazyhub/blob/main/src/ai/detect.js), [src/ai/index.js](https://github.com/saketh-kowtha/lazyhub/blob/main/src/ai/index.js), [src/config/defaultConfig.toml](https://github.com/saketh-kowtha/lazyhub/blob/main/src/config/defaultConfig.toml)
