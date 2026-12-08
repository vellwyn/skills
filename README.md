# Vellwyn agent skill

[Vellwyn](https://vellwyn.com) is a self-hostable, local-first note app with blocks, databases and a canvas.

The `vellwyn` skill teaches AI agents (Claude Code, Codex, Cursor, Gemini CLI, OpenCode and others that read
`SKILL.md` skills) how to work with your Vellwyn workspaces: search, read, create and update pages and database rows
through the `vellwyn` command-line tool.

## Install

Pick one.

- With the Vellwyn CLI: `npx -y @vellwyn/cli skill install` (or `vellwyn skill install` if the CLI is installed).
- With the third-party installer: `npx skills add vellwyn/skills`.
- By hand: copy the `vellwyn/` folder of this repository into `~/.agents/skills/` (Codex, Cursor, Gemini CLI,
  OpenCode), or into the personal skills folder of Claude Code (the `skills` folder inside the `.claude` folder of
  your home directory).

## One-time login

Create a token in Vellwyn under Settings > API tokens, then run:

```sh
vellwyn auth login --token-stdin
```

and paste the token when asked. Never paste a token into an agent chat.

## MCP

If your agent is also connected to Vellwyn's MCP server, the skill prefers the MCP tools over the command line.

## License

The skill in this repository is MIT licensed (see `LICENSE`). The Vellwyn app and server are under the Vellwyn
Software License; they are not open source.
