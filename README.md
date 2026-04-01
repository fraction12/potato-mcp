# 🥔 Potato MCP

**Personal Orchestration Tool for Agentic Task Operations**

A self-organizing multi-agent coordination server, exposed as an MCP plugin. Agents connect, negotiate roles, claim tasks, and coordinate — no predefined configuration required.

## What Makes This Different

Existing MCP agent communication tools solve messaging. Potato MCP solves **coordination**.

- **Self-organizing roles** — Agents propose their own roles based on project context. No config files. Human approves.
- **Task coordination** — Shared task board with claiming, dependencies, and completion tracking.
- **Works with anything** — Claude Code, Cursor, Gemini CLI, Codex, or any MCP-compatible client.
- **Human-in-the-loop** — Every role claim goes through an approval gate.

## Quick Start

```bash
# Install
pip install potato-mcp

# Run
potato-mcp serve
```

Then add to your agent's MCP config:

```json
{
  "mcpServers": {
    "potato": {
      "url": "http://localhost:8400/mcp"
    }
  }
}
```

## How It Works

1. Agent connects and calls `register()`
2. Server responds with who's online and what roles are taken
3. Agent proposes a role: `propose_role("Architect", "Design system architecture and API contracts")`
4. Human approves via the server's approval mechanism
5. Agent starts working: `claim_task()`, `send_message()`, `complete_task()`

No TOML files. No YAML configs. Roles emerge from the agents reading the project and negotiating.

## Status

🚧 Under active development.

## License

MIT
