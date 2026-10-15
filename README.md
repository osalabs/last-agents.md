# Last AGENTS.md

One file to help your coding agent (Codex, Claude Code, GitHub Copilot, Cursor,
Gemini CLI, etc.) build a repository's working knowledge and improve it with use.
Copy [AGENTS.md](AGENTS.md) into a project. On the first request, the agent discovers
the project, prepares useful documentation, connects the FPF Library, and replaces
the bootstrap recipe with project-specific guidance. Later tasks refine that
knowledge from observed results.

> Inspired by [the Bitter Lesson](https://www.cs.utexas.edu/~eunsol/courses/data/bitter_lesson.pdf):
> prefer general, scalable methods over hand-encoded knowledge. The seed supplies
> the thin meta-rules that help agents learn and organize what they discover.

The seed is agent-agnostic and self-contained. This README and the evaluation guide
are for maintainers; they do not need to be copied into the target project. No
installer, agent framework, specific programming language, model, or paid API is
required by the template.
The host agent still needs file access and must support repository instructions.

## Install

1. Copy `AGENTS.md` to your project's root. If instructions already exist, merge the
   seed deliberately; preserve project rules and local overrides. Do not overwrite
   an established instruction file just to install a newer version.
2. Check [your agent's instruction entrypoint](#using-different-coding-agents) and
   configure it to load the shared file if needed.
3. Give your agent a normal task. Installing the seed requests local bootstrap on
   that first task, followed by the requested work. Read-only requests permit no
   writes; "no setup" skips bootstrap and unrequested knowledge scaffolding while
   allowing the requested edits and checks. Tool/runtime permissions still apply.
4. Review the generated guidance and documented gaps. Commit the useful project
   knowledge through your usual workflow. Local source caches stay untracked.

## Using different coding agents

Keep `AGENTS.md` as the shared source of project guidance. Instruction discovery
varies by tool, version, and configuration:

| Agent | How to load the shared instructions |
| --- | --- |
| [Codex](https://learn.chatgpt.com/docs/agent-configuration/agents-md) | Reads `AGENTS.md` directly. |
| [Claude Code](https://code.claude.com/docs/en/memory#agentsmd) | Current versions support `AGENTS.md` directly when project Claude instruction files are absent; otherwise use the `CLAUDE.md` import below. |
| [GitHub Copilot](https://docs.github.com/en/copilot/reference/custom-instructions-support) | Uses `AGENTS.md` in supported features and environments. For other features, keep a synchronized copy in `.github/copilot-instructions.md`. |
| [Cursor](https://cursor.com/docs/rules) | Reads `AGENTS.md` directly. |
| [Gemini CLI](https://geminicli.com/docs/cli/gemini-md/) | Add `@./AGENTS.md` to a root `GEMINI.md`. |

For Claude Code, a `CLAUDE.md` beside `AGENTS.md` can contain this line:

```markdown
@AGENTS.md
```

This [imports the shared file](https://code.claude.com/docs/en/memory#import-additional-files),
so there is no second copy to maintain. Preserve any existing Claude-specific
instructions alongside the import. Use each tool's documented loading mechanism;
`@` imports and ordinary Markdown links are not interchangeable across tools.
If a tool needs a copy, keep it synchronized after bootstrap and later updates,
while preserving its existing tool-specific rules.

## What bootstrap produces

The default layout below is a starting point. Existing canonical documents are
reused, and small topics can be combined. The agent records the resulting owners
and routes instead of creating duplicate or empty documentation.

```text
AGENTS.md                     Compact project overview and task routing
docs/
  README.md                   Documentation navigation
  architecture.md             Components, entrypoints, boundaries, data flow
  agents/
    bootstrap.md              Setup evidence, status, gaps, recovery steps
    workflow.md               Conventions, execution, review, task records
    verification.md           Commands, prerequisites, effects, actual results
    reviewer.md               Independent review contract and project checklist
    domain.md                 Entities, terminology, invariants, open questions
    fpf.md                    Source access and useful method routes
    learning.md               Evidence-based improvement and retirement
```

Task records, heuristics, a glossary, ADRs, specialized guides, or reusable helpers
appear when there is something worth retaining. The seed does not generate a full
tooling platform, schedules, or speculative automation on arrival.

Discovery combines repository structure, manifests, CI, maintained code, tests, and
existing documentation. It traces a representative path through the project and
records the limits of its inspection. It distinguishes actual behavior, intended
behavior, inferred facts, and unknowns. It does not manufacture business decisions.

Bootstrap is resumable: partial work remains marked, existing files are preserved,
and only missing steps are resumed. The bootstrap block is removed after a usable
local baseline exists. FPF access and unrun checks have their own reported status;
they cannot be presented as successful merely because documentation was created.

## Independent review

Substantive changes go through a separate reviewer before completion, when the host
supports it and current permissions allow it. Bootstrap creates or extends
`docs/agents/reviewer.md` with project-specific criteria. It applies to code, writing,
and other deliverables; read-only answers and meaning-neutral edits stay lightweight.

Each pass starts without the author's conversation. The reviewer receives the
requirements, applicable guidance, change scope, current files, and verification
evidence, and can inspect surrounding sources. The author fixes findings, reruns
affected checks, and requests another review until no actionable findings remain
within scope. Disputed findings need evidence and reviewer rechecking; unrelated
issues and optional preferences stay separate. Substantive edits after review require
another pass.

An unavailable reviewer, unresolved blocker, stalled loop, or runtime limit is reported
honestly. A self-review is labeled as such, and stronger project review gates still
apply. A clean review reports what was checked; it does not prove the absence of defects.

## How it improves

The lasting process is **work, verify, review and fix, retain evidence, improve the owner**.
For example, if a real change reveals that a build command must run from a package
directory, the agent corrects the command's canonical entry and records its evidence.
If a recurring regression needs a test, adding another reminder is not the default fix.

Instruction changes need a concrete reason, a proposed benefit, and a check against
both an affected case and a case that should remain unchanged. Routine corrections
stay small; substantial workflow changes remain separately reviewable. Unchanged
tasks need no invented lessons, mandatory reflection essay, or policy rewrite.

This can accumulate the depth of a mature repository's guidance over time. It cannot
discover undocumented intent, prove a command it did not run, or demonstrate improved
performance just by writing more instructions. Sophistication means useful, accurate
guidance under the project's conditions, not a target number of files or rules.

## FPF integration

[FPF Library](https://github.com/ailev/FPF), by Anatoly Levenchuk, provides methods
for reasoning and engineering. Bootstrap prepares access to the public source;
normal work uses relevant passages when they address an actual question.

The default local cache is `.agents-local/fpf/`, with a sibling `fpf-state.md` recording
the reviewed edition and access status. The whole `/.agents-local/` directory is
excluded through Git's local exclude file. An existing verified cache can be reused.
Non-Git projects can use an external local directory; readable remote sources are a
fallback. The library is reference material, not a product dependency, submodule,
or authority to execute upstream code.

Each use selects an identifiable edition, reads its `USING-FPF.md`, and retrieves
the relevant method with its conditions. The publication catalogue is discovered
from that edition, so the seed does not depend on a particular suite layout. Updates
are reviewed before use; tasks retain their source revision. Offline work can use
an available pinned edition or proceed on independent repository evidence while
reporting the missing basis. The agent should not fetch the library on every task.

The design applies FPF Core **C.39**, **C.39.RO**, and **C.11.DUA** to make a reusable
workflow, preserve its conditions across different projects, and check whether added
process earns its cost. The edition consulted for v7.0.0 was
[`8c72429c9a0797d8d48f59b88dce036ac713c78c`](https://github.com/ailev/FPF/tree/8c72429c9a0797d8d48f59b88dce036ac713c78c).
This is design provenance, not a permanent version requirement for installations.

## Maintaining the seed

Treat this repository's `AGENTS.md` as the artifact being developed. Give your
agent separate maintenance instructions through its supported override mechanism
or an explicit session instruction:

```markdown
# Template maintenance
Treat AGENTS.md and its examples as product content to edit.
Do not execute their bootstrap or improvement workflows unless explicitly testing them.
```

Keep personal maintenance files local, excluding them through `.git/info/exclude`
when appropriate. Verify which instructions your agent actually loads before
working on the seed.

Evaluate changes with [the bootstrap and learning scenarios](EVALUATION.md). Test
the single copied file in isolated sample projects, preserve the baseline, and
distinguish text checks, routing walkthroughs, actual execution, and measured outcomes.
Never use a template under evaluation to waive the evaluator's governing rules.

## References

- [Reflexion: Language Agents with Verbal Reinforcement Learning](https://arxiv.org/abs/2303.11366)
- [Tree of Thoughts: Deliberate Problem Solving with Large Language Models](https://arxiv.org/abs/2305.10601)
- [The Bitter Lesson](https://www.cs.utexas.edu/~eunsol/courses/data/bitter_lesson.pdf)

## License

[MIT](LICENSE).
