# Diagrams

Hand-drawn SVGs of the continuous coding agent's architecture. They render on
GitHub, and the 16:9 ones (1280 wide) drop straight into a slide. Same
GitHub-Primer palette throughout; plain hyphens only.

| Diagram | Shows | Used in |
|---|---|---|
| [ai-using-ai.svg](ai-using-ai.svg) | AI using AI using AI: the delegation stack - human, executive, workers, model, with a deterministic gate on every handoff (16:9) | README |
| [executive-loop.svg](executive-loop.svg) | One iteration of the executive loop: phases 0.5-8, the cadence, and the retry/diagnose/block failure path (16:9) | README |
| [architecture.svg](architecture.svg) | The whole system on one page: two repos, three layers, the vendor abstraction, build targets, and the V3.0 second brain | README |

## The story these tell

- **ai-using-ai** - the headline. A human drops goals and answers when blocked;
  the executive loop (an AI) selects and spawns; each worker (an AI) codes in an
  isolated `ai-sandbox` worktree; each worker's cognition is a vendor model (an
  AI). An agent spawning an agent calling an agent - and the agent even improves
  its own code through `[SELF-ENHANCE]` / `[SKILL-BUILD]` subagents.
- **executive-loop** - how one pass works, and why failure never stalls it:
  retry with a new strategy, diagnose after 3, block for a human after 10.
- **architecture** - where everything lives: the brain in this repo, all output
  in the sibling `ai-sandbox` repo, cognition behind one `AgentWorkerProvider`
  seam, and git as the only durable store.

## Rendering

GitHub renders these inline. To rasterize locally (for slides), any SVG
renderer works; on macOS, `qlmanage -t -s 1280 -o <outdir> <file>.svg`.
