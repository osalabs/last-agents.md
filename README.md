# Last AGENTS.md

**Drop-in, self-updating agent contract** for software projects. Put [`AGENTS.md`](AGENTS.md) at the repo root, and your coding agent (Codex, Copilot, etc.) can bootstrap itself, execute tasks, and continuously improve the project's knowledge with minimal human-authored rules.

> Inspired by the "Bitter Lesson": prefer general, scalable methods over hand-encoded knowledge. This repo provides only the *thin meta-rules* that help agents learn and organize what they discover.

## Why this exists
- Agents get faster when they can **bootstrap** a new repo, **reflect** on what worked, and **retain** concise knowledge artifacts.
- We keep the process lean to avoid brittle, human-designed knowledge while still preventing common pitfalls.

## What you get
- [**AGENTS.md**](AGENTS.md) - a universal, self-updating workflow (Bootstrap - Execute - Post-process) with a small change budget.
- **Knowledge artifacts** under `docs/agents/`:
  - `heuristics.md` - short, timestamped heuristics (expire/revise after ~90 days)
  - `domain.md` - purpose, bounded context, invariants
  - `glossary.md` - project terms
  - `tasks/summary-*.md` - per-task, reproducible summaries
  - `adr/NNNN-*.md` - optional, lightweight architecture decision records

## Quick start
1. **Copy [`AGENTS.md`](AGENTS.md)** into your repo root.
2. *(Optional but recommended)* **Mirror to Copilot** so Copilot Chat uses these instructions:
   - Add a copy at `.github/copilot-instructions.md` (the file can be identical to `AGENTS.md`, or you can mirror just the operative sections).
   - See GitHub's docs for repository custom instructions.
3. Commit and let your agent run the **Bootstrap** block once (it will then remove the block).

## References
- https://arxiv.org/abs/2303.11366 "Reflexion: Language Agents with Verbal Reinforcement Learning"
- https://arxiv.org/abs/2305.10601 "Tree of Thoughts: Deliberate Problem Solving with Large Language Models"
- https://www.cs.utexas.edu/~eunsol/courses/data/bitter_lesson.pdf "The Bitter Lesson - University of Texas at Austin"
