# Draw.io MCP Server Setup for Claude Code

## Overview

The [draw.io MCP server](https://github.com/jgraph/drawio-mcp) (`@drawio/mcp`) enables Claude Code to generate native `.drawio` diagram files, with optional export to PNG, SVG, or PDF formats.

## Installation

Added at **user scope** (available across all projects) using:

```bash
claude mcp add --transport stdio --scope user drawio -- npx -y @drawio/mcp
```

This writes to `~/.claude.json` with the following config:

```json
{
  "mcpServers": {
    "drawio": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@drawio/mcp"]
    }
  }
}
```

## Scope Options

| Scope | Command Flag | Config File | Use Case |
|-------|-------------|-------------|----------|
| User (global) | `--scope user` | `~/.claude.json` | Available in all projects |
| Project (shared) | `--scope project` | `.mcp.json` (project root) | Checked into version control |
| Local (default) | (none) | `.claude/.mcp.json` (project root) | Project-specific, not in VCS |

## Verification

```bash
claude mcp list       # Should show: drawio: npx -y @drawio/mcp - Connected
claude mcp get drawio # Show details for the drawio server
```

## Requirements

- **Node.js / npx** must be available in PATH
- **draw.io Desktop** (optional) — needed for PNG/SVG/PDF export via CLI
- **Restart Claude Code** after adding the server for tools to become available

## Usage

After restarting Claude Code, ask it to create diagrams:

- "Create a flowchart showing Input -> Processing -> Output using drawio"
- "Draw a sequence diagram for API authentication flow"
- "Generate a system architecture diagram in drawio format"

## References

- [@drawio/mcp on npm](https://www.npmjs.com/package/@drawio/mcp)
- [jgraph/drawio-mcp on GitHub](https://github.com/jgraph/drawio-mcp)
- [Medium article: Configuring draw.io MCP Server](https://medium.com/@rakesh.sheshadri44/configuring-the-draw-io-mcp-server-in-vs-code-for-ai-generated-diagrams-09ff30cf6503)
