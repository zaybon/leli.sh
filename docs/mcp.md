# Connect Leli to your AI tools (MCP)

Leli has an MCP server built in. Connected to an AI tool, it lets the AI list, add and change your saved hosts, write
host notes, change tmux, Tailscale and look settings, and manage snippets and saved web links. Changes appear in Leli at once.

**What it can't do:** connect to servers, run snippets, send commands or keystrokes, or change anything in `~/.ssh`
(config, keys, known_hosts). Settings that would run commands on your Mac or forward credentials (proxy command, extra
ssh options, agent and X11 forwarding) can only be switched off through MCP; switching them on is up to you, in Leli.

Every tool below starts the same program. It's a local (stdio) server with no arguments and no environment variables:

```
/Applications/Leli.app/Contents/MacOS/leli-mcp
```

Use the name `leli` for it. If you keep Leli somewhere other than `/Applications`, change the path to match.
**Settings › Claude** in Leli shows the exact path of your copy.

- [Claude Code](#claude-code)
- [Claude Desktop](#claude-desktop)
- [OpenAI Codex](#openai-codex)
- [OpenCode](#opencode)
- [Gemini CLI](#gemini-cli)
- [VS Code (GitHub Copilot)](#vs-code-github-copilot)
- [Cursor](#cursor)
- [Windsurf](#windsurf)
- [Zed](#zed)
- [LM Studio](#lm-studio)
- [Any other MCP client](#any-other-mcp-client)
- [Check that it works](#check-that-it-works)

## Claude Code

```sh
claude mcp add --scope user leli -- /Applications/Leli.app/Contents/MacOS/leli-mcp
```

`--scope user` makes it available in every project. Check it with `claude mcp get leli` (it should say
"Connected"). Start a new Claude Code session to get the tools.

## Claude Desktop

Open **Settings › Developer › Edit Config**. That opens
`~/Library/Application Support/Claude/claude_desktop_config.json`. Add `leli` under `mcpServers`:

```json
{
  "mcpServers": {
    "leli": {
      "command": "/Applications/Leli.app/Contents/MacOS/leli-mcp"
    }
  }
}
```

If the file already has other servers, add only the `"leli": { … }` entry inside the existing `mcpServers`. Quit
Claude Desktop completely and open it again. The Leli tools are then listed under the connectors menu. If they don't
show up, look in `~/Library/Logs/Claude/mcp-server-leli.log`.

## OpenAI Codex

```sh
codex mcp add leli -- /Applications/Leli.app/Contents/MacOS/leli-mcp
```

Or add it to `~/.codex/config.toml` yourself:

```toml
[mcp_servers.leli]
command = "/Applications/Leli.app/Contents/MacOS/leli-mcp"
```

Check it with `codex mcp list`. Start a new Codex session to get the tools.

## OpenCode

Add `leli` to `~/.config/opencode/opencode.json` (all projects) or `opencode.json` in a project:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "leli": {
        "type": "local",
        "command": ["/Applications/Leli.app/Contents/MacOS/leli-mcp"]
      }
    }
  }
}
```

If the file already has an `mcp` section, add only the `"leli": { … }` entry next to the other servers. Note that
`command` is a list here. Check it with `opencode mcp list`, or `/mcps` inside OpenCode.

## Gemini CLI

Add `leli` to `~/.gemini/settings.json` (all projects) or `.gemini/settings.json` in a project:

```json
{
  "mcpServers": {
    "leli": {
      "command": "/Applications/Leli.app/Contents/MacOS/leli-mcp"
    }
  }
}
```

Check it with `/mcp` inside Gemini CLI or `gemini mcp list`. Gemini CLI connects local servers only in folders you
trust.

## VS Code (GitHub Copilot)

Run **MCP: Add Server** from the Command Palette and choose a command (stdio) server with the path above, or run:

```sh
code --add-mcp '{"name":"leli","type":"stdio","command":"/Applications/Leli.app/Contents/MacOS/leli-mcp"}'
```

Check it with **MCP: List Servers**. To be sure Copilot really uses it, ask for something that needs Leli (for
example "list my Leli hosts") and expand the tool call in the answer.

## Cursor

Add `leli` to `~/.cursor/mcp.json` (all projects) or `.cursor/mcp.json` in a project:

```json
{
  "mcpServers": {
    "leli": {
      "command": "/Applications/Leli.app/Contents/MacOS/leli-mcp"
    }
  }
}
```

Check it under Cursor's settings for MCP: `leli` should be listed with its tools.

## Windsurf

Add `leli` to `~/.codeium/windsurf/mcp_config.json`, in the same `mcpServers` format as Cursor above. Then refresh
the MCP servers in Windsurf's settings.

## Zed

Open your settings with **zed: open settings file** and add `leli` under `context_servers`:

```json
{
  "context_servers": {
    "leli": {
      "command": "/Applications/Leli.app/Contents/MacOS/leli-mcp",
      "args": [],
      "env": {}
    }
  }
}
```

Under **Settings › AI › MCP Servers**, a green dot next to `leli` means it is running.

## LM Studio

In LM Studio's **Program** tab, choose **Install › Edit mcp.json** and add `leli` under `mcpServers`:

```json
{
  "mcpServers": {
    "leli": {
      "command": "/Applications/Leli.app/Contents/MacOS/leli-mcp"
    }
  }
}
```

Use a model that supports tool calls.

## Any other MCP client

Look for "add a local", "stdio" or "command" server, and give it:

| Field | Value |
|---|---|
| Name | `leli` |
| Type / transport | stdio (local command) |
| Command | `/Applications/Leli.app/Contents/MacOS/leli-mcp` |
| Arguments | none |
| Environment | none |

## Check that it works

Ask your AI tool: *"List my Leli hosts."* It should call Leli's `list_hosts` tool and answer with your saved hosts
and the hosts from your `~/.ssh/config`.

To test the server by itself, run this in Terminal. It prints one line of JSON whose `serverInfo` names the server
`leli`:

```sh
echo '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{}}' | /Applications/Leli.app/Contents/MacOS/leli-mcp
```

The AI tool and Leli share the same data folder (`~/Library/Application Support/Leli`). Leli doesn't have to be
running: changes made while it's closed are there the next time you open it.
