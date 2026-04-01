# Claude Code Memory

By default, Claude forgets everything when a session ends. The memory system solves this problem by saving important information to files on your computer.

---

## The memory problem

Every time you start a new Claude Code session, Claude starts fresh. It does not remember:
- Who you are
- What project you are working on
- Your preferences and working style
- Decisions you made in past sessions
- Context about ongoing work

*It is like working with a colleague who has amnesia. Every morning you walk in, they say "Hello, nice to meet you. What are we working on?" You have to re-explain everything from scratch.*

This is frustrating when you work on the same project for weeks. You find yourself repeating: "I am a Go developer, I prefer short explanations, we are building a REST API, we use the repository pattern, don't add docstrings to functions I didn't change..."

The memory system solves this.

---

## How the memory system works

Claude can read and write small markdown files to a special directory on your computer. These files persist between sessions. At the start of each session, Claude reads a summary file called `MEMORY.md` to know what memory files exist and what they contain.

*Think of it like a desk with a filing cabinet. On the desk, there is a sticky note (`MEMORY.md`) that lists all the folders in the cabinet and what each one contains. When Claude starts work, it reads the sticky note. If it needs more detail about something, it opens the relevant folder.*

---

## MEMORY.md — the index file

`MEMORY.md` is a short file (maximum 200 lines) that acts as a table of contents for all your memory files. Claude reads it automatically at the start of every session.

Each line in `MEMORY.md` points to a memory file and gives a one-line summary:

```markdown
- [user_profile.md](user_profile.md) — Go developer, 10 years experience, new to React, prefers short answers
- [feedback_style.md](feedback_style.md) — Don't add docstrings to unchanged code, don't summarise at end of response
- [project_api.md](project_api.md) — Building REST API for logistics company, launch date 2026-06-01
- [reference_tools.md](reference_tools.md) — Bugs tracked in Linear project BACKEND, staging at staging.myapp.com
```

Claude reads this index and knows which memory files exist. It loads the ones that are relevant to what you are asking about.

**Important:** MEMORY.md is only an index — it contains short summaries, not the full memory content. The full details live in the individual memory files.

---

## The four types of memory

There are four categories of things worth remembering. Each has a different purpose:

### 1. user — Who you are

Information about you: your role, your experience level, your preferences, how you like to work.

**Example memory file:**

```markdown
---
name: user_profile
description: Who the user is — role, experience, communication preferences
type: user
---

The user is a backend developer from Spain with 8 years of experience in Go.
They are learning React for the first time and appreciate explanations that
connect React concepts to Go equivalents.

They prefer:
- Short, direct answers without preamble
- Code examples over long explanations
- Being told when something is a bad idea, even if they asked for it
```

**When Claude saves user memory:** When you say "I'm a Go developer" or "I prefer short answers" or "I'm new to Kubernetes".

### 2. feedback — How Claude should behave

Rules for Claude based on things that worked well or badly. This is the most valuable type of memory — it stops Claude from repeating the same mistakes.

**Example memory file:**

```markdown
---
name: feedback_style
description: How Claude should write responses and handle code changes
type: feedback
---

Don't add docstrings, comments, or type annotations to code you didn't change.
**Why:** The user finds this patronising and it creates noisy diffs.
**How to apply:** Only document code that was part of the requested change.

---

Don't summarise what you just did at the end of responses.
**Why:** The user can read the diff and finds summaries repetitive.
**How to apply:** End responses with the last piece of useful content, no trailing summary.
```

**When Claude saves feedback memory:** When you say "don't do that", "stop adding X", "I told you not to Y", or when you confirm something worked well ("yes exactly, keep doing that").

### 3. project — Ongoing work context

Information about the current project: goals, decisions, deadlines, architecture choices.

**Example memory file:**

```markdown
---
name: project_current
description: Current project state — REST API for logistics platform
type: project
---

Building a REST API for a logistics company (client: Transportes García S.L.)

Architecture decisions:
- Repository pattern for database access
- JWT authentication with 24h expiry
- PostgreSQL database (deployed on Railway)
- No ORM — raw SQL with sqlx

Current focus: implementing the shipment tracking endpoints.

Launch date: 2026-06-01
**Why:** Client demo scheduled for that date, non-negotiable.
**How to apply:** Prioritise working features over code quality until launch.
```

**When Claude saves project memory:** When you say "we decided to use X", "the deadline is Y", "the reason we are doing this is Z".

### 4. reference — Where to find things

Pointers to external resources — links, tool names, channels, dashboards.

**Example memory file:**

```markdown
---
name: reference_tools
description: Where to find external resources for this project
type: reference
---

- Bug tracking: Linear project "LOGISTICS-API"
- Staging environment: staging.transportes.com (password in 1Password vault "Work")
- Production monitoring: Grafana at grafana.transportes.com/d/api-latency
- Team Slack channel: #logistics-api-dev
- Design mockups: Figma at [link in team Slack pinned messages]
```

**When Claude saves reference memory:** When you say "our bugs are tracked in X" or "the staging server is at Y".

---

## Memory file format

Every memory file follows this exact format:

```markdown
---
name: short_name_no_spaces
description: One-line description — this is what appears in MEMORY.md
type: user | feedback | project | reference
---

The actual content of the memory goes here.
Write it in plain prose or use bullet points.
Be specific enough to be useful, but not so long that it wastes context.
```

The section between the two `---` lines is called **frontmatter** (YAML format). The content below the second `---` is the actual memory.

---

## Where memory files live

Memory files are stored in a directory specific to your project:

```
~/.claude/projects/<encoded-project-path>/memory/
```

For example, if your project is at `/Users/jredondo/github/my-api`, the memory files live at:
```
~/.claude/projects/-Users-jredondo-github-my-api/memory/
```

Each project has its own memory directory. Memory from one project does not bleed into another.

---

## How to ask Claude to remember something

Just tell it:

```
"Remember that I prefer Go errors to be wrapped with context using fmt.Errorf"

"Save to memory: we decided not to use generics in this project because
the team is not comfortable with them yet"

"Remember that bugs are tracked in Jira project MYAPP"
```

Claude will create or update the appropriate memory file.

---

## How to ask Claude to forget something

```
"Forget that I prefer long explanations — actually I prefer short ones"

"Remove the memory about the old deployment process — we switched to GitHub Actions"
```

Claude will find and delete or update the relevant memory entry.

---

## What NOT to save in memory

Memory is for information that is **not already in the code** and that is **useful in future sessions**. Do not save:

| Do NOT save | Why |
|-------------|-----|
| Code patterns and conventions | Already in the code and CLAUDE.md |
| Git history | Use `git log` — it is always up to date |
| Debugging solutions | The fix is in the code; the commit message has the context |
| Temporary task state | Use tasks for in-session work, not memory |
| Everything | Too much memory is as bad as no memory |

**The test:** Ask yourself — *"Will this information still be useful and accurate in 3 months?"* If yes, save it. If no, do not bother.

---

## Memory vs CLAUDE.md

These two often get confused. Here is the difference:

| | CLAUDE.md | Memory |
|--|-----------|--------|
| **What goes in it** | Project rules, architecture, team conventions | Personal preferences, evolving context, decisions |
| **Who writes it** | You (manually) | Claude (automatically, when asked) |
| **Changes how often** | Rarely — stable rules | More often — evolving context |
| **Committed to git?** | Usually yes (shared with team) | No (personal to you) |
| **Example** | "Always use the repository pattern" | "I prefer short answers" |

**Simple rule:** CLAUDE.md is the employee handbook (stable rules for everyone). Memory is your personal notes about your working relationship with Claude.

---

## Memory vs Tasks

| | Memory | Tasks |
|--|--------|-------|
| **Purpose** | Information useful across sessions | Tracking work in the current session |
| **Persists** | Between sessions (days, weeks) | Only during the current session |
| **Example** | "User prefers short answers" | "[ ] Write tests for auth module" |

After a task is done and the session ends, you do not need to remember "we wrote tests for auth" — those tests are in the code. The task served its purpose and can be forgotten.

---

## Creating memory files manually

Claude can create and update memory files for you automatically. But you can also write them yourself — it is just a markdown file with frontmatter. This is useful when you want to set up memory for a new project before you even start working.

### Step 1 — Create the memory directory

```bash
mkdir -p ~/.claude/projects/-Users-jredondo-github-my-project/memory
```

The directory name is your project path with `/` replaced by `-`. For a project at `/Users/jredondo/github/my-project`, the memory directory is:

```
~/.claude/projects/-Users-jredondo-github-my-project/memory/
```

### Step 2 — Create a memory file

Create any `.md` file in that directory. The name is up to you — use something descriptive:

```bash
touch ~/.claude/projects/-Users-jredondo-github-my-project/memory/user_profile.md
```

Then write it with this exact format:

```markdown
---
name: user_profile
description: Who the user is — role, experience level, preferences
type: user
---

Backend developer from Spain, 8 years of Go experience, learning React for the first time.

Preferences:
- Short, direct answers — no preamble
- Code examples over long explanations
- Spanish analogies are welcome when they help
- Point out bad ideas even when asked to implement them
```

### Step 3 — Update MEMORY.md

Create or update the `MEMORY.md` index file in the same memory directory:

```bash
touch ~/.claude/projects/-Users-jredondo-github-my-project/memory/MEMORY.md
```

Add one line per memory file:

```markdown
- [user_profile.md](user_profile.md) — Go developer, 8yrs exp, new to React, prefers short answers
- [feedback_style.md](feedback_style.md) — No docstrings on unchanged code, no trailing summaries
- [project_api.md](project_api.md) — REST API for logistics platform, launch 2026-06-01
```

Keep each line under 150 characters. Claude reads the whole `MEMORY.md` at every session start — short lines mean less token usage.

### A complete example — setting up memory from scratch

Imagine you are starting a new project. Before writing any code, you set up memory so Claude knows the context from day one:

**`memory/user_profile.md`**
```markdown
---
name: user_profile
description: Developer profile and preferences
type: user
---

Go developer, 8 years experience. New to this codebase (joined 2026-04-01).
Prefers short responses. Comfortable with concurrency and performance topics.
Not familiar with the payment integration code yet.
```

**`memory/feedback_code.md`**
```markdown
---
name: feedback_code
description: Rules for how Claude should write and review code in this project
type: feedback
---

Do not add comments, docstrings, or type annotations to code that was not part of the requested change.
**Why:** Creates noisy diffs and feels patronising.
**How to apply:** Touch only what was asked. Leave surrounding code exactly as it was.

---

Do not suggest refactoring code outside the scope of the task.
**Why:** Scope creep during focused bug fixes causes regressions.
**How to apply:** If you notice something else that should be improved, mention it but do not change it.
```

**`memory/project_context.md`**
```markdown
---
name: project_context
description: Current project — logistics REST API, architecture, and launch date
type: project
---

Project: REST API for Transportes García S.L.

Architecture:
- Repository pattern (no direct DB calls outside repository layer)
- JWT auth, 24h expiry
- PostgreSQL via sqlx (no ORM)
- Gin web framework

Launch date: 2026-06-01
**Why:** Client demo is that day — non-negotiable deadline.
**How to apply:** Prioritise working features over code quality until launch.
```

**`memory/MEMORY.md`**
```markdown
- [user_profile.md](user_profile.md) — Go dev, 8yrs, new to codebase, prefers short answers
- [feedback_code.md](feedback_code.md) — No docstrings on unchanged code, no scope creep
- [project_context.md](project_context.md) — Logistics REST API, PostgreSQL, launch 2026-06-01
```

Now when you start a new Claude Code session in this project, Claude reads `MEMORY.md`, knows who you are, how to behave, and what the project is — without you having to explain anything.

### Tips for writing good memory files

**Keep descriptions in MEMORY.md specific and scannable.** Claude uses the description to decide which files to load. A good description: `"Go dev, prefers short answers, new to React"`. A bad description: `"user info"`.

**Use the `**Why:**` and `**How to apply:**` pattern for feedback memories.** This helps Claude understand not just the rule but when and why to apply it — which is important for edge cases.

**One topic per file.** Do not put your user profile, project context, and feedback all in one file. Separate them so Claude can load only what is relevant for each task.

**Review memory every few weeks.** Things change. Deadlines pass, tech choices shift, your experience level grows. Old memory that contradicts the current reality confuses Claude. Update or delete stale entries.

---

## Common Pitfalls

### 1. Saving too much
If you save every detail to memory, Claude's context fills up reading memory files and there is no space for actual work. Save only what is genuinely useful across sessions.

### 2. Saving code patterns
"Always use `errors.Wrap` instead of `fmt.Errorf`" belongs in CLAUDE.md, not memory. Code conventions are for the project, not for your personal memory. Put them in CLAUDE.md so the whole team benefits.

### 3. Stale memory
Memory can become outdated. If you switched from PostgreSQL to MongoDB, but the memory says "we use PostgreSQL", Claude will be confused. Review and update memory when things change.

### 4. Confusing memory with tasks
Saying "remember to add tests for the auth module" creates a memory entry, but that is not really memory — that is a task. Use the task system for in-session work tracking, and memory for durable knowledge.

### 5. Not trusting your own memory
Claude verifies memory before acting on it. If a memory says "file X exists at path Y", Claude checks the file actually exists before recommending it. Memories can become stale — Claude treats them as hints, not facts, and verifies them.
