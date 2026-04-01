# What is Claude Code?

This is the first thing to understand before anything else. If you are clear on this, everything else will make sense much faster.

---

## Claude Code in one sentence

Claude Code is a program you run in your terminal that lets you have a conversation with Claude (an AI) while Claude has direct access to your code, your files, and your computer's commands.

---

## What is a CLI?

CLI stands for **Command Line Interface**. It is a program you use by typing text commands instead of clicking buttons.

You already use CLIs every day as a developer: `git`, `go`, `npm`, `ls`, `cd` — these are all CLI programs. You type a command, press Enter, and the program does something.

Claude Code is the same idea, but instead of typing a fixed command like `git status`, you type natural language: *"Find all the places where I am not handling errors properly"* — and Claude figures out what to do.

```bash
# You run Claude Code like this:
claude

# Or start with a specific task:
claude -p "explain what this codebase does"
```

---

## How is Claude Code different from Claude.ai?

You may already know Claude.ai — the website where you can chat with Claude in a browser. Claude Code uses the same AI brain, but the experience is completely different.

| | Claude.ai (website) | Claude Code (CLI) |
|--|--------------------|--------------------|
| Access to your files | No — you must paste code manually | Yes — reads any file directly |
| Runs commands | No | Yes — can run `git`, `go build`, etc. |
| Edits code directly | No — gives you text to copy | Yes — edits files in place |
| Works in your project | No | Yes — runs inside your directory |
| Remembers between sessions | Only with paid memory features | Yes — with file-based memory system |

*Claude.ai is like calling a very smart consultant on the phone. Claude Code is like having that same consultant sitting next to you at your desk, with full access to your computer.*

---

## What can Claude Code do?

Here is a practical list of things Claude Code can do, with real examples:

### Read and understand your code
```
You: "What does the getUserById function do and where is it called?"
Claude: reads the file, finds all references, explains it clearly
```

### Write and edit files
```
You: "Create a new file called auth_middleware.go with JWT validation"
Claude: creates the file with the correct code
```

### Run terminal commands
```
You: "Run the tests and show me which ones are failing"
Claude: runs `go test ./...`, reads the output, explains the failures
```

### Search your entire codebase
```
You: "Find every place where we are ignoring errors"
Claude: searches all files, lists every location
```

### Fix bugs
```
You: "The login endpoint returns 500 when the password is wrong, fix it"
Claude: finds the bug, explains what is wrong, edits the file
```

### Explain unfamiliar code
```
You: "I just joined this team. Explain the overall architecture to me"
Claude: reads the main files, explains how everything connects
```

### Delegate complex tasks to multiple agents
```
You: "Refactor this entire module — it needs tests, documentation, and the functions need better names"
Claude: splits the work and runs multiple agents in parallel
```

---

## How does a session work?

1. You open your terminal and navigate to your project directory
2. You type `claude` and press Enter
3. Claude Code starts — you see a prompt where you can type
4. You type your first message, press Enter
5. Claude reads your message, uses tools to look at files or run commands if needed, and responds
6. You reply, Claude responds — back and forth like a chat
7. When you are done, type `/exit` or press `Ctrl+C`

### The context window

Claude can only "see" a certain amount of text at one time. This is called the **context window**. It includes:
- All the messages in your current conversation
- Any file contents Claude has read
- System instructions

*Think of it like working memory. You can hold several things in your head at once, but not everything. When you have too many things, the oldest ones fade.*

When the context window gets full, Claude Code automatically compresses older messages. You might notice Claude occasionally saying "I notice our conversation is getting long..." — this is normal.

**Practical tip**: For very large tasks, it helps to start a fresh session rather than continuing a very long conversation. Fresh sessions start with a clean context window.

---

## The three ways to use Claude Code

### 1. Interactive mode (the normal way)

You have a back-and-forth conversation. Best for: exploring code, debugging, working through a problem step by step.

```bash
claude
```

### 2. Non-interactive mode (one-shot)

You give a single instruction and Claude completes it without a conversation. Best for: scripting, automation, running the same task repeatedly.

```bash
claude -p "add error handling to all functions in main.go"
```

### 3. As an SDK (building your own tools)

Developers can use Claude Code as a library to build their own AI-powered tools and agents. Best for: creating custom automation, building AI features into your own applications.

```bash
npm install @anthropic-ai/claude-code
```

---

## Models — Haiku, Sonnet, Opus

Claude comes in three different versions. Think of them as three different workers with different strengths:

| Model | Speed | Power | Best for |
|-------|-------|-------|----------|
| **Haiku** | Very fast | Basic | Quick lookups, simple questions, tasks where speed matters more than depth |
| **Sonnet** | Fast | Good | Most everyday tasks — the default and usually the right choice |
| **Opus** | Slow | Best | Complex architecture decisions, deep analysis, the hardest problems |

Claude Code uses Sonnet by default. The oh-my-claudecode plugin adds smart model routing — it automatically uses Haiku for quick research tasks and Opus for complex design work.

*Haiku is like a junior developer who is very fast. Opus is like a senior architect who thinks deeply but slowly. Sonnet is everyone else — reliable and capable for most things.*

---

## What Claude Code cannot do (by default)

It is important to know the limits:

- **Cannot browse the internet** — unless you give it the `WebFetch` or `WebSearch` tool
- **Cannot remember things between sessions** — unless you set up the file-based memory system (see `06_memory.md`)
- **Cannot run commands you have not permitted** — the permission system controls what Claude can run
- **Cannot see your screen** — it only knows what you tell it or what it reads from files
- **Cannot access external services** — unless you add an MCP server for that service (see `07_mcp.md`)
- **Cannot guarantee correct answers** — Claude can make mistakes, especially with complex logic. Always review important changes.

---

## Getting started

### Install Claude Code

```bash
npm install -g @anthropic-ai/claude-code
```

You need Node.js installed first. If you do not have it: `brew install node` on macOS.

### Log in

```bash
claude
```

The first time you run it, Claude Code will ask you to log in with your Anthropic account.

### Start using it

Navigate to any project directory and type `claude`:

```bash
cd ~/github/my-project
claude
```

Then just start talking.

---

## Key Takeaways

- Claude Code = Claude AI + direct access to your files and terminal
- It is a CLI — you use it by typing in the terminal
- It is much more powerful than Claude.ai because it can read files, run commands, and edit code directly
- A session is one conversation — Claude forgets everything when you close it (unless you use memory)
- The context window is like working memory — it has limits
- Three models: Haiku (fast), Sonnet (balanced), Opus (powerful)

---

## Common Questions

**Q: Do I need to be online to use Claude Code?**
Yes. Claude Code sends your messages to Anthropic's servers to generate responses. It requires an internet connection.

**Q: Is my code sent to Anthropic?**
When Claude reads a file, its contents are sent as part of the context to Anthropic's API. Check Anthropic's privacy policy for details on data handling.

**Q: How much does it cost?**
Claude Code pricing is based on the number of tokens processed. Check anthropic.com/pricing for current rates.

**Q: Can I use it with any programming language?**
Yes. Claude Code works with any text-based file. It is especially good with Go, Python, JavaScript/TypeScript, Rust, and other popular languages.

**Q: What if Claude makes a mistake?**
Review Claude's changes before accepting them. For important changes, use git so you can always revert. Claude is a helpful assistant, not an infallible oracle.
