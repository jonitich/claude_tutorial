# Permissions and Settings

Claude Code can do powerful things: run commands, edit files, push to git. Permissions and settings give you control over what it can do and how it behaves.

---

## Why permissions exist

Claude Code can access your files, run terminal commands, and connect to external services. This is what makes it powerful. But it also means that a misunderstanding or a mistake could have real consequences — a deleted file, a pushed commit you did not want, a modified file you did not intend to change.

Permissions protect you by requiring Claude to ask before doing anything risky. You always stay in control.

*Like the permissions on your smartphone. You decide which apps can access your camera, your contacts, or your location. You do not give every app full access to everything — you grant specific permissions to specific things.*

---

## Permission modes

The **permission mode** controls how often Claude asks for approval before using tools. There are several modes:

### `default`
Claude asks before running **Bash commands** and before **writing files** (in some cases). Most other tools (Read, Glob, Grep) run without asking. This is the safe, normal mode for most people.

```
You: "Run the tests"
Claude: "I'm going to run: go test ./..."
         [asks for approval]
You: [approve]
Claude: [runs the tests]
```

### `acceptEdits`
Claude can **edit and write files without asking**, but still asks before running Bash commands. Good when you trust Claude to edit code but want to review shell commands.

### `bypassPermissions`
Claude runs **everything without asking** — Bash commands, file writes, everything. Use this only in fully automated, non-interactive workflows where you have already reviewed what Claude will do.

⚠️ **Use with caution.** In this mode, Claude will run commands without warning.

### `plan`
Claude **cannot execute any tools** — it can only read and plan. Use this when you want Claude to analyse a problem and propose a solution, but you want to decide whether to proceed before anything changes.

```
You: "Plan how to refactor the authentication module" (in plan mode)
Claude: [reads files, proposes a step-by-step plan]
Claude: "Here is what I would do: [detailed plan]"
[nothing has been changed — Claude only read and planned]
```

### `auto`
Claude decides automatically based on the risk level of each action. Low-risk actions (reading files) run without asking. High-risk actions (running Bash with destructive flags) ask for approval.

---

## Allowed and denied tools

Beyond modes, you can explicitly **allow or deny specific tools or commands**. This gives you fine-grained control.

### Allowing a tool pattern

You can tell Claude "always allow this type of command, never ask":

```json
"allowedTools": [
  "Bash(git *)",
  "Bash(go test *)",
  "Bash(go build *)",
  "WebFetch",
  "Read"
]
```

With this, Claude never asks before running any `git` command, any `go test` command, or any `go build` command.

### Denying a tool pattern

You can block Claude from ever using certain tools or commands:

```json
"deniedTools": [
  "Bash(rm *)",
  "Bash(git push --force*)",
  "Bash(DROP *)"
]
```

With this, Claude can **never** run `rm`, never force-push, and never run SQL DROP commands — even if you ask it to.

### Pattern syntax

| Pattern | Matches |
|---------|---------|
| `"Bash"` | Any Bash command |
| `"Bash(git *)"` | Any Bash command starting with `git` |
| `"Bash(rm -rf *)"` | Only `rm -rf` specifically |
| `"Write"` | The Write tool (creating/overwriting files) |
| `"Read"` | The Read tool |
| `"*"` | Everything |

---

## settings.json — the main configuration file

All of Claude Code's settings live in JSON files. JSON is a simple text format for configuration data — it uses curly braces `{}`, square brackets `[]`, and key-value pairs.

Here is a well-commented example `settings.json`:

```json
{
  "permissions": {
    "defaultMode": "default"
  },

  "allowedTools": [
    "Bash(git status)",
    "Bash(git log *)",
    "Bash(git diff *)",
    "Bash(git add *)",
    "Bash(go build *)",
    "Bash(go test *)",
    "Bash(go fmt *)"
  ],

  "deniedTools": [
    "Bash(git push --force*)",
    "Bash(rm -rf *)"
  ],

  "env": {
    "GOPATH": "/Users/jredondo/go",
    "DEBUG": "false"
  },

  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write",
        "hooks": [
          {
            "type": "command",
            "command": "if [[ \"$CLAUDE_TOOL_INPUT_FILE_PATH\" == *.go ]]; then gofmt -w \"$CLAUDE_TOOL_INPUT_FILE_PATH\"; fi"
          }
        ]
      }
    ]
  },

  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_TOKEN": "$GITHUB_TOKEN"
      }
    }
  }
}
```

---

## The settings file hierarchy

Settings files stack on top of each other. A setting in a later file overrides the same setting in an earlier file.

```
~/.claude/settings.json         ← Global (applies to all projects)
        ↓ overridden by
.claude/settings.json           ← Project (applies to this project, committed to git)
        ↓ overridden by
.claude/settings.local.json     ← Local (applies to this project on this machine only)
```

**In practice:**

| File | What to put here |
|------|-----------------|
| `~/.claude/settings.json` | Personal preferences, personal tools (your Telegram hook, your personal API keys) |
| `.claude/settings.json` | Team rules, project-specific tools, hooks the whole team should have |
| `.claude/settings.local.json` | Your personal overrides for this project (your local dev database URL, your personal tokens) |

`.claude/settings.local.json` should be in `.gitignore` — it is personal and should not be committed to the repository.

---

## CLAUDE.md — the project instructions file

`CLAUDE.md` is not technically a settings file, but it is one of the most important files in your project. Claude reads it at the start of every session.

It contains **instructions and context** for Claude — things like:
- Coding conventions your team follows
- Architecture decisions and patterns to use
- Rules Claude must follow ("never use ORM", "always use the repository pattern")
- Information about the project structure
- Team guidelines

*Think of CLAUDE.md as an employee handbook. Before a new employee starts work each day, they read the handbook to remember the rules and expectations. Claude reads CLAUDE.md for the same reason.*

**Example CLAUDE.md:**

```markdown
# Project: Logistics API

## Architecture
- Repository pattern for all database access (no direct DB calls from handlers)
- JWT authentication, tokens expire after 24 hours
- All errors must be wrapped with context: `fmt.Errorf("getUserById: %w", err)`
- No ORM — we use raw SQL with sqlx

## Code conventions
- Function names in camelCase, types in PascalCase
- All exported functions must have a comment
- Tests go in the same package as the code they test

## What NOT to do
- Do not add docstrings to functions I did not ask you to change
- Do not refactor code outside the scope of the requested change
- Do not add logging without asking first

## Running the project
- `go run ./cmd/api` to start the server
- `go test ./...` to run all tests
- Database runs in Docker: `docker-compose up -d`
```

**CLAUDE.md vs Memory:**
- CLAUDE.md = stable rules for the project → committed to git → shared with the team
- Memory = personal context and preferences → personal files → not committed

---

## Environment variables

You can set environment variables in `settings.json` under the `env` key. These variables are available to Bash commands Claude runs.

```json
{
  "env": {
    "API_URL": "http://localhost:8080",
    "LOG_LEVEL": "debug",
    "DATABASE_URL": "postgresql://localhost/myapp_dev"
  }
}
```

**Important:** Do not put secret values (passwords, tokens) directly in `.claude/settings.json` if it is committed to git. Instead, reference existing environment variables:

```json
{
  "env": {
    "DATABASE_URL": "$DATABASE_URL"
  }
}
```

This tells Claude Code to use the value of `$DATABASE_URL` that is already in your shell environment (set in your `~/.zshrc` or `~/.bashrc`).

---

## The easiest way to change settings

You do not have to edit `settings.json` manually. Just tell Claude what you want and ask it to use the `update-config` skill:

```
You: "Allow npm commands without asking"
Claude: [updates settings.json to add Bash(npm *) to allowedTools]

You: "Block any rm commands from now on"
Claude: [adds Bash(rm *) to deniedTools]

You: "Set DEBUG=true as an environment variable"
Claude: [adds DEBUG: "true" to the env section]

You: "When Claude stops, show me a notification"
Claude: [adds a Stop hook to settings]
```

This is much easier than writing JSON manually, especially when you are just starting out.

---

## Practical settings examples

### Allow all common development commands

```json
{
  "allowedTools": [
    "Bash(git *)",
    "Bash(go *)",
    "Bash(npm *)",
    "Bash(docker *)",
    "Bash(make *)"
  ]
}
```

### Protect against accidental data loss

```json
{
  "deniedTools": [
    "Bash(rm -rf *)",
    "Bash(git push --force*)",
    "Bash(git reset --hard*)",
    "Bash(DROP TABLE*)",
    "Bash(DROP DATABASE*)"
  ]
}
```

### Run in plan-only mode (safe exploration)

```json
{
  "permissions": {
    "defaultMode": "plan"
  }
}
```

Use this when you want to explore a codebase or plan a refactor without any risk of changes being made.

---

## Common Pitfalls

### 1. Committing secrets to git via settings.json
Never put API keys, passwords, or tokens directly in `.claude/settings.json` if that file is committed to git. Use environment variables and reference them with `$VAR_NAME`.

### 2. Using bypassPermissions mode for normal work
`bypassPermissions` is for automated scripts, not for interactive sessions. In normal use, you want Claude to ask before running commands — that is your safety net.

### 3. Forgetting settings.local.json in .gitignore
If `.claude/settings.local.json` contains personal tokens or local paths, and you forget to add it to `.gitignore`, you will commit your secrets to the repository. Add it to `.gitignore` immediately when you create it.

### 4. settings.json with syntax errors
JSON has strict syntax rules — no trailing commas, all strings must be quoted. A single syntax error in `settings.json` will prevent Claude Code from starting correctly. Use a JSON validator if you edit the file manually.

### 5. Overly broad allowed tools
`"Bash(*)"` or just `"Bash"` allows Claude to run any command without asking. This is very permissive. Be specific: `"Bash(git *)"` is much safer.

### 6. CLAUDE.md growing too large
CLAUDE.md is loaded into every session. If it becomes 500 lines of detailed technical specifications, it will use a lot of context space. Keep CLAUDE.md focused on rules and decisions, not detailed documentation (that belongs in the code and in memory files).
