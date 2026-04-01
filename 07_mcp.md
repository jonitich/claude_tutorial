# MCP — Model Context Protocol

MCP lets you give Claude new abilities by connecting it to external tools and services. This is one of the most powerful ways to customise Claude Code for your specific workflow.

---

## What is MCP?

MCP stands for **Model Context Protocol**. It is an open standard (like HTTP or JSON — a common agreement on how things should work) that defines how AI assistants like Claude can connect to external tools and services.

Without MCP, Claude can only use its built-in tools: Read, Write, Edit, Bash, Glob, Grep, WebFetch, and a few others. These are powerful, but they are fixed — you cannot add new ones.

With MCP, you can give Claude the ability to:
- Query your database directly
- Search and create GitHub issues and PRs
- Read and send Slack messages
- Control a web browser
- Run Python code
- Connect to your own custom APIs

*MCP is like a universal plug adapter for Claude. Just as a plug adapter lets you connect any device to any power socket regardless of the country you are in, MCP lets Claude connect to any service that follows the standard.*

---

## How MCP works

The system has three parts:

```
Your computer:
┌─────────────────┐         ┌─────────────────┐
│   Claude Code   │ ──────► │   MCP Server    │ ──────► External service
│  (the client)   │ ◄────── │  (the bridge)   │ ◄────── (GitHub, DB, etc.)
└─────────────────┘         └─────────────────┘
```

1. **MCP Server**: A small program that runs on your computer. It knows how to talk to a specific external service (GitHub, PostgreSQL, etc.) and exposes that as a set of tools.

2. **Claude Code** connects to the MCP server when you start a session. It discovers what tools the server offers.

3. **Claude** can then use those tools just like built-in tools — it calls them, gets results, and uses the results in its responses.

The connection between Claude Code and the MCP server can be:
- **stdio** — the server runs as a subprocess, communicating through standard input/output (most common)
- **HTTP/SSE** — the server runs as a network service (useful for shared/remote servers)

---

## MCP servers vs built-in tools

From Claude's point of view, MCP tools work exactly like built-in tools. Claude calls them the same way and reads their results the same way. The difference is:

| | Built-in tools | MCP tools |
|--|----------------|-----------|
| Who adds them | Anthropic (fixed) | You (configurable) |
| Where they run | Inside Claude Code | In a separate MCP server process |
| Examples | Read, Write, Bash | GitHub, Postgres, Slack |
| Name format | `Read`, `Bash` | `mcp__github__create_issue` |

---

## Popular MCP servers

Here are the most widely used MCP servers and what they enable:

### filesystem
Provides enhanced file system access — more control over reading and writing files than the built-in tools.

```bash
# Install
npx @modelcontextprotocol/server-filesystem /path/to/allow
```

### github
Lets Claude interact with GitHub: list issues, create PRs, review code, search repositories.

```
Claude: "Create a GitHub issue for the bug we just found"
Claude: [uses mcp__github__create_issue]
GitHub issue created: #247 "Nil pointer in getUserById when user not found"
```

### postgres / sqlite
Lets Claude query your database directly with natural language.

```
You: "How many users signed up last week?"
Claude: [runs SQL query via mcp__postgres__query]
Claude: "423 users signed up last week, compared to 387 the week before — a 9% increase."
```

### puppeteer / playwright
Lets Claude control a web browser — navigate pages, click buttons, fill forms, take screenshots. Useful for end-to-end testing or web scraping.

```
You: "Test the login flow on staging"
Claude: [opens browser, navigates to staging.myapp.com, fills login form, checks result]
Claude: "Login works correctly. The redirect after login goes to /dashboard as expected."
```

### slack
Lets Claude read messages from Slack channels and send messages.

```
You: "What did the team discuss in #backend today?"
Claude: [reads Slack channel via MCP]
Claude: "Three main topics: the database migration plan, the API rate limiting issue, and the new deployment process."
```

### memory (MCP)
A persistent key-value store that Claude can read and write. Different from Claude Code's file-based memory — this is a structured database.

### fetch
An alternative to the built-in WebFetch. Can handle some cases that WebFetch cannot.

---

## How to add an MCP server

### Method 1: Using the `claude mcp add` command (easier)

```bash
claude mcp add github -- npx -y @modelcontextprotocol/server-github
```

This adds the GitHub MCP server. Claude Code will automatically start it when you begin a session.

For servers that need environment variables (like API keys):

```bash
claude mcp add github -e GITHUB_TOKEN=your_token_here -- npx -y @modelcontextprotocol/server-github
```

### Method 2: Editing settings.json manually

Open your `~/.claude/settings.json` and add to the `mcpServers` section:

```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_TOKEN": "your_github_token_here"
      }
    },
    "postgres": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-postgres", "postgresql://localhost/mydb"]
    }
  }
}
```

Each entry in `mcpServers` is one server:
- **key** (`"github"`, `"postgres"`) — the name you give this server
- **`command`** — the executable to run
- **`args`** — arguments to pass to the executable
- **`env`** — environment variables (good for API keys)

---

## How MCP tool names work

When an MCP server is connected, its tools appear in Claude with a specific naming pattern:

```
mcp__<server-name>__<tool-name>
```

Examples:
- `mcp__github__create_issue` — the `create_issue` tool from the `github` server
- `mcp__postgres__query` — the `query` tool from the `postgres` server
- `mcp__slack__send_message` — the `send_message` tool from the `slack` server

You do not type these names yourself — Claude discovers them automatically and uses them when appropriate.

---

## Deferred tools — why MCP tools load lazily

If you have 5 MCP servers installed with 10 tools each, that is 50 extra tool descriptions loaded into Claude's context at the start of every session. That wastes tokens.

To solve this, MCP tools are **deferred** — they are not loaded into context immediately. Instead, Claude sees a list of tool names in a system message. When it needs a specific tool, it fetches the full description on demand.

*It is like a restaurant menu. You do not read the full recipe for every dish as soon as you sit down. You see the menu (just names and brief descriptions). When you decide what you want, the waiter tells you the details.*

This is why you sometimes see Claude use a `ToolSearch` step before calling an MCP tool — it is loading the tool's full specification before using it.

---

## Scopes — where to configure MCP servers

Like settings, MCP servers can be configured at different scopes:

| Scope | File | Shared with team? |
|-------|------|------------------|
| **User** (all projects) | `~/.claude/settings.json` | No |
| **Project** | `.claude/settings.json` | Yes (if committed to git) |
| **Local** | `.claude/settings.local.json` | No |

**Practical advice:**
- Personal MCP servers (your personal GitHub token, your local database) → user scope
- Team MCP servers (shared GitHub token, shared database) → project scope, but store secrets in environment variables, not the file itself
- Local overrides → local scope

---

## oh-my-claudecode MCP tools

The oh-my-claudecode plugin adds its own MCP server (`plugin_oh-my-claudecode_t`) with extra tools built for agent workflows:

| Tool | What it does |
|------|-------------|
| `notepad_write_*` | Claude's scratchpad — write working notes during complex tasks |
| `notepad_read` | Read the scratchpad |
| `state_write` / `state_read` | Persistent state that survives between agent calls |
| `lsp_goto_definition` | Jump to the definition of a function or type (Language Server Protocol) |
| `lsp_find_references` | Find all places a function or variable is used |
| `lsp_diagnostics` | Get compiler errors and warnings for a file |
| `lsp_rename` | Safely rename a symbol across the entire codebase |
| `ast_grep_search` | Search code by structure (not just text) — finds patterns like "all function calls with 2 arguments" |
| `ast_grep_replace` | Refactor code by structure |
| `python_repl` | Run Python code directly — useful for data analysis, calculations |
| `session_search` | Search through past Claude Code sessions |

---

## Security considerations

MCP servers run as processes on your computer. They have access to whatever resources they are configured with (your GitHub account, your database, etc.). This means:

- **Only add MCP servers from trusted sources.** A malicious MCP server could execute arbitrary code on your computer or leak your data.
- **Use the minimum permissions needed.** Create a GitHub token with only the permissions the server actually needs.
- **Store secrets as environment variables**, not as plain text in settings files that might get committed to git.
- **Review what each server can do** before adding it.

The official MCP servers from Anthropic and well-known open-source projects are generally safe. Random MCP servers from unknown sources should be treated with caution.

---

## Common Pitfalls

### 1. Storing API keys directly in settings.json committed to git
If `.claude/settings.json` is in your git repository and you put your GitHub token directly in it, you have just shared your token with everyone who can read that repo. Use environment variables: set `GITHUB_TOKEN` in your shell profile and reference `$GITHUB_TOKEN` in the config.

### 2. MCP server not starting
If a tool is not appearing, the MCP server might be failing to start. Check with `claude mcp list` to see server status. Common causes: the package is not installed, the command is wrong, an environment variable is missing.

### 3. Too many MCP servers slowing things down
Each MCP server is a process that starts when Claude Code starts. If you have 10 MCP servers, that is 10 processes. Add only the servers you actually use regularly.

### 4. Expecting MCP to work without internet
Some MCP servers (like GitHub) need internet access to the external service. Others (like a local database server) work completely offline.

### 5. Confusing MCP tools with built-in tools
MCP tools have the `mcp__servername__` prefix. If Claude says it cannot find tool `create_issue`, it means the GitHub MCP server is not configured. Add it first.
