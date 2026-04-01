# Claude Code Skills

Skills are one of the most useful features of Claude Code. Once you understand them, you will use them all the time.

---

## Table of Contents

1. [What is a skill?](#what-is-a-skill)
2. [Skills vs Agents](#skills-vs-agents)
3. [How to invoke a skill](#how-to-invoke-a-skill)
4. [Progressive disclosure — how skills save memory](#progressive-disclosure)
5. [Invocation modes](#invocation-modes)
6. [Where skills live on your computer](#where-skills-live)
7. [The anatomy of a skill file](#the-anatomy-of-a-skill-file)
8. [oh-my-claudecode skills](#oh-my-claudecode-skills)
9. [Creating your own skill](#creating-your-own-skill)
10. [When to create a skill](#when-to-create-a-skill)
11. [Common Pitfalls](#common-pitfalls)

---

## What is a skill?

A skill is a **reusable set of instructions saved in a file**. When you invoke a skill, Claude reads that file and follows the instructions inside it.

Think of it like this: every time you need to bake a cake, you do not invent the recipe from zero. You have a recipe card that tells you exactly what to do. You pick up the card, follow it, and the cake comes out the same way every time.

*A skill is that recipe card. The card lives on your computer as a `.md` file. When you say `/bake-cake`, Claude picks up the card and follows it.*

Skills are useful for anything you do more than once:
- Code reviews
- Creating commits with a specific format
- Writing documentation
- Deploying to a server
- Refactoring code following your team's rules

---

## Skills vs Agents

This confuses many people at first. Here is the clearest way to understand the difference:

| | Skill | Agent |
|--|-------|-------|
| What is it? | A text file with instructions | A separate Claude process |
| Where does it run? | In **this** conversation | In its **own** separate conversation |
| Who follows the instructions? | Claude (you, right now) | A different Claude instance |
| Can it run in the background? | No | Yes |

A skill is **what Claude reads**. An agent is **who does the work**.

The important thing to understand: **a skill can tell Claude to launch agents**. When you invoke the `/ultrawork` skill, the skill's instructions say "launch 10 agents in parallel and do X, Y, Z". The skill is the plan. The agents are the workers.

*The skill is the football playbook. The agents are the players running the plays.*

---

## How to invoke a skill

There are three ways to trigger a skill:

### 1. You type the slash command

```
/commit
/code-review
/simplify
```

You type the name, Claude loads the skill file, and follows the instructions.

### 2. Claude detects a keyword automatically

Some skills are configured to trigger when Claude sees a specific word in your message. For example, oh-my-claudecode sets up these keyword triggers:

- You say `"autopilot"` → Claude invokes `/autopilot`
- You say `"ralph"` → Claude invokes `/ralph`
- You say `"ulw"` → Claude invokes `/ultrawork`
- You say `"cancelomc"` → Claude invokes `/cancel`

You do not have to type the slash command — just use the keyword naturally.

### 3. Another skill or process invokes it

Skills can invoke other skills. A complex workflow skill might call several sub-skills as part of its process.

---

## Progressive disclosure

*This is a clever trick to save memory (context space).*

Claude's context window has a limit — it can only hold so much text at once. If you have 30 skills installed and Claude loaded all of them completely at the start of every conversation, that would waste a huge amount of space.

Instead, skills load in **three levels**, only when needed:

```
Level 1 — Metadata (~100 tokens, ALWAYS loaded)
         ↓ only if triggered
Level 2 — Full instructions (under 5,000 tokens, loaded when you invoke the skill)
         ↓ only if needed
Level 3 — Resource files (loaded on demand, no size limit)
```

**Level 1** is just the skill's name, description, and a few settings. Claude reads this for all installed skills at every session start. It is tiny — like reading the titles of books on a shelf.

**Level 2** is the actual instructions. Claude only loads this when you (or a keyword) triggers the skill. It is like opening the book you actually need.

**Level 3** is extra files — templates, reference data, examples. Claude fetches these via Bash commands only when the instructions require them.

*Imagine a library. You always see the book titles (Level 1). When you need a book, you take it off the shelf and read it (Level 2). If the book references an appendix, you go find that appendix (Level 3). You do not carry every book in the library with you all day.*

This design means you can have dozens of skills installed without slowing Claude down.

---

## Invocation modes

Every skill has a `frontmatter` section at the top (explained below). Two settings control who can invoke the skill:

### Default mode
Both **you** and **Claude** can invoke the skill. You can type `/skill-name`, and Claude can also auto-trigger it based on keywords or context.

### `disable-model-invocation: true`
**Only you** can invoke this skill. Claude will never trigger it automatically, even if it detects a relevant keyword. Use this for powerful or destructive skills where you want to stay in control.

```yaml
---
disable-model-invocation: true
---
```

### `user-invocable: false`
**Only Claude** can invoke this skill. It does not appear in your slash command list. Use this for internal sub-skills that are part of a larger workflow — they are not meant to be called directly.

```yaml
---
user-invocable: false
---
```

---

## Where skills live

Skills are stored as `.md` files in specific directories. Claude looks in these locations, in this order:

| Location | Scope | Use case |
|----------|-------|----------|
| `~/.claude/skills/` | All projects on your computer | Personal skills you use everywhere |
| `.claude/skills/` | This project only | Project-specific workflows, shared with your team via git |
| Plugin directories | Depends on plugin | Skills installed by plugins like oh-my-claudecode |

**Priority**: project skills (`.claude/skills/`) override personal skills (`~/.claude/skills/`) if they have the same name. Plugin skills are also available but have lower priority than your own skills.

---

## The anatomy of a skill file

A skill file is a regular markdown file with a special section at the top called **frontmatter**. Frontmatter is written in YAML format (a simple text format for settings) and sits between two lines of `---`.

Here is an example skill file:

```markdown
---
name: daily-standup
description: Generate a daily standup update from recent git commits
allowed-tools: Bash(git log:*), Bash(git diff:*)
disable-model-invocation: true
user-invocable: true
---

Look at the git log for the last 24 hours and generate a standup update.

Format it as:
- **Yesterday**: What was completed (list of commits in plain English)
- **Today**: What is planned next (ask the user if not obvious from context)
- **Blockers**: Any issues or questions

Keep it short — maximum 5 bullet points per section.
Use simple language, no technical jargon.
```

**Frontmatter fields explained:**

| Field | What it does |
|-------|-------------|
| `name` | The name of the skill (used in slash command) |
| `description` | One-line description — shown in the skills list, helps Claude know when to trigger it |
| `allowed-tools` | Which tools this skill is allowed to use. `Bash(git log:*)` means only `git log` commands. |
| `disable-model-invocation` | `true` = only you can invoke it |
| `user-invocable` | `false` = hidden from slash commands, only Claude can trigger it |

**The body** (everything after the second `---`) is the actual instructions Claude will follow when the skill is invoked. Write it like you are explaining a task to a smart assistant.

---

## oh-my-claudecode skills

The oh-my-claudecode (OMC) plugin installs many powerful, ready-to-use skills. Here are the most important ones:

| Skill | What it does |
|-------|-------------|
| `/autopilot` | Give it a goal, it executes everything autonomously from start to finish |
| `/ultrawork` | Runs many tasks in parallel at high speed |
| `/ralph` | Runs in a loop, self-correcting, until the task is verified complete |
| `/team` | Coordinates N agents working from a shared task list |
| `/code-review` | Full code review with parallel specialist agents (bugs, style, history, comments) |
| `/trace` | Investigates bugs using parallel competing hypotheses |
| `/deep-interview` | Clarifies your requirements with questions before writing any code |
| `/plan` | Strategic planning consultation |
| `/commit` | Creates a git commit with a well-formatted message |
| `/simplify` | Removes unnecessary complexity from recently changed code |
| `/ai-slop-cleaner` | Removes over-engineered AI-generated code |

You can see all installed skills by opening the agents dialog in Claude Code or by typing `/` in the prompt.

---

## Creating your own skill

Creating a skill is simple. Here is the step-by-step process:

### Step 1: Decide what the skill should do

Write down in plain language what you want Claude to do every time you invoke this skill. For example: *"Every time I run this skill, I want Claude to check my code for Spanish variable names (I sometimes accidentally write variables in Spanish) and rename them to English."*

### Step 2: Create the skill file

Create a file in `.claude/skills/` (for project-specific) or `~/.claude/skills/` (for all projects):

```bash
mkdir -p .claude/skills
touch .claude/skills/english-vars.md
```

### Step 3: Write the frontmatter and instructions

```markdown
---
name: english-vars
description: Find and rename Spanish variable names to English
allowed-tools: Glob, Grep, Edit
---

Search the codebase for variable names that look like Spanish words.
Common examples: `nombre`, `apellido`, `precio`, `lista`, `usuario`, `contraseña`.

For each Spanish variable name you find:
1. Check if it is a variable, function, or parameter name (not a string value or comment)
2. Suggest a good English name
3. Ask the user to confirm before renaming
4. Use the Edit tool to rename it consistently across all files

Be careful with words that exist in both Spanish and English (like `data`, `map`, `note`).
```

### Step 4: Invoke it

In your next Claude Code session, type:

```
/english-vars
```

Claude will load the skill and follow the instructions.

### Step 5: Iterate

Skills are just text files. If the skill does not behave exactly as you want, edit the instructions and try again. No need to restart anything.

---

## When to create a skill

Create a skill when:

- **You repeat the same workflow** — if you find yourself explaining the same task to Claude more than 2-3 times, make it a skill
- **You have a standard process** — code review steps, deployment checklist, testing workflow
- **Your team has conventions** — onboarding new developers, enforcing code style
- **You want consistency** — the same task done the same way every time
- **The workflow has multiple steps** — complex tasks that are hard to remember and easy to mess up

Do NOT create a skill for:
- One-time tasks
- Tasks that change every time
- Very simple requests (just type them)

---

## Common Pitfalls

### 1. Writing instructions that are too vague
**Bad**: `"Review my code and fix any issues"`
**Good**: `"Review my code for security vulnerabilities. Focus on: SQL injection, missing input validation, and hardcoded credentials. List each issue with file name, line number, and suggested fix."`

The more specific your instructions, the more consistent and useful the skill will be.

### 2. Forgetting to specify allowed tools
If your skill needs to run Bash commands or edit files, list them in `allowed-tools`. Without this, Claude may ask for permission every time or fail in automated contexts.

### 3. Making a skill do too many unrelated things
One skill, one purpose. If you need two different things, create two skills. A skill called `do-everything` is hard to maintain and produces inconsistent results.

### 4. Not testing the skill after writing it
Always invoke your new skill and watch what happens. Edit the instructions based on what you see. A skill often needs 2-3 iterations before it works exactly as you want.

### 5. Putting sensitive information in skill files
Skill files may be committed to git (if in `.claude/skills/`). Never put API keys, passwords, or personal information in a skill file.

### 6. Confusing skills with memory
A skill is a workflow. Memory is stored knowledge. Do not create a skill to "remember" something — use the memory system for that. Create a skill for processes you want to repeat.

---

**Key Takeaway**: A skill is a reusable recipe card for Claude. Write the instructions once, invoke them many times. Start simple, iterate, and over time you will build a personal library of skills that make you dramatically more productive.
