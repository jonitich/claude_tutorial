# Claude Code Hooks

Hooks are how you add automatic behaviour to Claude Code. Instead of telling Claude to do something every time, you configure it to happen automatically.

---

## What is a hook?

A hook is a **shell command that runs automatically** when Claude Code does a specific action. You define hooks in your settings file. Claude Code runs them for you — you do not have to ask.

*Think of a hook like a motion sensor light. You do not flip the switch every time you walk into a room — the sensor detects the motion and turns the light on automatically. A hook is the sensor: it detects an event (Claude saved a file, Claude finished responding) and runs your command automatically.*

---

## Why use hooks?

Without hooks, you need to remember to ask Claude to do things every time. With hooks, it just happens.

**Examples of what hooks can do:**

- **Auto-format code**: Every time Claude saves a `.go` file, automatically run `gofmt` on it
- **Send notifications**: When Claude finishes a long task, send a message to your phone via Telegram
- **Block dangerous commands**: If Claude tries to run `rm -rf`, automatically block it
- **Log everything**: Save every Bash command Claude runs to a log file
- **Inject context**: At the start of every session, tell Claude what day it is and what project you are working on
- **Run tests**: After Claude edits a file, automatically run the related tests

---

## Hook events — when do hooks fire?

There are six types of hook events. Each fires at a different moment:

### `PreToolUse`
Fires **before** Claude uses a tool. This is the most powerful type because it can **block** the tool call — if your hook exits with code `2`, Claude does not proceed with the tool.

Use cases:
- Block specific Bash commands
- Validate that a file path is safe before writing
- Ask for confirmation before pushing to git

### `PostToolUse`
Fires **after** Claude uses a tool and the tool has finished. You cannot block anything here — the tool already ran. But you can react to it.

Use cases:
- Run `gofmt` after Claude writes or edits a `.go` file
- Run tests after Claude edits a source file
- Log the result of a Bash command

### `Notification`
Fires when Claude Code sends a notification (for example, when a background agent finishes, or when Claude needs your attention).

Use cases:
- Send a push notification to your phone
- Play a sound
- Send a Slack message

### `Stop`
Fires when Claude finishes generating its response and stops. The conversation has paused waiting for your next input.

Use cases:
- Send yourself a notification that Claude is done with a long task
- Log how long the response took
- Summarise what was done

### `SubagentStop`
Fires when a subagent (a background agent you launched) finishes its work.

Use cases:
- Notify you that the agent completed
- Collect and process the agent's output

### `SessionStart`
Fires once when you start a new Claude Code session.

Use cases:
- Inject today's date and time into Claude's context
- Remind Claude of the current project state
- Load project-specific configuration

---

## Hook structure in settings.json

Hooks are defined in your `settings.json` file. Here is the structure:

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write",
        "hooks": [
          {
            "type": "command",
            "command": "echo 'File written successfully'"
          }
        ]
      }
    ]
  }
}
```

**The three parts:**

1. **Event name** (`PostToolUse`, `PreToolUse`, etc.) — when the hook fires
2. **Matcher** — which tool triggers this hook (more on this below)
3. **Command** — the shell command to run

A more practical example — run `gofmt` after every Go file is written:

```json
{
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
  }
}
```

---

## Hook matchers — targeting specific tools

The `matcher` field controls which tool triggers the hook. You can be broad or specific:

| Matcher | What it matches |
|---------|----------------|
| `"*"` | Every tool call |
| `"Write"` | Only the Write tool |
| `"Edit"` | Only the Edit tool |
| `"Bash"` | Any Bash command |
| `"Bash(git *)"` | Only Bash commands that start with `git` |
| `"Bash(rm *)"` | Only Bash commands that start with `rm` |
| `"Read"` | Only the Read tool |

The pattern `Bash(git *)` is very useful — it lets you add behaviour specifically for git commands without affecting other Bash commands.

---

## Hook output — how hooks talk to Claude

When your hook command prints text to **stdout** (standard output — the normal output of a shell command), that text gets injected into Claude's context as a `<system-reminder>` message.

This means **hooks can give Claude information**. Claude reads the hook's output and can react to it.

**Example — a hook that checks lint errors:**

```bash
#!/bin/bash
# This runs after every file edit
ERRORS=$(golangci-lint run "$CLAUDE_TOOL_INPUT_FILE_PATH" 2>&1)
if [ -n "$ERRORS" ]; then
  echo "Lint errors found in $CLAUDE_TOOL_INPUT_FILE_PATH:"
  echo "$ERRORS"
  echo "Please fix these errors."
fi
```

When this hook runs and finds errors, Claude sees the output and knows to fix the lint errors — without you having to ask.

**Important:** Print to `stdout` to communicate with Claude. Print to `stderr` for your own debugging — Claude does not see `stderr`.

---

## Blocking a tool call

A `PreToolUse` hook can **stop Claude from using a tool**. To block a tool call, your hook must exit with **exit code 2**.

**Example — block any `rm` command:**

```bash
#!/bin/bash
# This is a PreToolUse hook for Bash
COMMAND="$CLAUDE_TOOL_INPUT_COMMAND"

if echo "$COMMAND" | grep -q "^rm "; then
  echo "Blocked: rm commands are not allowed. Use git to manage file deletion."
  exit 2  # Exit code 2 = block the tool call
fi

exit 0  # Exit code 0 = allow the tool call
```

When this hook runs and the command starts with `rm`, it:
1. Prints an explanation to stdout (Claude reads this and understands why)
2. Exits with code `2` (tells Claude Code to block the tool call)

Claude sees the explanation, understands it cannot run `rm`, and finds a different approach.

---

## Practical hook examples

### Auto-format Go files after every write

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write",
        "hooks": [
          {
            "type": "command",
            "command": "if [[ \"$CLAUDE_TOOL_INPUT_FILE_PATH\" == *.go ]]; then gofmt -w \"$CLAUDE_TOOL_INPUT_FILE_PATH\" && echo 'Go file formatted'; fi"
          }
        ]
      }
    ]
  }
}
```

### Send a Telegram message when Claude stops

```json
{
  "hooks": {
    "Stop": [
      {
        "matcher": "*",
        "hooks": [
          {
            "type": "command",
            "command": "curl -s -X POST 'https://api.telegram.org/bot$TELEGRAM_TOKEN/sendMessage' -d 'chat_id=$TELEGRAM_CHAT_ID&text=Claude+has+finished'"
          }
        ]
      }
    ]
  }
}
```

### Inject current date at session start

```json
{
  "hooks": {
    "SessionStart": [
      {
        "matcher": "*",
        "hooks": [
          {
            "type": "command",
            "command": "echo \"Today is $(date '+%A, %B %d %Y'). Current directory: $(pwd)\""
          }
        ]
      }
    ]
  }
}
```

Claude reads this at the start of every session and knows the current date and where you are working.

### Log all Bash commands to a file

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "echo \"$(date): $CLAUDE_TOOL_INPUT_COMMAND\" >> ~/.claude/bash_history.log"
          }
        ]
      }
    ]
  }
}
```

### Block force push to main

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash(git push*)",
        "hooks": [
          {
            "type": "command",
            "command": "if echo \"$CLAUDE_TOOL_INPUT_COMMAND\" | grep -qE 'force|--force|-f'; then echo 'Blocked: force push is not allowed.'; exit 2; fi"
          }
        ]
      }
    ]
  }
}
```

---

## Hooks vs Skills vs Memory

These three features can seem similar. Here is when to use each:

| Feature | Use for |
|---------|---------|
| **Hook** | Automatic behaviour triggered by events — runs without being asked |
| **Skill** | Reusable workflow — invoked on demand with `/skill-name` |
| **Memory** | Persistent information — knowledge Claude should always have |

Examples:
- "Run gofmt after every file edit" → **Hook** (automatic, event-triggered)
- "When I type /deploy, run these deployment steps" → **Skill** (on demand)
- "I prefer short explanations" → **Memory** (persistent knowledge)

---

## Where hooks are configured

Settings files are layered — later ones override earlier ones:

| File | Scope | Committed to git? |
|------|-------|------------------|
| `~/.claude/settings.json` | All projects on your computer | No (personal) |
| `.claude/settings.json` | This project only | Yes (shared with team) |
| `.claude/settings.local.json` | This project, this machine | No (personal overrides) |

**Practical advice:**
- Hooks that run personal tools (your Telegram token, your personal scripts) → `~/.claude/settings.json`
- Hooks that enforce team rules (block force push, require gofmt) → `.claude/settings.json` (committed to git so the whole team has them)
- Local overrides that are just for you on this machine → `.claude/settings.local.json`

---

## Common Pitfalls

### 1. Hook that creates an infinite loop
A PostToolUse hook on Write that itself writes a file will trigger itself again. Be careful with hooks that call the same tool that triggered them.

### 2. Blocking the wrong tool
If you put a blocking hook on `"*"` (all tools) instead of `"Bash(rm *)"`, you might accidentally block Read or Edit operations. Be specific with your matchers.

### 3. Printing to stderr instead of stdout
Claude only reads stdout. If your hook script uses `echo >&2` (stderr) for its messages, Claude will not see them. Use plain `echo` (stdout) to communicate with Claude.

### 4. Hook command that fails silently
If your hook command has a bug and exits with an error, Claude Code may ignore it or behave unexpectedly. Test your hook commands in the terminal first before adding them to settings.

### 5. Storing secrets in settings.json that gets committed
Never put API keys, passwords, or tokens directly in `.claude/settings.json` if it is committed to git. Use environment variables instead: reference `$TELEGRAM_TOKEN` in the command, and set the variable in your shell profile (`~/.zshrc`).
