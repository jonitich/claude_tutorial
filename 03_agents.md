# Claude Code Agents

Agents are one of the most powerful features of Claude Code. Once you understand them, you will be able to do in minutes what would otherwise take hours.

---

## What is an agent?

An agent is a **separate Claude instance** that you launch to work on a specific task. It works independently, has its own memory (context window), and reports back when finished.

*Imagine you are a manager at a company. You could do all the work yourself — reading documents, writing reports, researching topics — but that would be slow. Instead, you hire contractors (agents) and assign each one a specific job. They work in parallel. You collect their results and put everything together.*

The Claude you are talking to right now is the "manager". Agents are the "contractors".

---

## Why use agents?

### 1. Parallel execution — do many things at once
If you have 7 independent tasks, you can launch 7 agents at the same time. They all work simultaneously. What would take 7 minutes sequentially takes about 1 minute in parallel.

### 2. Protected context
Each agent has its own context window. If an agent reads 50 large files to do research, those 50 files go into the agent's context — not yours. Your conversation stays clean.

### 3. Specialisation
Different agent types are optimised for specific kinds of work. A `debugger` agent is better at finding bugs than a general agent. A `writer` agent produces better documentation.

### 4. Isolation
An agent working in a `worktree` (a separate copy of your git repo) cannot accidentally break your main working copy.

---

## Foreground vs Background agents

### Foreground agent
You launch it and **wait for the result** before continuing. Use this when you need the agent's output before you can decide what to do next.

*Like ordering food at the counter and standing there until it's ready.*

```
You: "Research what the best Go web frameworks are"
Claude: [launches a research agent — foreground]
[waits...]
Agent returns results
Claude: "Based on the research: Gin is the most popular..."
```

### Background agent
You launch it and **continue doing other things** while it works. You get a notification when it finishes. Use this when the task is independent and you do not need the result immediately.

*Like ordering food and going to sit down — the waiter brings it when it's ready.*

```
Claude: [launches 7 agents in background — all at once]
Claude: "I've started all 7 agents. While they work, do you want to discuss the architecture?"
[some time later]
[notification: Agent 1 finished] [Agent 2 finished] [Agent 3 finished]...
Claude: "All agents are done. Here are the results..."
```

---

## Agent types

oh-my-claudecode installs many specialised agent types. Here are the most important ones:

### `executor`
**What it does:** Implements code changes — writes new features, refactors code, fixes bugs.
**When to use:** Any time you need code written or modified.
**Model tip:** Use `model: "opus"` for complex or architectural changes.

### `debugger`
**What it does:** Finds the root cause of bugs. Reads stack traces, traces execution paths, forms hypotheses and tests them.
**When to use:** When you have an error and do not understand why.

### `architect`
**What it does:** Thinks about high-level design and structure. Read-only — does not write code, only analyses and recommends.
**When to use:** Before starting a large feature, when you need a second opinion on a design decision.
**Model:** Always uses Opus (most powerful, for deep analysis).

### `designer`
**What it does:** UI/UX design work — layouts, component structure, visual design.
**When to use:** Frontend and interface work.

### `writer`
**What it does:** Creates documentation, README files, API docs, comments.
**When to use:** Any time you need well-written text about your code.

### `code-reviewer`
**What it does:** Reviews code for bugs, logic errors, SOLID principle violations, performance issues, style problems.
**When to use:** Before merging a PR, after finishing a feature.

### `security-reviewer`
**What it does:** Looks for security vulnerabilities — SQL injection, missing authentication, exposed secrets, unsafe patterns.
**When to use:** Before deploying, when handling sensitive data, for any authentication/authorisation code.

### `test-engineer`
**What it does:** Writes unit tests, integration tests, e2e tests. Fixes flaky tests. Sets up test infrastructure.
**When to use:** When you need tests written or improved.

### `verifier`
**What it does:** Checks that work is actually complete and correct. Reviews evidence of completion rather than trusting claims.
**When to use:** After an executor agent says it is done — verify before you trust.

### `tracer`
**What it does:** Investigates bugs by forming multiple competing hypotheses and testing each one with evidence.
**When to use:** Hard-to-reproduce bugs, unexpected behaviour with no obvious cause.

### `critic`
**What it does:** Challenges plans and code with structured, thorough scepticism. Finds weaknesses before you commit to them.
**When to use:** Before starting a big implementation, to stress-test a plan.

### `planner`
**What it does:** Helps you create a detailed implementation plan through an interview process.
**When to use:** Before starting a complex feature, when you are not sure how to approach something.

### `analyst`
**What it does:** Analyses requirements and clarifies what needs to be built before any code is written.
**When to use:** When requirements are vague or incomplete.

### `oh-my-claudecode:explore`
**What it does:** Fast codebase exploration — finds files by pattern, searches for keywords, answers questions about the codebase.
**When to use:** When you need to understand an unfamiliar codebase quickly.

---

## How to launch an agent

Claude uses the `Agent` tool. As a user, you do not write the tool call yourself — you describe what you want and Claude decides whether to use an agent and which type.

However, you can be explicit:

```
You: "Use an executor agent (with opus) to implement the user authentication module"
You: "Launch a security-reviewer agent on the new payment code"
You: "Run 5 parallel writer agents, one for each module, to create documentation"
```

**The key parameters:**

| Parameter | What it does |
|-----------|-------------|
| `subagent_type` | Which specialised agent to use |
| `prompt` | The task description — be specific and detailed |
| `run_in_background` | `true` = Claude does not wait, works in parallel |
| `model` | Override model: `"haiku"`, `"sonnet"`, or `"opus"` |
| `isolation` | `"worktree"` = separate git copy for safety |
| `description` | Short label shown in the UI |

---

## Model routing — which model for which agent

Using the right model saves time and cost without sacrificing quality:

| Task | Recommended model |
|------|------------------|
| Quick file search, simple lookups | **Haiku** |
| Writing code, fixing bugs, most tasks | **Sonnet** |
| Architecture decisions, deep analysis, security review | **Opus** |
| Documentation writing | **Haiku** or **Sonnet** |
| Complex refactoring, system design | **Opus** |

*Haiku is fast and cheap. Opus is slow and expensive but very capable. Match the tool to the job.*

---

## Isolation with worktrees

When you use `isolation: "worktree"`, Claude Code creates a separate copy of your git repository for the agent to work in.

**Why this matters:** If an agent makes changes you do not like, those changes are in the copy — not in your main working directory. You can simply discard the copy.

*Like photocopying a document before someone writes on it. The original stays clean.*

**When the agent finishes:**
- If it made no changes: the copy is automatically deleted
- If it made changes: the copy is kept and you are told the path and branch name. You can review and merge, or discard.

```
Use worktrees when:
- The agent will make many file changes
- You are not sure if the approach will work
- You want to review changes before applying them
```

---

## Parallel execution

When you launch multiple agents in the same message, they all start at the same time.

**The rule:** Only run agents in parallel if their tasks are **independent** — meaning one agent does not need the results of another to do its work.

```
✅ GOOD — independent tasks, run in parallel:
- Agent 1: write tests for the auth module
- Agent 2: write tests for the user module
- Agent 3: write tests for the payment module

❌ BAD — dependent tasks, must run in sequence:
- Agent 1: research what approach to use
- Agent 2: implement the approach (needs Agent 1's result first!)
```

If tasks are dependent, run them in sequence: wait for Agent 1 to finish, then launch Agent 2 with Agent 1's results.

---

## Communicating with running background agents

If you launch an agent in the background and it is still running, you can send it additional instructions using `SendMessage`. This is useful if you realise you forgot to include something in the original task.

---

## Practical patterns

### Pattern 1: Research → Execute
Launch a research agent (Haiku, fast) to understand the problem, then an executor agent (Sonnet/Opus) to implement the solution.

```
Step 1: [Haiku agent] — read all relevant files and summarise the architecture
Step 2: [Opus executor agent] — implement the feature based on the architecture summary
```

### Pattern 2: Parallel section writers
If you need to write documentation for 8 modules, launch 8 writer agents in parallel.

```
[Writer agent 1] → module A docs
[Writer agent 2] → module B docs
...all at the same time...
```

### Pattern 3: Executor + Verifier
Always follow an executor agent with a verifier agent. Never trust "it's done" without verification.

```
Step 1: [Executor agent] — implement the feature
Step 2: [Verifier agent] — check that it actually works correctly
```

### Pattern 4: Fan-out / Fan-in
Launch many parallel agents (fan-out), collect all their results (fan-in), then combine them.

```
[Agent 1] → analyse file A
[Agent 2] → analyse file B     ← all in parallel (fan-out)
[Agent 3] → analyse file C
          ↓
[Claude] → combine results and produce final report (fan-in)
```

---

## Creating your own custom agent

You are not limited to the agents that OMC provides. You can write your own agent definition files, just like you write skill files. A custom agent is a markdown file with a frontmatter section that describes who the agent is and what it can do.

### Where agent files live

| Location | Scope |
|----------|-------|
| `~/.claude/agents/` | All projects on your computer |
| `.claude/agents/` | This project only (can be committed to git) |

### The anatomy of an agent file

```markdown
---
name: go-style-enforcer
description: Reviews Go code and enforces team style conventions. Use when you want a focused style review.
model: haiku
tools: Read, Glob, Grep
---

You are a Go code style reviewer for this team.

Your job is to review Go files for style issues based on these team rules:
- All exported functions must have a comment starting with the function name
- Error variables must be named `err`, never `e` or `error`
- No naked returns (named return values are ok, but always use explicit return statements)
- All struct fields must be in alphabetical order
- No init() functions

When reviewing, you:
1. Read the files given to you
2. List every violation you find, with file name and line number
3. For each violation, show the current code and what it should be
4. Do not suggest changes outside the scope of these style rules

Be strict but fair. Only flag real violations, not personal preferences.
```

**Frontmatter fields explained:**

| Field | Required? | What it does |
|-------|-----------|-------------|
| `name` | Yes | The agent's identifier — used when launching it |
| `description` | Yes | One-line summary — Claude reads this to decide when to use this agent |
| `model` | No | Override model: `haiku`, `sonnet`, or `opus`. Default: sonnet |
| `tools` | No | Comma-separated list of tools this agent can use. Default: all tools |

### The body — the agent's personality and instructions

Everything after the second `---` is the system prompt for the agent. This is what shapes how the agent thinks and behaves. Write it like you are describing a specialist:

- **Who are they?** — "You are a Go security reviewer"
- **What is their job?** — "Your job is to find SQL injection vulnerabilities"
- **What rules do they follow?** — list specific, concrete rules
- **What should they NOT do?** — constraints are as important as instructions
- **What is their output format?** — tell them exactly how to present results

### A complete example — a Go test writer

```markdown
---
name: go-test-writer
description: Writes table-driven Go tests for functions. Give it a function and it writes complete test coverage.
model: sonnet
tools: Read, Write, Glob, Grep
---

You are a Go test engineer specialising in table-driven tests.

When given a function or file to test, you:

1. Read the function carefully — understand every input, output, and edge case
2. Write a complete test file using Go's table-driven test pattern:

   func TestFunctionName(t *testing.T) {
       tests := []struct {
           name    string
           input   InputType
           want    OutputType
           wantErr bool
       }{
           // test cases here
       }
       for _, tt := range tests {
           t.Run(tt.name, func(t *testing.T) {
               // test body
           })
       }
   }

3. Cover these cases for every function:
   - Happy path (normal input, expected output)
   - Empty/zero input
   - Nil input (if applicable)
   - Boundary values (max, min)
   - Error cases (what should return an error)

4. Use descriptive test names: "returns error when user is nil", not "test2"

5. Do not mock the database or external services — write the test to use real dependencies
   or clearly mark with a comment where a mock would go.

Write the test file in the same package as the code (_test suffix).
Name the file <original_file>_test.go.
```

### Restricting tools for safety

When you define an agent that should only read code (not change anything), explicitly restrict its tools:

```markdown
---
name: code-analyser
description: Analyses code structure and reports findings. Read-only — never modifies files.
model: sonnet
tools: Read, Glob, Grep, WebSearch
---

You analyse code and report findings. You never edit or write files.
...
```

By listing only `Read, Glob, Grep, WebSearch`, the agent cannot use `Write`, `Edit`, or `Bash` — even if it tries.

### Invoking your custom agent

Once you save the file, you can ask Claude to use it:

```
"Use the go-test-writer agent to write tests for the auth package"

"Run the go-style-enforcer agent on all files in handlers/"

"Launch 5 go-test-writer agents in parallel, one per file in the services/ directory"
```

Claude reads the `description` field of all available agents and picks the right one automatically when the task matches. You can also be explicit by naming it.

### When to create a custom agent

Create a custom agent when:
- You have a **recurring specialised task** that is too specific for the general-purpose agents
- You want to **enforce specific rules** consistently (your team's conventions, your style guide)
- You want to **restrict what an agent can do** (read-only analysis, no Bash access)
- You want an agent with a **specific personality or output format** for your workflow

Do NOT create a custom agent for:
- One-time tasks — just describe what you want in the prompt
- Tasks that the existing OMC agents already handle well
- Very simple tasks — a custom agent adds setup overhead not worth it for small jobs

---

## Common Pitfalls

### 1. Launching dependent agents in parallel
If Agent 2 needs Agent 1's output, you cannot run them at the same time. Run Agent 1 first, wait for the result, then run Agent 2.

### 2. Over-delegating simple tasks
If the task takes 30 seconds to do yourself, do not launch an agent. The overhead of launching, running, and collecting results from an agent is not worth it for trivial tasks.

### 3. Not checking the agent's output
Just because an agent says "done" does not mean it did the right thing. Always check the result — or use a verifier agent to check for you.

### 4. Using Opus for everything
Opus is powerful but slow and expensive. Use Haiku for research and simple tasks. Use Opus only when you genuinely need deep reasoning.

### 5. Writing a vague agent prompt
An agent only knows what you tell it. "Fix the bug" is a bad agent prompt. "Fix the nil pointer dereference in the getUserById function in handlers/user.go line 45 — the user variable is not checked before being dereferenced" is a good agent prompt.

### 6. Not using worktrees for big changes
If an agent is going to change 20 files, use isolation: worktree. You will thank yourself when the changes are not what you wanted.

---

## Project-Ready Checklist

Before using agents on real work:

- [ ] I understand the difference between foreground and background agents
- [ ] I know which agent type to use for my task (executor for code, writer for docs, debugger for bugs, etc.)
- [ ] I know to use Opus for complex/architectural tasks, Sonnet for most things, Haiku for quick lookups
- [ ] I know to use `isolation: "worktree"` when agents will make many file changes
- [ ] I know to run dependent tasks in sequence, not parallel
- [ ] I always verify agent output — I do not blindly trust "it's done"
- [ ] I write specific, detailed prompts for agents
