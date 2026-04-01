# oh-my-claudecode (OMC)

oh-my-claudecode is an open-source plugin that adds powerful multi-agent workflows, specialised agents, extra skills, and helpful tools on top of Claude Code's base functionality.

If Claude Code is a good car, OMC is the upgrade package — better engine, more features, same vehicle.

---

## What is oh-my-claudecode?

OMC is a plugin you install on top of Claude Code. It adds:

- **20+ specialised agent types** — each optimised for a specific kind of work
- **30+ ready-to-use skills** — complex workflows you can invoke with a single command
- **An MCP server** — extra tools for notepad, state management, LSP navigation, code search, and more
- **Smart hooks** — session management, context injection, HUD display
- **Model routing rules** — automatically uses the right Claude model for each type of task

*If Claude Code is like oh-my-zsh for your terminal — a base tool with plugins and themes — then OMC is like installing the most popular plugin pack for oh-my-zsh.*

---

## How to install OMC

```bash
omc setup
```

Or inside Claude Code:
```
/oh-my-claudecode:omc-setup
```

To update to the latest version:
```bash
omc update
```

To check if everything is working:
```
/oh-my-claudecode:omc-doctor
```

---

## Specialised agent types

OMC adds many specialised agent types. Each one has been configured with specific instructions, the right model, and the right tools for its purpose.

### For implementation work

#### `executor`
The workhorse. Implements code changes — new features, bug fixes, refactors.

*When to use:* Any time you need code written or changed.
*Model tip:* Use `model: "opus"` for complex or architectural changes. Sonnet is fine for most things.

```
"Use an executor agent to implement the pagination feature in the users endpoint"
```

### For investigation and analysis

#### `debugger`
Finds the root cause of bugs. Does not just fix the symptom — traces the actual cause.

*When to use:* When you have an error and do not understand why it happens.

#### `tracer`
More advanced than debugger. Forms **multiple competing hypotheses** about what might be causing an issue, then tests each one with evidence. Good for hard-to-reproduce bugs.

*When to use:* Mysterious bugs, intermittent failures, performance issues.

#### `architect`
Analyses high-level design and structure. Read-only — does not write code. Uses Opus.

*When to use:* Before starting a large feature, when you need a second opinion on a design decision, when you want to understand how a system is structured.

### For quality and review

#### `code-reviewer`
Reviews code for bugs, logic errors, SOLID principles, performance, and style.

*When to use:* Before merging a PR, after finishing a feature.

#### `security-reviewer`
Specifically looks for security vulnerabilities — injection attacks, authentication issues, exposed secrets, unsafe patterns.

*When to use:* Before deploying, for any authentication/authorisation code, when handling sensitive data.

#### `verifier`
Checks that work is actually complete and correct. Does not trust claims — looks for evidence.

*When to use:* After an executor agent says "done". Never trust "done" without verification.

#### `critic`
Challenges plans and code with structured scepticism. Finds weaknesses before you commit to them.

*When to use:* Before starting a big implementation, to stress-test your approach.

### For testing

#### `test-engineer`
Writes unit tests, integration tests, e2e tests. Fixes flaky tests.

*When to use:* When you need tests written or improved.

### For documentation and writing

#### `writer`
Creates technical documentation — README files, API docs, inline comments.

*When to use:* Any time you need well-written explanations of your code.

*Model:* Haiku (fast, good enough for most documentation).

### For planning and requirements

#### `planner`
Helps create a detailed implementation plan through an interview process. Asks the right questions before proposing a plan.

*When to use:* Before starting a complex feature when you are not sure of the approach.

#### `analyst`
Clarifies requirements and analyses what needs to be built before any code is written.

*When to use:* When requirements are vague or incomplete.

### For design

#### `designer`
UI/UX design work — layouts, component structure, visual design decisions.

*When to use:* Frontend and interface work.

---

## Key skills

OMC skills are invoked with `/skill-name` or triggered automatically by keywords.

### Autonomous execution skills

#### `/autopilot`
Give it a goal, it executes everything from start to finish autonomously.

```
/autopilot implement a rate limiter for the API with Redis backend
```

It plans, implements, tests, and verifies — without you having to manage the process.

#### `/ultrawork`
Parallel execution engine. Breaks your task into independent subtasks and runs them all simultaneously.

```
/ultrawork write complete test coverage for all 12 endpoints in the API
```

*Trigger keyword:* `"ulw"`

#### `/ralph`
Runs in a self-correcting loop: do the task → verify the result → if not correct, fix it → repeat until verified complete.

*Use when:* You want Claude to keep trying until it actually works, not just until it thinks it works.

*Trigger keyword:* `"ralph"`

### Team coordination

#### `/team`
Coordinates N agents working from a shared task list. Like a sprint — agents pick up tasks, complete them, mark them done, pick up the next task.

```
/team 5    ← 5 agents working in parallel from a shared task list
```

### Analysis and investigation

#### `/trace`
Orchestrates multiple tracer agents in parallel, each investigating a different hypothesis about a bug. Returns the most likely cause with supporting evidence.

#### `/deep-interview`
Before writing any code, conducts a structured interview to fully understand your requirements. Asks clarifying questions, identifies edge cases, confirms assumptions.

*Use when:* The task is complex and you want to make sure Claude understands what you actually want before it starts.

### Code quality

#### `/code-review`
Full code review for a PR or branch. Launches parallel specialist agents:
- One checks CLAUDE.md compliance
- One looks for obvious bugs
- One checks git history for related issues
- One reads previous PRs that touched the same files
- One verifies code comments are respected

Then scores each issue and filters out likely false positives.

#### `/simplify`
Reviews recently changed code and removes unnecessary complexity — over-abstraction, redundant code, unused parameters.

#### `/ai-slop-cleaner`
Removes AI-generated over-engineering from code. If a previous AI session added excessive abstractions, unnecessary interfaces, or bloated code, this skill cleans it up.

*Trigger keywords:* `"deslop"`, `"anti-slop"`

### Planning and commits

#### `/plan`
Strategic planning consultation — helps you think through a complex task before doing it.

#### `/commit`
Creates a git commit with a properly formatted message following good commit message conventions.

---

## OMC MCP tools

OMC adds its own MCP server with tools designed for agent workflows:

### Notepad tools
A scratchpad where Claude can write working notes during complex tasks — things that are too detailed for the conversation but need to be tracked.

```
notepad_write_working  ← temporary working notes
notepad_write_priority ← important things to remember
notepad_write_manual   ← manually written permanent notes
notepad_read           ← read the notepad
notepad_prune          ← clean up old notes
```

### State tools
Persistent state that survives between agent calls within a session.

```
state_write   ← save a value
state_read    ← read a value
state_get_status ← see all current state
```

### LSP tools (Language Server Protocol)
These tools give Claude the same code intelligence your editor has:

```
lsp_goto_definition    ← jump to where a function/type is defined
lsp_find_references    ← find all places a symbol is used
lsp_diagnostics        ← get compiler errors and warnings for a file
lsp_rename             ← safely rename a symbol across the entire codebase
lsp_hover              ← get type information for a symbol
lsp_document_symbols   ← list all symbols in a file
lsp_workspace_symbols  ← search for symbols across the whole project
```

*These are extremely valuable for large codebases — much faster and more accurate than text search.*

### AST grep tools
Structural code search — searches and modifies code based on its structure, not just text patterns.

```
ast_grep_search   ← find code patterns structurally
ast_grep_replace  ← refactor code structurally
```

The difference from Grep: `ast_grep_search "function calls with 3 arguments"` finds exactly that — not just lines containing "3" or "arguments".

### Python REPL
Run Python code directly — useful for calculations, data transformation, quick scripting.

```
python_repl   ← execute Python code and see results
```

### Session search
Search through past Claude Code sessions.

```
session_search ← find previous conversations about a topic
```

---

## The orchestration philosophy

OMC is designed around a set of principles for how to work well with AI:

### Delegate, do not do everything yourself
If a task is specialised, use the right specialist. Do not use a general agent for security review when a security-reviewer agent is better.

### Verify before claiming done
Never trust "I finished" without evidence. Always use a verifier agent, or at minimum check the output yourself.

### Author and reviewer are separate
The agent that writes code should not also be the agent that approves it. Use separate passes: executor writes, code-reviewer reviews. Never self-approve.

### Match the model to the task
- Haiku for fast, simple tasks (file search, quick lookups)
- Sonnet for most implementation work
- Opus for architecture, deep analysis, security review

Using Opus for everything is slow and expensive. Using Haiku for everything produces poor results. Match the tool to the job.

### Run independent things in parallel
If tasks do not depend on each other, run them at the same time. This is the main reason OMC dramatically reduces the time for complex tasks.

---

## Keyword triggers

OMC watches your messages for specific words and automatically invokes the right skill:

| Keyword | Triggers |
|---------|---------|
| `autopilot` | `/autopilot` |
| `ralph` | `/ralph` |
| `ulw` | `/ultrawork` |
| `ccg` | `/ccg` (Claude + Codex + Gemini) |
| `ralplan` | `/ralplan` (consensus planning) |
| `deep interview` | `/deep-interview` |
| `deslop` or `anti-slop` | `/ai-slop-cleaner` |
| `cancelomc` | `/cancel` (stops active modes) |

You do not need to remember the exact skill name — just use the keyword naturally in your message.

---

## Getting help with OMC

```
/oh-my-claudecode:omc-doctor    ← diagnose and fix installation issues
/oh-my-claudecode:omc-reference ← full agent and skill catalog
omc update                      ← update to latest version
```

---

## Common Pitfalls

### 1. Using Opus for every agent
Opus is powerful but slow and expensive. Use Sonnet for most agents, and Opus only for architect, security-reviewer, and complex executor tasks.

### 2. Forgetting to verify after executor agents
The executor agent does its best, but it can make mistakes. Always follow with a verifier agent, or at minimum read the diff carefully yourself.

### 3. Launching dependent agents in parallel
If Agent 2 needs Agent 1's output, you cannot run them simultaneously. Always check: "does this agent need results from another agent?" before running in parallel.

### 4. Not using /deep-interview for complex tasks
If you go straight to `/autopilot` with a vague task description, the result will be vague. For complex features, use `/deep-interview` first to make sure Claude (and you) understand exactly what needs to be done.

### 5. Using /ralph when the task is simple
`/ralph` runs in a loop until verified complete. For a simple task, this is overkill — it adds time and cost. Use ralph for tasks where you genuinely need to ensure correctness, like a complex algorithm or a security-critical feature.

### 6. Ignoring the verifier after a long autonomous run
After `/autopilot` or `/ultrawork` finishes, it is tempting to just trust the result. Do not. Run a verifier agent or review the changes yourself. Autonomous execution can introduce subtle issues.
