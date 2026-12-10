<p align="center">
  <a href="https://www.mural.co">
    <img src="assets/mural-logo.png" width="96" alt="Mural" />
  </a>
  <h1 align="center">Agent Toolkit</h1>
</p>

Connect AI agents to [Mural](https://www.mural.co).

---

## Features

- **Mural MCP server** — Edit your murals and create new content directly from your agent by connecting via one of the plugins below. Canonical server address in `mcp.json`.
- **Skills** — The plugins bundle skills (`skills/` for Cursor, `claude/skills/` for Claude) that teach your agent how to find the right mural, apply Mural templates, lay out boards the way Mural's own templates do, and recover from tool errors. They are the same guides the Mural MCP server serves.
- **Cursor plugin** — Available on the Cursor Marketplace.
- **Claude plugin** — lives in its own `claude/` folder, which holds everything the plugin ships. Not yet listed in the Claude directory.
- **Agent Plugin** — the root `plugin.json` follows the vendor-neutral [Agent Plugins](https://agent-plugins.org) standard.

---

## Install

### Cursor plugin

1. Open **Cursor Settings → Plugins**.
2. Search for **Mural**.
3. Click **Install**, then complete the Mural sign-in prompt in your browser.

Or run `/add-plugin mural` in chat.

---

## MCP config files

The same server is declared in two files, because clients expect different formats:

| File               | Read by                               | Transport `type`  |
| ------------------ | ------------------------------------- | ----------------- |
| `mcp.json`         | Cursor plugin, Agent Plugins standard | `streamable-http` |
| `claude/.mcp.json` | Claude plugin                         | `http`            |

Claude accepts only `http`, `sse`, or `ws` as a remote server `type`, and its plugin directory
allows only a fixed set of fields in this file, so `claude/.mcp.json` carries no `$schema` key.
If the server address changes, update both files.

---

## The `claude/` folder

The Claude plugin directory accepts only a fixed set of files in a plugin, so the Claude plugin
is kept apart from the rest of this repository:

| Path                                      | What it is                                      |
| ----------------------------------------- | ----------------------------------------------- |
| `claude/.claude-plugin/plugin.json`       | Plugin manifest                                 |
| `claude/.claude-plugin/icon.png`          | Listing icon, a copy of `assets/mural-logo.png` |
| `claude/.mcp.json`                        | Mural MCP server                                |
| `claude/skills/`                          | A copy of `skills/`                             |
| `claude/LICENSE.txt`, `claude/NOTICE.txt` | Copies of the root `LICENSE` and `NOTICE`       |

The copies are real files, not symlinks. When you change `skills/`, the logo, `LICENSE`, or
`NOTICE`, make the same change under `claude/`.

---

## Authentication

Mural MCP uses OAuth. There are no tokens or API keys to configure — on first connect your client opens a browser, you sign in with your Mural account, and the agent then acts on your behalf. Access is scoped to the murals your Mural user can already reach.

---

## Local development

To test the plugin before submitting:

#### Cursor

```bash
rsync -a --delete --exclude .git ./ ~/.cursor/plugins/local/mural/
```

Restart Cursor, then confirm the plugin appears under **Customize** and its tools resolve against the live server.

#### Claude Code

```bash
claude plugin validate claude
claude --plugin-dir claude
```

Run `/mcp`, authenticate the plugin's `Mural` server, then confirm its tools resolve against the live server.

---

## Troubleshooting

### The plugin installs but never asks you to authenticate

If the plugin loads and lists its MCP server, but no **Authenticate** link appears and nothing
connects, check whether you already have the same server URL configured as a personal MCP server
in `~/.cursor/mcp.json`.

### Claude Code doesn't show the plugin's server

If Mural is already connected to your Claude account as a connector, Claude Code hides the
plugin's copy of the same server and uses the connector, so you only see one set of Mural tools.
To test the plugin's own server, disconnect the Mural connector first.
