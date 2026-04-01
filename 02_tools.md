# Claude Code Tools

Before Claude can do anything useful in your project, it needs tools. This file explains every built-in tool — what it does, when Claude uses it, and what to watch out for.

---

## What is a tool?

By itself, Claude can only read and write text in the conversation. It cannot open files, run commands, or search the internet. Tools give Claude the ability to act in the real world.

*Think of tools like hands. A very intelligent person with no hands can give you great advice, but they cannot pick anything up, type on a keyboard, or open a door. Tools are Claude's hands.*

When Claude uses a tool, you usually see a small notification in the interface — something like `Reading file main.go` or `Running: go test ./...`. Claude shows you every tool it uses, so you always know what it is doing.

---

## Read

**What it does:** Opens a file and reads its contents. The contents become part of Claude's context.

**When Claude uses it:** Any time it needs to understand code before helping you — before fixing a bug, before explaining a function, before refactoring.

**Example:**
```
You: "What does the authenticate function do?"
Claude: [reads auth.go lines 45-80]
Claude: "The authenticate function takes a JWT token, verifies..."
```

**What to know:**
- Reading large files uses up context space (tokens)
- Claude reads only what it needs — it will not load your entire codebase unless necessary
- You can ask Claude to read a specific section: "read lines 100 to 200 of main.go"

---

## Write

**What it does:** Creates a new file, or completely replaces the content of an existing file.

**When Claude uses it:** When creating a new file from scratch — a new Go file, a README, a configuration file.

**Example:**
```
You: "Create a new file called config.go with a Config struct"
Claude: [writes /project/config.go]
```

**What to know:**
- Write **replaces the entire file**. If the file exists and has content, that content is gone.
- For changing just part of a file, Claude should use `Edit` instead (safer)
- Claude will ask your permission before writing, depending on your permission mode

---

## Edit

**What it does:** Makes a precise change to an existing file. It finds a specific piece of text and replaces it with new text.

**When Claude uses it:** When fixing a bug, updating a function, changing a variable name — any time it needs to modify part of an existing file.

**Example:**
```
You: "The getUserById function is not handling the case when user is nil"
Claude: [reads the function, then edits just those lines]
```

**What to know:**
- Edit is **safer than Write** because it only changes what you asked for — the rest of the file stays the same
- The old text must match exactly (including spaces and indentation). If Claude cannot find the exact text, the edit fails.
- Claude usually uses Edit instead of Write for existing files — this is the correct behaviour

*Edit is like using correction fluid on a specific word. Write is like throwing away the whole page and printing a new one.*

---

## Bash

**What it does:** Runs a command in your terminal. Claude can run anything you could type in your terminal yourself.

**When Claude uses it:** Running tests, compiling code, checking git status, installing dependencies, searching with command-line tools.

**Example:**
```
You: "Run the tests and tell me which ones fail"
Claude: [runs: go test ./... -v]
Claude: "3 tests are failing: TestLogin, TestSignup, TestLogout. Here is why..."
```

**What to know:**
- Bash is the most powerful and potentially dangerous tool. A wrong command can delete files, push bad code, or modify things you did not intend.
- Claude Code will ask for your permission before running Bash commands (in default permission mode)
- You can restrict which commands Claude can run — see `08_permissions_and_settings.md`
- Claude cannot run interactive commands that require you to type something (like `git rebase -i`)

*Bash is like giving someone access to your keyboard. Very useful, but you want to see what they type before they press Enter.*

---

## Glob

**What it does:** Searches for files by name pattern. Returns a list of matching file paths.

**When Claude uses it:** When it needs to find all files of a certain type, or find files in a specific directory, without reading their contents.

**Example:**
```
You: "Find all test files in this project"
Claude: [glob: **/*_test.go]
Claude: "Found 12 test files: auth_test.go, user_test.go, ..."
```

**Glob patterns explained:**
- `**/*.go` — all `.go` files in any directory
- `src/**/*.ts` — all `.ts` files inside the `src` directory
- `**/config.*` — any file named `config` with any extension

**What to know:**
- Glob is fast — it only looks at file names, not contents
- Use it when you want a list of files, not their content
- Claude uses Glob before Read — first find the files, then read the relevant ones

---

## Grep

**What it does:** Searches inside files for a text pattern. Returns the lines (and file names) where the pattern was found.

**When Claude uses it:** Finding where a function is called, finding all uses of a variable, finding all TODO comments, searching for a specific error message.

**Example:**
```
You: "Find everywhere we call the database connection directly instead of using the repository pattern"
Claude: [grep: db.Query in **/*.go]
Claude: "Found 7 places where db.Query is called directly: main.go:45, handlers/user.go:23..."
```

**What to know:**
- Grep searches file **contents**, not names (that is Glob's job)
- Supports regular expressions for advanced patterns
- Much faster than reading every file manually
- Claude often uses Grep + Read together: first grep to find relevant files, then read those files for context

*Grep is like the Ctrl+F (Find) function in your editor, but it works across your entire project at once.*

---

## WebFetch

**What it does:** Fetches a webpage from the internet and extracts its text content so Claude can read it.

**When Claude uses it:** Looking up documentation, reading a GitHub issue, checking an error message on Stack Overflow, reading a blog post you shared.

**Example:**
```
You: "Read the Go documentation for the context package at pkg.go.dev/context"
Claude: [fetches the URL]
Claude: "The context package provides..."
```

**Important limitations:**
- **Does not work with pages that require login** (GitHub private repos, paid sites, etc.)
- **Does not work with pages built entirely in JavaScript** — it reads the raw HTML, not the rendered page. Many modern web apps show nothing useful this way.
- **Not for searching** — give Claude the exact URL. To search, use WebSearch.

---

## WebSearch

**What it does:** Searches the internet with a query and returns a list of results (titles, URLs, snippets).

**When Claude uses it:** When you ask a question that requires up-to-date information, or when Claude needs to find a resource it does not know the URL of.

**Example:**
```
You: "What is the latest version of the gin web framework for Go?"
Claude: [searches: "gin golang latest version"]
Claude: "According to the search results, the latest version is v1.9.1..."
```

**What to know:**
- WebSearch finds results but does not read the full pages
- Claude often uses WebSearch + WebFetch together: search for the relevant page, then fetch it to read the details
- Results may not always be accurate — always verify important information

---

## Agent

**What it does:** Launches a separate Claude instance (a subagent) to work on a task independently.

**When Claude uses it:** When a task is large enough to benefit from parallelisation, when a task requires specialisation, or when Claude wants to protect the main conversation's context from a large amount of intermediate work.

**Example:**
```
You: "Write detailed documentation for all 8 modules in this project"
Claude: [launches 8 agents in parallel, one per module]
[all 8 agents work simultaneously]
Claude: "All documentation is written. Here is a summary..."
```

**Parameters:**
- `subagent_type` — the specialised agent to use (executor, debugger, writer, etc.)
- `run_in_background` — `true` means Claude does not wait, the agent works while you continue
- `model` — override which model the agent uses (haiku/sonnet/opus)
- `isolation` — `"worktree"` gives the agent a separate git copy to work in

**What to know:**
- Each agent has its own context window — it starts fresh and does not see your conversation
- The Agent tool is the most powerful tool in Claude Code for complex tasks
- See `03_agents.md` for a complete guide

*The Agent tool is like a manager delegating work. The manager (Claude in your conversation) coordinates, and the agents do the specialised work.*

---

## TaskCreate / TodoWrite

**What it does:** Creates a task list to track progress on a complex multi-step task.

**When Claude uses it:** When working on a large task that involves many steps, Claude creates tasks to track what has been done and what still needs doing. This helps Claude stay organised and helps you follow progress.

**Example:**
```
Claude working on a refactor might create:
[ ] Read and understand current code structure
[x] Rename functions to follow Go conventions
[ ] Add error handling
[ ] Write tests
[ ] Update documentation
```

**What to know:**
- Tasks are only for the current session — they are not saved between sessions
- You can ask Claude to show its current task list: "show me your task list"
- For work that needs to persist between sessions, use the memory system

---

## Skill

**What it does:** Loads and executes a skill — a pre-written set of instructions saved in a file.

**When Claude uses it:** When you type a slash command like `/commit` or `/code-review`, or when a keyword in your message triggers an automatic skill invocation.

**Example:**
```
You: /commit
Claude: [loads the commit skill instructions]
Claude: [follows the skill's step-by-step process to create a proper git commit]
```

**What to know:**
- See `04_skills.md` for a complete guide to skills
- Skills often use other tools (Bash, Read, Agent) — the skill is the instruction, the tools do the work

---

## How Claude decides which tool to use

Claude reads your message and reasons about what actions are needed to help you. It follows these general principles:

1. **Read before acting** — Claude reads relevant files before editing them
2. **Search before reading** — Claude uses Glob or Grep to find relevant files before reading all of them
3. **Edit over Write** — for existing files, Edit is safer than Write
4. **Ask permission for Bash** — running commands has side effects, so Claude is careful
5. **Delegate large tasks** — if a task has independent parts, Claude uses agents

You can always guide Claude: "use Grep to find X" or "do not run any Bash commands, just show me what you would run".

---

## Permissions and tools

Not all tools are equal in terms of risk:

| Tool | Risk level | Default behaviour |
|------|-----------|-------------------|
| Read | Very low | Runs without asking |
| Glob, Grep | Very low | Runs without asking |
| Write, Edit | Low-Medium | May ask depending on mode |
| WebFetch, WebSearch | Low | Runs without asking |
| Bash | Medium-High | Asks before running |
| Agent | Medium | Asks before launching |

You can customise this — allow specific Bash commands automatically, or require approval for all file edits. See `08_permissions_and_settings.md`.

---

## Common Pitfalls

### 1. Claude reads a huge file and fills the context
If your project has very large generated files (like `go.sum`, minified JS, binary data), Claude may accidentally read them and fill the context window. You can tell Claude: "do not read go.sum or any minified files".

### 2. Bash commands with side effects run automatically
If you have set a permissive permission mode, Claude might run commands that change state (push to git, modify a database) without asking. Be careful with `bypassPermissions` mode.

### 3. Write overwrites a file you wanted to keep
Always use `Edit` for existing files. If you ask Claude to "update" or "add to" a file, it should use Edit. If it uses Write, the original content is gone. Use git to recover it.

### 4. WebFetch fails on JavaScript-heavy pages
Many modern documentation sites (like React docs, some API docs) load content via JavaScript. WebFetch cannot see that content. If WebFetch returns empty or useless content, the page is probably JavaScript-rendered.

### 5. Grep matches too broadly
Searching for a short variable name like `id` will match thousands of lines. Make your Grep patterns specific: search for `getUserById` not just `id`.
