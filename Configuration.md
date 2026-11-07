# Configuration

Adjust lazyhub through its TOML configuration file.

The runtime configuration lives at ~/.config/lazyhub/lazyhub.toml; omitted keys keep shipped defaults.

```toml
[theme]
name = "lazyhub-dark" # Also lazyhub-light or lazyhub-high-contrast

[ui]
no_color = true # Keep bold/inverse, drop colours
show_hints = true # Show footer key hints
icons = "auto" # auto, unicode or ascii

[defaults]
repo = "OWNER/REPO" # Fallback when no repository is detected
```

The [state] table is owned by lazyhub and can be rewritten when state is saved.
Keep personal settings in their documented sections.

| Environment | Effect |
|---|---|
| LAZYHUB_GH_CONCURRENCY | Positive integer; default 4 concurrent gh children, FIFO queue |
| NO_COLOR | Non-empty disables colours |
| COLORTERM / TERM | Determine truecolour, 256-colour or 16-colour depth |
| FORCE_COLOR | Colour override is honoured, as is the no-colour CLI flag |

See the [full configuration reference](https://github.com/saketh-kowtha/lazyhub/blob/main/docs/CONFIG_REFERENCE.md) for supported keys.
It is rendered by generateConfigReferenceMarkdown() in src/config/docs.js from loaded TOML metadata; the wiki does not duplicate it.

**See also:** [[Panes]], [[AI Review]], [[Troubleshooting and FAQ]]

**Derived from:** [docs/CONFIG_REFERENCE.md](https://github.com/saketh-kowtha/lazyhub/blob/main/docs/CONFIG_REFERENCE.md), [src/config/defaultConfig.toml](https://github.com/saketh-kowtha/lazyhub/blob/main/src/config/defaultConfig.toml), [src/config/schema.js](https://github.com/saketh-kowtha/lazyhub/blob/main/src/config/schema.js), [src/config/docs.js](https://github.com/saketh-kowtha/lazyhub/blob/main/src/config/docs.js), [docs/config.html](https://github.com/saketh-kowtha/lazyhub/blob/main/docs/config.html)
