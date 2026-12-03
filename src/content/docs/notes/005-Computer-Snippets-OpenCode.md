---
filetags: ":snippets:opencode:artificial-intelligence:ai:assitant:epubnote:"
id: b4a90465-b044-47c1-8c6c-a93124d9dfbe
title: OpenCode Snippets
---

Source: [OpenCode Documentation](https://opencode.ai/docs)

Terminal User Interface (TUI) Commands

```shell

# Connect to a provider, for example Amazon Bedrock, Anthropic, Azure, GitHub Copilot, OpenAI, Ollama and others
/connect

# Select user interface theme
/theme

# Select models
/models

# Initialize OpenCode for project after cd into project directory, create AGENTS.md
/init

# Undo changes
/undo

# Redo changes
/redo

# View sessions
/sessions

# Start sub agent
@code-reviewer
@security-engineer

# Manage skills
/skills

# Use skill called skill-name
/skill-name
/find-skills

# Quit, Exit
/exit
/q

# Switch agents like built in plan, build
/agent

# Reference file with @
How is authentication handled in @packages/functions/src/api/index.ts

# Include file and line numbers in prompt context
Review @README.md#5-10

```

## Command Line Interface (CLI)

```shell

# Open opencode with directory as context
opencode

# Help
opencode -h

# Create a new agent with guide, prompt injections
opencode agent create

# Manage sessions
opencode session
# Manage sessions, List them
opencode session list

```

## OpenCode Configuration

### Microsoft Documentation External MCP Server and Terraform Local MCP Server

Source: Microsoft Docs configuration originally from [MCP Servers -
microsoft/skills -
GitHub](https://github.com/microsoft/skills?tab=readme-ov-file#mcp-servers),
[Install Terraform MCP
locally](https://github.com/hashicorp/terraform-mcp-server) with
`go install github.com/hashicorp/terraform-mcp-server/cmd/terraform-mcp-server@main`
or a package manager.

``` json

{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "microsoft-docs": {
      "type": "remote",
      "url": "https://learn.microsoft.com/api/mcp"
    },
    "terraform": {
      "type": "local",
      "command": "/path/to/terraform-mcp-server",
      "env": {
        "TFE_TOKEN": "<<TFE_TOKEN_HERE>>"
      },
    }
}

```

### Playwright MCP

`opencode.jsonc` in project folder for Opencode to read from [Playwright
MCP \| Playwright](https://playwright.dev/docs/getting-started-mcp) and
[MCP servers \| OpenCode](https://opencode.ai/docs/mcp-servers/)

``` json

{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "playwright": {
        "type": "local",
        "command": ["npx", "@playwright/mcp@latest"],
      },
    },
  },
}

```

Optional using Chromium headless installed on operating system.

``` json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "playwright": {
        "type": "local",
        "command": [
          "npx",
          "@playwright/mcp@latest",
          "--executable-path",
          "/home/user1/.nix-profile/bin/chromium",
          "--headless",
        ],
      },
    },
  },
}
```

## References

- [Commands in CLI -
  OpenCode](https://opencode.ai/v2/docs/cli/commands/)
- [Config - Opencode](https://opencode.ai/v2/docs/config/)
- [TUI - OpenCode](https://opencode.ai/v2/docs/cli/tui/)
