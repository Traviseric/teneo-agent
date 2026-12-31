# Teneo Agent

> **Archived (2026) — Superseded by native agent harnesses.**
> Built in June 2026 to run parallel Claude Code workers overnight via `TASKS.md` relays and Ralph loops. Modern harnesses (Claude Code, Codex persistent mode, native subagents) have since absorbed this orchestration layer natively.
>
> **What still beats frontier models lives in [Traviseric/best-practices](https://github.com/Traviseric/best-practices)** — blind-stranger verification (`common-sense`, `last-mile`), fail-open git guards, A/B skill benchmarks, and the [living retirement log](https://github.com/Traviseric/best-practices/blob/main/LOG.md).

Run Claude agents overnight to build your projects autonomously.

Built by [Travis Eric](https://traviseric.com) as part of the Teneo ecosystem. Enhanced with insights from the AI-first development community including [Geoffrey Huntley](https://www.yourfirstagent.com/) and [Steve Yegge](https://github.com/steveyegge/beads).

> **This is the open-source foundation.** My production system runs 40+ specialized agent types with intelligent routing, multi-account failover, production readiness pipelines, and browser QA — across a full project portfolio. Learn more at [traviseric.com](https://traviseric.com).

## Quick Start

```bash
# 1. Clone this repo
git clone https://github.com/Traviseric/teneo-agent.git
cd teneo-agent

# 2. Login to Claude CLI
claude login

# 3. Choose your runner:
```

### Option A: Relay Runner (Task-based)
```bash
# Create task file
cp TASKS.md.example TASKS.md
# Edit with your tasks

# Run
python teneo_agent.py start --project /path/to/project --continuous
```

### Option B: Ralph Runner (Geoff Huntley's pattern)
```bash
# Create PROMPT.md in your project with intent + tasks
# Then run
python ralph_runner.py --project /path/to/project --max 10
```

## Two Runners, Two Patterns

| Runner | Pattern | Best For |
|--------|---------|----------|
| `teneo_agent.py` | Task relay | Checkbox tasks, parallel workers |
| `ralph_runner.py` | Ralph Loop | Fresh context, PROMPT.md driven |

**Relay Runner** (my pattern): Workers claim tasks from TASKS.md, execute, mark complete. Good for parallel work.

**Ralph Runner** ([Geoff Huntley's pattern](https://github.com/ghuntley/how-to-ralph-wiggum)): Each iteration reads PROMPT.md with fresh context. No memory accumulation. `while :; do cat PROMPT.md | agent; done`

Try both, see what works for your workflow. Feedback welcome!

## How It Works

```
┌─────────────────────────────────────────────────────────┐
│                     TENEO AGENT                         │
│                                                         │
│  TASKS.md ──► Agent reads task                          │
│      │                                                  │
│      ▼                                                  │
│  Spawn Claude worker in terminal                        │
│      │                                                  │
│      ▼                                                  │
│  Worker executes task autonomously                      │
│      │                                                  │
│      ▼                                                  │
│  Worker writes HANDOFF.md when done                     │
│      │                                                  │
│      ▼                                                  │
│  Git checkpoint (commit + push)                         │
│      │                                                  │
│      ▼                                                  │
│  Loop: Next task until done                             │
└─────────────────────────────────────────────────────────┘
```

## Prerequisites

- **Python 3.8+**
- **Claude CLI** - `npm install -g @anthropic-ai/claude-code`
- **Git** - for checkpoints
- **Windows Terminal** (Windows) or Terminal.app (macOS) or gnome-terminal (Linux)

## Commands

```bash
# Run single round (1 task)
python teneo_agent.py start --project ./my-project

# Run continuously until all tasks done
python teneo_agent.py start --project ./my-project --continuous

# Run with 2 parallel workers
python teneo_agent.py start --project ./my-project --lanes 2 --continuous

# Check status
python teneo_agent.py status
```

## Task File Format

Create `TASKS.md` with checkbox-format tasks:

```markdown
# Project Tasks

## Phase 1: Setup
- [ ] Initialize project with Next.js and TypeScript
- [ ] Add Tailwind CSS configuration
- [ ] Create basic folder structure

## Phase 2: Features
- [ ] Create login page with email/password form
- [ ] Add user dashboard page
- [ ] Implement API routes for authentication

## Phase 3: Polish
- [ ] Add loading states to all buttons
- [ ] Write unit tests for auth functions
- [ ] Update README with setup instructions
```

Workers will:
1. Pick up the first incomplete task (`- [ ]`)
2. Execute it in your project
3. Mark it complete (`- [x]`) when done
4. Write a handoff for the next worker

## Directory Structure

```
teneo-agent/
├── teneo_agent.py      # Main script
├── TASKS.md            # Your task list (create this)
├── agent_runs/         # Worker output (auto-created)
│   └── round_1_lane_1/
│       ├── WORKER.md   # Worker instructions
│       ├── LOG.md      # Progress log
│       └── HANDOFF.md  # Completion handoff
└── README.md
```

## Core Patterns

Teneo Agent implements patterns I developed through months of overnight agent runs:

### Task Relay Pattern (Original)
- **File-based coordination** - TASKS.md is the source of truth
- **Worker isolation** - each worker gets a clean context
- **Checkpoint safety** - git commits protect your work
- **Handoff continuity** - workers pass context to the next

### Enhanced With Community Insights
After building the core system, I studied work from Huntley and Yegge:
- **Fresh context principle** (Huntley) - reinforced my worker isolation approach
- **Landing the Plane** (Yegge) - formalized my checkpoint discipline

## Configuration

### Environment Variables

```bash
# Optional - Claude CLI handles auth, but you can set this
ANTHROPIC_API_KEY=your_key_here
```

### CLI Options

| Option | Default | Description |
|--------|---------|-------------|
| `--project`, `-p` | `.` | Path to your project |
| `--lanes`, `-l` | `1` | Parallel workers |
| `--continuous`, `-c` | `false` | Run until tasks done |
| `--max-rounds`, `-m` | `50` | Max rounds to run |

## Tips for Better Results

1. **Write clear tasks** - "Add login form with email validation" not "do auth stuff"

2. **One thing per task** - break big features into smaller tasks

3. **Include acceptance criteria** - "Add tests that verify login works"

4. **Order matters** - put dependencies first (setup before features)

5. **Run during low-stakes time** - overnight, when you can review in the morning

## Audit Your Project

Before running overnight agents, optimize your project structure:

```bash
# 1. Clone teneo-agent
git clone https://github.com/Traviseric/teneo-agent.git

# 2. Open Claude Code in YOUR project
cd /path/to/your/project
claude

# 3. Run the audit (paste this prompt)
```

```
Read the best practices at [path-to-teneo-agent]/BEST_PRACTICES.md
Then audit THIS project against those practices and give me a scorecard.
```

Claude will analyze your CLAUDE.md, project structure, documentation, and testing setup - then give you specific recommendations.

**Full guide:** [docs/AUDIT_YOUR_PROJECT.md](docs/AUDIT_YOUR_PROJECT.md)

## Documentation

| Guide | What You'll Learn |
|-------|-------------------|
| [Audit Your Project](docs/AUDIT_YOUR_PROJECT.md) | Run Claude to score and improve your project |
| [Best Practices](BEST_PRACTICES.md) | 10 principles for agent success |
| [Doc Organization](docs/DOC_ORGANIZATION.md) | Structure docs so agents navigate efficiently |
| [MCP Optimization](docs/MCP_OPTIMIZATION.md) | Fix MCP token bloat |
| [Getting Started](GETTING_STARTED.md) | First-time setup, CLAUDE.md template |
| [Task Template](TASKS.md.example) | Example task file format |

## Community

**Join 100+ builders running AI agents overnight:**

### [AI Builders Lab on Skool](https://www.skool.com/ai-builders-lab-6883) (Free)

- Share your overnight run results
- Get feedback on your TASKS.md
- Learn from others' workflows
- Weekly tips and patterns
- Direct access to Travis

---

## Learn More

**Free Resources:**
- [AI Builders Lab](https://www.skool.com/ai-builders-lab-6883) - Free community for overnight agent builders
- [AI-First Fundamentals](https://traviseric.com/courses/ai-first-fundamentals) - Free course, 37 lessons on engineering principles

**Go Deeper:**
- [Complete AI Development System](https://traviseric.com/products/ai-development-system) - Full 27 principles + enhanced agent + all guides ($197)
- [AI Orchestra Method](https://traviseric.com/courses/ai-orchestra-method) - Scale to 18+ parallel instances ($97)

## License

MIT License - see [LICENSE](LICENSE)

## Author

**Travis Eric** - [traviseric.com](https://traviseric.com)

---

*Built by Travis Eric. Enhanced with insights from the AI-first development community.*

**[Join the community](https://www.skool.com/ai-builders-lab-6883)** - Share your overnight runs, learn from others.
