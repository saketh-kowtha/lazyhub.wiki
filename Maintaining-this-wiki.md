# Maintaining this wiki

Keep the wiki aligned with the authoritative repository documentation.

**Principle:** the repo docs are authoritative; the wiki summarises and links. If they disagree, fix the wiki page.
**How to update:** each page's Derived from line is its dependency map. When one of those files changes, pull the wiki clone, edit its summary, commit and push only with maintainer approval. Regenerate the keyboard table using the steps on [[Navigation and Keyboard Reference]].

## Release checklist

Run on every lazyhub release and after any docs change:

1. Pull the wiki clone and note the main commit being verified.
2. Resolve every wiki link to its flat Page-Name.md file, including the sidebar; check that no page is an orphan. Check each repository main-branch link with the command below.
3. Re-verify each page's commands, flags, config keys and bindings against src/config/defaultConfig.toml, src/config/actions.js, docs/CONTRACT.md, docs/CONFIG_REFERENCE.md and help output from a build of main.
4. Remove implemented items from **Planned** and delete obsolete plans.
5. Scan for credential prefixes, credential-related words, absolute home paths and personal email addresses; review and fix hits. The scan command below spells the patterns with escapes to avoid adding its own literal findings.
6. Re-read [[Security Model]] against current SECURITY.md.
7. Commit with a plain message; push only with maintainer approval.

```bash
git pull
git -C <checkout> log -1 --format=%H main
git -C <checkout> cat-file -e main:<path>
node <build-from-main>/lazyhub.js --help
rg -n 'ghp\x5f|github\x5fpat\x5f|to[k]en|\x2fUsers\x2f|\x40gmail' --glob '*.md' .
git add -- '*.md'
git commit -m "wiki: refresh documentation"
# Only after maintainer approval:
git push origin master
```

**Doc gaps:** when users need information absent from repo docs, propose an issue in the main repository rather than making the wiki the only source. File it when authorised.

**See also:** [[Home]], [[Navigation and Keyboard Reference]], [[Contributing]]

**Derived from:** [CONTRIBUTING.md](https://github.com/saketh-kowtha/lazyhub/blob/main/CONTRIBUTING.md), [AGENTS.md](https://github.com/saketh-kowtha/lazyhub/blob/main/AGENTS.md), [docs/CONTRACT.md](https://github.com/saketh-kowtha/lazyhub/blob/main/docs/CONTRACT.md), [docs/CONFIG_REFERENCE.md](https://github.com/saketh-kowtha/lazyhub/blob/main/docs/CONFIG_REFERENCE.md), [src/config/actions.js](https://github.com/saketh-kowtha/lazyhub/blob/main/src/config/actions.js), [src/config/defaultConfig.toml](https://github.com/saketh-kowtha/lazyhub/blob/main/src/config/defaultConfig.toml)
