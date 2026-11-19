# Continuous Coding Agent

An autonomous coding agent that runs 24/7, picks work from a prioritized queue, spawns multi-vendor coding workers (Claude, Codex, Kimi K2.5) to build software, validates results, and moves on -- all without waiting for human prompts.

## Why

Most coding agents are reactive: you prompt, they respond. This agent flips the model. You drop goals into a queue, and it works through them autonomously -- selecting the highest priority task, breaking complex goals into steps, spawning isolated coding workers, retrying with different strategies on failure, and only asking for help when truly stuck. It runs continuously via PM2 and communicates asynchronously through markdown files.

The result is a coding agent that operates more like a junior developer with a task board than a chatbot waiting for instructions.

![AI using AI using AI - a coding agent that runs other coding agents](docs/diagrams/ai-using-ai.svg)

*AI using AI using AI: the executive loop (an AI) spawns coding workers (each an AI) whose cognition is a vendor model (an AI) - and the agent even rewrites its own code through self-enhancement subagents. More in [docs/diagrams/](docs/diagrams/).*

## Technical Highlights

For architecture deep dives, code walkthroughs, and talk prep, see the [Technical Highlights](docs/technical-highlights/) -- 7 highlights covering the executive brain, multi-vendor worker execution, and the self-correcting feedback loop, organized by version starting with [v2.1](docs/technical-highlights/2.1/).

## Harness Mode (v2.2)

In addition to the 24x7 executive loop, this repo ships **harnesses** -- dedicated multi-agent plan-then-build pipelines (`generic`, `eds`, `study`) that can run two ways:

- **Standalone** via the unified CLI: `npm run harness -- --name generic --prompt path/to/PROMPT.md`
- **Integrated** by dropping a goal bundle with `execution_pattern: harness` into `workspace/ondeck/`, letting the executive loop drive it through the normal goal/contract/steps lifecycle.

All three harnesses are native TypeScript and invoke LLMs through a single vendor-agnostic chokepoint (`runHarnessAgent()`), so generic + EDS work with Claude, Codex, or Kimi. Study is Claude-only because its coordinator relies on the Claude SDK's native Task/Skill tools; `__spawn__` emulation for other vendors remains deferred.

A mock-provider test suite exercises the full orchestrator for all three harnesses end-to-end without API calls:

```bash
npm run test:harness           # unit + mock e2e (~1s, no API calls)
npm run test:harness:live      # gated real Claude run
```

See **[HARNESS.md](HARNESS.md)** for the full reference: CLI flags, frontmatter fields, phased delivery state, tests, and troubleshooting.

## How It Works

The coding agent runs a continuous **executive loop** with these phases:

```
Check Inbox -> Health Check -> Process Inputs -> Select Work -> Execute -> Validate -> Update State -> Continue/Sleep
```

Each iteration selects the highest-priority unblocked goal, spawns an isolated coding worker to execute it, validates the output with deterministic verifiers, and immediately picks up the next goal. It sleeps only when the queue is empty.

![The executive loop - one iteration, then again, forever](docs/diagrams/executive-loop.svg)

### Work Hierarchy

```
Goal (what to build)
  |-- Steps (auto-generated breakdown for complex goals)
       |-- Contracts (scoped worker sessions with turn budgets)
```

**Goals** are directories in `workspace/` containing a `PROMPT.md` with YAML frontmatter. They flow through a lifecycle: `drafts/` -> `ondeck/` -> `in-progress/P{0-4}/` -> `completed/`.

When a goal exceeds ~100 estimated turns, the agent automatically breaks it into **steps** using an LLM call. Each step runs as an independent worker session sharing the same project directory.

### Architecture

The codebase enforces a strict separation:

| Layer | Location | Role |
|-------|----------|------|
| **Agentic** | `src/agentic/` | AI decisions -- work selection, strategy, diagnosis, prompt building |
| **Deterministic** | `src/deterministic/` | Mechanical ops -- file I/O, health checks, state updates |
| **Core** | `src/core/` | Loop orchestration, types, logging |
| **Identity** | `src/identity/` | Communication -- Gmail inbox, Discord notifications |

![Architecture - two repos, three layers, many vendors](docs/diagrams/architecture.svg)

### Two-Repository Design

```
continuous-agent/                <-- This repo: the coding agent brain (CWD for executive)
  .claude/skills/                Executive skills (work-selection, goal-breakdown, etc.)
  claude-files-to-output/        Worker skills + agents (synced to ai-sandbox before each spawn)
    skills/{name}/SKILL.md       Worker skill definitions
    agents/{name}.md             Worker subagent definitions
  src/                           Executive loop, worker spawner, verifiers
  workspace/                     Goal bundles, constitution, human interaction
  ledgers/                       Append-only audit trail (JSONL)

ai-sandbox/                      <-- Sibling repo: the output (CWD for ALL workers)
  .claude/skills/                Worker skills (synced from continuous-agent/claude-files-to-output/)
  .claude/agents/                Worker agents (synced from continuous-agent/claude-files-to-output/)
  CLAUDE.md                      Generated by worker-spawner (Claude SDK reads this; Kimi/Codex don't)
  projects/                      Everything the agent builds
```

The coding agent never writes application code to its own codebase. All outputs go to isolated project directories in `ai-sandbox/`. This is enforced by the constitution.

**Skills separation:** Executive skills (`.claude/skills/`) are read by the executive loop running in `continuous-agent/`. Worker skills (`claude-files-to-output/skills/`) are synced to `ai-sandbox/.claude/skills/` before each worker spawn. Claude workers read them via the SDK; Kimi/Codex workers get skill content injected into their prompt by the V2 prompt builder.

## Quick Start

### Prerequisites

- Node.js >= 18.0.0
- [PM2](https://pm2.keymetrics.io/) (`npm install -g pm2`)
- Claude Pro or Max subscription (for OAuth token)

### Setup

```bash
git clone https://github.com/jackzhaojin/continuous-agent.git
cd continuous-agent
npm install

# Configure credentials
cp .env.executive.example .env.executive   # Executive loop config
cp .env.worker.example .env.worker         # Worker auth

# Add your Claude OAuth token to .env.worker:
# CLAUDE_CODE_OAUTH_TOKEN=your-token-here

# Create the sibling output directory
mkdir -p ../ai-sandbox

# Build and start
npm run build
pm2 start ecosystem.config.cjs
```

### Give It Work

```bash
# Copy the goal template
cp -r workspace-instructions/_TEMPLATE workspace/ondeck/my-first-goal

# Edit the prompt
vim workspace/ondeck/my-first-goal/PROMPT.md

# The agent auto-promotes it by priority and starts working
```

A goal's `PROMPT.md` looks like:

```yaml
---
title: "Build a Todo App"
slug: "todo-app"
priority: P2
status: pending
tags: [react, typescript]
---

## Problem
Build a simple React todo app with local storage persistence...

## Definition of Done
- [ ] App renders and is interactive
- [ ] Todos persist across page refreshes
```

### Monitor

```bash
pm2 logs executive-loop                         # Stream logs
tail -f ledgers/executive-$(date +%Y-%m-%d).log # Executive log
cat workspace/needs-you.md                       # Check for blockers
cat workspace/goals.md                           # Auto-generated index
```

## Key Concepts

### Constitution

Eight immutable hard limits in `workspace/constitution.md` that the agent cannot override:

1. No spending beyond $20/month per service
2. No permanent deletions (archive/soft-delete only)
3. No external publishing without approval
4. No credential exposure
5. No access control expansion
6. No output in agent codebase
7. All activity must be logged
8. 10 retries minimum before blocking

### Retry System

When a worker fails, the agent doesn't just retry -- it selects a **different strategy** each time: simplify scope, research first, break into subtasks, try different tools. After 10 failures (constitutional limit), it marks the goal as blocked and writes to `workspace/needs-you.md` for human help, then moves on to other work.

### Human Interaction

The agent communicates asynchronously via `workspace/needs-you.md`. When blocked, it writes what it needs:

```markdown
| Action | Why Agent Can't Do It | Response | Blocking | Since |
|--------|----------------------|----------|----------|-------|
| Need DB credentials | 401 on Supabase | | BLOCKING | 2026-01-25 |
```

You respond by editing the Response column with tags like `[APPROVED]`, `[DECISION]`, `[INFO]`, or `[SKIP]`. The agent detects responses within ~30 seconds and unblocks automatically.

### Credential Tiers

Credentials are physically separated into three files to prevent accidental leakage:

| Tier | File | Purpose |
|------|------|---------|
| Executive | `.env.executive` | Loop config, Notion API, identity settings |
| Worker | `.env.worker` | Claude SDK auth (OAuth token) |
| Application | `.env.app` | App credentials (DB, storage) -- optional |

Executive-tier keys never reach workers. The spawner validates this on every execution.

### Build Targets (v2.3)

`build_target:` in PROMPT.md picks where output lands: `worktree` (default — fresh `proj/<slug>` worktree off `ai-sandbox` `base`, tiered-namespace), `existing` (external repo via `target_dir`), or `monorepo` (legacy flat layout). Resolver: `src/deterministic/build-target-resolver.ts`. See [v2.3 goal](ai-docs/v2/2026-04-18-v2.3/goal.md).

### Self-Enhancement

`[SELF-ENHANCE]` goals let the agent modify its own infrastructure code on a branch for human review. `[SKILL-BUILD]` goals create reusable Claude Code skills.

### Multi-Vendor Workers (v2.1)

The coding agent can spawn workers using different LLM backends. Each vendor implements the same `AgentWorkerProvider` interface, so goals execute identically regardless of backend:

| Vendor | Backend | Auth |
|--------|---------|------|
| `claude` (default) | Claude Agent SDK | OAuth token |
| `codex` | OpenAI Codex SDK | `codex login` |
| `kimi` | Kimi Wire SDK or CLI | `kimi login` |

Set globally via `WORKER_VENDOR` env, or per-goal with `worker_vendor:` in PROMPT.md frontmatter.

**Live output comparison:** The same "build a finance dashboard" prompt was executed across all 4 vendor modes. Results deployed at [jackzhaojin.github.io/ai-sandbox](https://jackzhaojin.github.io/ai-sandbox/).

### Execution Patterns (v2.0)

Goals can specify an execution pattern in their PROMPT.md frontmatter:

- `plan-then-execute` -- Default. Research then build.
- `plan-mode` -- Read-only analysis, no code changes.
- `loop-until-progress` -- Keep iterating while making gains.
- `deterministic-pipeline` -- Fixed multi-step sequence.

### Identity System (v2.0)

The coding agent can optionally have its own communication presence:

- **Gmail** -- Checks inbox for new goals, approvals, priority changes
- **Discord** -- Sends completion/blocked notifications via webhooks

All identity features are opt-in and disabled by default via feature flags.

## Observability

```bash
# What is the agent doing right now?
tail -20 ledgers/executive-$(date +%Y-%m-%d).log

# Trace a goal to its worker logs
grep "Todo App" ledgers/work-ledger.jsonl | jq -r '.contract_id'
cat ledgers/2026-01-25/worker-contract-<id>.log

# What's blocked?
cat workspace/needs-you.md

# Goal overview
cat workspace/goals.md
```

## Development

```bash
npm run dev          # Run with tsx (no build needed)
npm run build        # Build TypeScript to dist/
npm run typecheck    # Type check without emitting
```

When modifying the agent while it's running: just `npm run build`. The current worker continues uninterrupted; changes take effect on the next loop iteration.

## Project Structure

```
src/
  core/              Executive loop, types, logging
  agentic/           AI decisions (work selection, strategy, prompts, diagnosis)
  deterministic/     Mechanical ops (state, health, verifiers, Notion, credentials)
  identity/          Gmail + Discord communication (v2.0)
workspace/           Goal bundles, constitution, needs-you.md (runtime, gitignored)
workspace-instructions/  Template, frontmatter reference, file docs (git-tracked)
ledgers/             Append-only JSONL audit trail + worker logs
capabilities/        YAML registries (technical, delivery, functional)
references/poc/      Agent SDK proof-of-concept projects
ai-docs/             PRDs, specs, version history
```

## Related

- **[ai-sandbox](https://github.com/jackzhaojin/ai-sandbox)** -- Everything the coding agent has built
- **[Live Deployments](https://jackzhaojin.github.io/ai-sandbox/)** -- All deployed projects on GitHub Pages
- **[Claude Agent SDK](https://docs.anthropic.com/en/docs/claude-code/sdk)** -- The SDK this coding agent uses to spawn workers

## License

Apache-2.0. See [LICENSE](LICENSE) for the full text and [NOTICE](NOTICE) for third-party SDK attributions (Claude Agent SDK, OpenAI Codex SDK, Kimi Agent SDK, Playwright MCP, dotenv).

Contributions welcome — see [CONTRIBUTING.md](CONTRIBUTING.md) for TypeScript conventions and the "writing a new harness" guide.
