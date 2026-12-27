# CLAUDE.md: Conference Manager

@AGENTS.md

## Claude Code specifics

- Claude Code also loads the host repository's root `CLAUDE.md`, and its
  guardrails apply here unchanged. Start sessions from the repository root,
  so that the host's `.claude/settings.json` permissions and `.mcp.json`
  (the `ade-knowledge` server) apply.
- [`.mcp.json.example`](.mcp.json.example) is what a child in its own
  repository commits. Copy it to `.mcp.json` at that repository's root and
  replace `<ADE_ROOT>` with the absolute path of your ADE clone. `.mcp.json`
  is personal: do not commit it.
