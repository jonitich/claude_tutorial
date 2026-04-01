# Claude Code Glossary

Welcome! This glossary explains every important word you will encounter when learning Claude Code. No technical knowledge is assumed. Every definition is written in plain English.

If you read a word somewhere in this tutorial and you are not sure what it means, search for it here.

---

## AI & Claude Basics

### Artificial Intelligence (AI)
A computer program that can do tasks that normally require human thinking — like understanding text, answering questions, writing code, or recognising images. AI programs learn from large amounts of existing data, not from explicit rules written by a programmer.

*Think of it like a very well-read assistant who has studied millions of books and can answer questions based on what they have read.*

### Large Language Model (LLM)
A specific type of AI that works with text (language). It is trained on enormous amounts of written text — books, websites, code, articles — and learns to predict and generate text that sounds natural and correct. Claude is an LLM.

> **In Claude Code:** Claude is the LLM that powers Claude Code. When you send a message, Claude reads it and generates a response.

### Claude
The AI assistant created by Anthropic. Claude can understand text, write code, explain concepts, answer questions, and follow complex instructions. Claude exists in different versions (models) with different capabilities and speeds.

### Anthropic
The company that created Claude. Based in San Francisco. Anthropic focuses on AI safety research alongside building AI products.

### Prompt
The message or instruction you send to Claude. Every time you type something and press Enter in Claude Code, you are sending a prompt.

*Like asking a question to a colleague — your question is the prompt, their answer is the response.*

### Context / Context Window
The total amount of text that Claude can "see" at one time — your messages, Claude's responses, file contents, and system instructions. The context window has a size limit (measured in tokens). When the context gets full, older parts of the conversation are compressed or removed.

*Think of it like a whiteboard. You can only write so much on it. When it gets full, you erase the oldest notes to make space.*

> **In Claude Code:** The context window is shared between your conversation and any files Claude reads. Large files fill up the context quickly.

### Token
The basic unit that LLMs use to measure text. A token is roughly 3-4 characters, or about ¾ of a word. "Hello world" is approximately 2 tokens. Code, with its symbols and special characters, often uses more tokens per line than natural language.

> **In Claude Code:** Tokens matter because the context window has a token limit. Loading many large files uses up tokens fast.

### Model
A specific version of Claude with different capabilities, speed, and cost. Current models:
- **Haiku** — fastest, cheapest, good for simple tasks
- **Sonnet** — balanced speed and capability, the default for most work
- **Opus** — most powerful, slowest, best for complex reasoning

### Inference
The process of Claude generating a response. When you send a message, Claude "runs inference" — it processes your input and produces output. Inference costs compute resources and takes time. Faster/smaller models run inference faster.

---

## Claude Code Concepts

### CLI (Command Line Interface)
A text-based way to interact with a program by typing commands in a terminal. Instead of clicking buttons in a window, you type instructions. Claude Code is a CLI — you run it by typing `claude` in your terminal.

*Like a very powerful text message conversation with your computer.*

### Session
One continuous conversation with Claude Code. A session starts when you run `claude` and ends when you close it or type `/exit`. Within a session, Claude remembers everything said so far (within the context window limit). Between sessions, Claude forgets everything unless you have set up the memory system.

### Conversation
The back-and-forth exchange between you and Claude within a session. Each message you send and each response Claude gives is part of the conversation. The conversation history is part of the context window.

### Tool (in Claude Code)
An action that Claude can perform to interact with the real world. Without tools, Claude can only read and write text in the conversation. Tools let Claude read files, run commands, search the web, and more.

*Like giving hands to someone who could only talk before.*

The main tools: `Read`, `Write`, `Edit`, `Bash`, `Glob`, `Grep`, `WebFetch`, `WebSearch`, `Agent`.

### Tool Use / Function Calling
When Claude decides to use a tool and executes it. For example: Claude reads your question, decides it needs to look at a file, and calls the `Read` tool. The tool runs, returns a result, and Claude uses that result to continue.

### Permission
An authorisation that controls whether Claude can use a specific tool or run a specific command. Some tools require your approval before Claude uses them. Permissions protect you from accidental or dangerous actions.

### Permission Mode
A setting that controls how strictly Claude asks for permission before doing things. Modes range from very cautious (asks for every action) to very permissive (runs everything automatically). See `08_permissions_and_settings.md` for details.

### Hook
A shell command that runs automatically when Claude Code does something specific — like before saving a file or after finishing a response. Hooks let you add automatic behaviour without Claude having to remember to do it. See `05_hooks.md`.

### Skill
A reusable set of instructions saved in a file. When you invoke a skill (by typing `/skill-name`), Claude reads the instructions and follows them. Skills are like recipe cards for Claude. See `04_skills.md`.

### Agent / Subagent
A separate Claude instance launched to work on a specific task. While you talk to the main Claude, agents work independently in the background. Each agent has its own context window and its own set of tools. See `03_agents.md`.

*Like hiring a contractor — they work independently and report back when done.*

### MCP (Model Context Protocol)
An open standard that lets Claude connect to external tools and services — databases, GitHub, Slack, browsers, and more. MCP extends what Claude can do beyond its built-in tools. See `07_mcp.md`.

### Memory (Claude Code file-based memory)
A system where Claude saves important information to markdown files on your computer, so it can remember things between sessions. Without this, Claude starts fresh every session. See `06_memory.md`.

### CLAUDE.md
A special markdown file that Claude reads at the start of every session. It contains permanent instructions for your project — coding conventions, architecture rules, team guidelines. Think of it as an employee handbook that Claude always reads before starting work.

### MEMORY.md
An index file that Claude reads at session start to know what memory files exist and what they contain. It is a short table-of-contents for all memory. Claude uses it to decide which memory files to load.

### Settings / settings.json
The configuration file for Claude Code. Controls permissions, allowed tools, hooks, MCP servers, environment variables, and more. Lives at `~/.claude/settings.json` (global) or `.claude/settings.json` (project-specific).

---

## Agent-Specific Terms

### Parallel Execution
Running multiple agents at the same time instead of one after another. When tasks are independent (they do not need each other's results), parallel execution is much faster.

*Like having 5 people read 5 different chapters of a book simultaneously, instead of one person reading all 5 chapters in sequence.*

### Background Agent
An agent that works independently while you continue your conversation. You send it a task, it runs in the background, and you get a notification when it finishes. You do not wait for it.

### Foreground Agent
An agent that you wait for before continuing. You send it a task, and you (and Claude) wait until it finishes before doing anything else. Use this when you need the result before deciding what to do next.

### Delegation
Giving a task to an agent instead of doing it yourself (in the main conversation). Claude delegates when a task is large, specialised, or can be run in parallel with other tasks.

### Orchestration
Coordinating multiple agents to work together on a larger goal. The "orchestrator" (usually Claude in your main conversation, guided by a skill) assigns tasks to agents, collects their results, and combines them.

### Worktree (git isolation)
A separate copy of your git repository, used by an agent so its changes do not affect your main working copy. The agent works in the copy. If its changes are good, you merge them in. If not, you discard them.

*Like photocopying a document to write on, keeping the original untouched.*

---

## oh-my-claudecode (OMC) Terms

### oh-my-claudecode (OMC)
An open-source plugin that adds many extra features to Claude Code: specialised agent types, powerful skills, extra MCP tools, and workflow automations. Like installing an extension pack.

### Plugin
An add-on package that extends Claude Code's capabilities. OMC is a plugin. Plugins can add new skills, new agent types, new MCP tools, and new hooks.

### Team (OMC teams)
A group of coordinated agents that work from a shared task list. One agent picks up a task, completes it, marks it done, and the next agent picks up the next task. Teams are good for large projects with many independent pieces.

### Ultrawork
An OMC skill (`/ultrawork`) that runs tasks in parallel at high speed. You give it a list of tasks and it assigns them to multiple agents simultaneously.

### Ralph
An OMC skill (`/ralph`) that runs in a loop: do the task → verify the result → if not good enough, try again → repeat until done correctly. Self-correcting and persistent.

### Autopilot
An OMC skill (`/autopilot`) that takes a goal and executes everything needed to achieve it, from start to finish, autonomously. It plans, implements, tests, and verifies.

---

## General Programming Terms

### Directory / Folder
A container for files on your computer. Directories can contain other directories (called subdirectories). The file system is organised as a tree of directories.

### File Path
The address of a file or directory on your computer. For example: `/Users/jredondo/github/my-project/main.go`. The `/` separates each level of the directory tree.

### Terminal
A text-based program where you type commands and see their output. Also called "command line", "console", or "shell". On macOS, the default terminal app is called Terminal. You can also use iTerm2, Warp, etc.

### Command
An instruction you type in the terminal to make the computer do something. For example: `ls` lists files in the current directory, `cd` changes directory, `go build` compiles a Go program.

### Flag / Argument
Extra information you pass to a command to change its behaviour. Flags usually start with `-` or `--`. For example: `ls -la` — the `-la` is a flag that tells `ls` to show all files with details. Arguments are values passed to the command, like a file name.

### Environment Variable
A named value stored in your terminal session that programs can read. For example: `HOME=/Users/jredondo` tells programs where your home directory is. `API_KEY=abc123` could store a secret key. You set them with `export VAR=value` in the terminal.

### Git
A version control system — a tool that tracks changes to your code over time. With Git, you can see the history of every change, undo mistakes, and work with other developers without overwriting each other's work.

### Repository (repo)
A directory that Git is tracking. It contains your code plus a hidden `.git` folder where Git stores all the history.

### Branch
A parallel version of your code. You can create a branch to work on a new feature without affecting the main code. When the feature is ready, you merge the branch back into the main code.

### Commit
A saved snapshot of your code at a specific point in time. Every commit has a message describing what changed and why. Git history is a sequence of commits.

---

## Quick Reference

| Term | One-line definition |
|------|-------------------|
| Agent | A separate Claude instance working independently on a task |
| Anthropic | The company that created Claude |
| Artificial Intelligence (AI) | A computer program that does tasks requiring human-like thinking |
| Autopilot | OMC skill that executes a goal fully autonomously |
| Background Agent | An agent working while you continue your conversation |
| Branch | A parallel version of your code in Git |
| CLI | Text-based program you control by typing commands |
| CLAUDE.md | Project instruction file Claude reads every session |
| Claude | The AI assistant made by Anthropic |
| Claude Code | The CLI tool that lets you use Claude from your terminal |
| Commit | A saved snapshot of your code at a point in time |
| Context / Context Window | The total text Claude can see at one time |
| Conversation | The back-and-forth messages between you and Claude |
| Delegation | Giving a task to an agent instead of doing it in the main conversation |
| Directory / Folder | A container for files on your computer |
| Environment Variable | A named value programs can read from the terminal session |
| File Path | The address of a file on your computer |
| Flag / Argument | Extra options passed to a command |
| Foreground Agent | An agent you wait for before continuing |
| Git | A system that tracks changes to your code over time |
| Hook | A shell command that runs automatically when Claude does something |
| Inference | The process of Claude generating a response |
| Large Language Model (LLM) | An AI trained on text that generates and understands language |
| MCP | Open standard letting Claude connect to external tools |
| MEMORY.md | Index file listing all memory files and their summaries |
| Memory | System for saving information between Claude Code sessions |
| Model | A specific version of Claude (Haiku, Sonnet, Opus) |
| oh-my-claudecode (OMC) | Plugin that adds extra agents, skills, and tools to Claude Code |
| Orchestration | Coordinating multiple agents to work together |
| Parallel Execution | Running multiple agents at the same time |
| Permission | Authorisation for Claude to use a specific tool |
| Permission Mode | Setting controlling how strictly Claude asks for permission |
| Plugin | An add-on package that extends Claude Code |
| Prompt | The message or instruction you send to Claude |
| Ralph | OMC skill that loops until a task is verified complete |
| Repository | A directory tracked by Git |
| Session | One continuous Claude Code conversation |
| Settings / settings.json | Configuration file for Claude Code |
| Skill | A reusable set of instructions saved in a file |
| Team | A group of coordinated agents working from a shared task list |
| Terminal | Text-based program where you type commands |
| Token | The basic unit of text that LLMs measure and process |
| Tool | An action Claude can perform to interact with the real world |
| Ultrawork | OMC skill that runs many tasks in parallel |
| Worktree | A separate git repo copy for agent isolation |
