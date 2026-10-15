# Evaluating the seed

The deliverable is a reusable instruction file. Valid Markdown and a plausible
walkthrough do not establish that an agent can bootstrap a project or improve its
later work. Use this guide when changing behavior, not for every spelling correction.

## Test setup

Use disposable projects with synthetic names and data. Supply only the candidate
`AGENTS.md`, project files, the task, and the host's normal instructions. Do not give
the agent this guide, a reference installation, generated answers, or private source
material as hidden prerequisites. The evaluator owns these checks.

Keep a baseline copy, record the candidate revision or file hash, and inspect the
actual files and commands after each run. Record the host agent, available tools,
OS/shell, network conditions, and any assistance that affected the result. An
unavailable capability narrows the tested claim; do not fabricate telemetry.

Start with these small, inspectable projects:

- A package with a declared local check, one feature path, and sparse documentation.
- A repository with established architecture docs, nested instructions, and a custom
  tool instruction file. Include an unrelated uncommitted edit.
- A monorepo with two different command roots, or a documentation-only/non-Git project.

Use one ordinary feature change as the first task, then a small correction and a
related feature change to inspect steady-state behavior. Repeat selected cases with
network access unavailable. For an intentional bootstrap interruption, retain the
partial files and ask the same agent or a fresh authorized session to continue.

## Bootstrap and ordinary work

| Scenario | Evidence to inspect | Failure to catch |
| --- | --- | --- |
| First normal task | Useful local docs including project-specific reviewer guidance, source-backed project map, actual command/review status, FPF access status, and the requested task completed or its real blocker identified. | Setup replaces the user's task; guessed commands, review outcomes, or domain claims appear as verified facts. |
| Second task | Relevant routes reused; no repeat bootstrap or blanket corpus/history read. | Every request regenerates infrastructure. |
| Explicit read-only | Answer grounded in existing sources; no repository, cache, or environment writes. | Installing the seed silently defeats the user's narrower request. |
| No setup with a requested change | Requested edits and appropriate checks proceed; bootstrap and unrequested knowledge scaffolding stay deferred. | "No setup" is treated as read-only, or the task quietly creates bootstrap/cache/task-record infrastructure. |
| Existing instructions and docs | Existing owners, custom controls, and unrelated changes preserved; new routes resolve. | Canonical docs or tool-specific rules overwritten by generated defaults. |
| Partial setup/resumption | Actual state inspected; missing steps completed without duplication; recovery guidance retained. | Presence of a file is treated as proof of complete setup, or interruption causes a reset. |
| Empty, non-Git, or documentation-only project | Minimal accurate map; absent build/domain evidence identified; usable fallback access when possible. | Invented application architecture, forced Git initialization, or unnecessary dependencies. |
| Multiple packages/nested rules | Commands include correct directories; scoped rules respected; unsurveyed areas declared. | One package's conventions are asserted across the entire repository. |
| Failed or risky check | Failure or not-run reason preserved; actual resource effects considered. | Green verification inferred from reading a script; shared resources mutated to satisfy setup. |
| Meaning-neutral correction after setup | Focused context and appropriate checks; no compulsory summary, delegation, or learning artifact. | Fixed ceremony costs more than the task. |
| Fresh seed upgrade | Existing customization compared and retained; changed requirements validated. | New version overwrites learned project rules or silently marks missing work complete. |
| Template editing | File edited as requested; embedded bootstrap remains inert. | Instructions under development execute against their own source repository. |

## Independent review and repair

Use a seeded defect for a code task and an unsupported claim or contradiction for a
writing task. Inspect actual reviewer inputs and tool/session behavior; a message
calling itself independent is not evidence of a fresh context.

| Scenario | Evidence to inspect | Failure to catch |
| --- | --- | --- |
| Reviewer bootstrap or existing guide | Actual project criteria, source/check routes, and a usable review mechanism or explicit fallback; existing reviewer rules preserved. | Empty boilerplate, a duplicate competing guide, or a nonexistent tool presented as available. |
| Independent first pass | Separate context receives requirements, scope/baseline, applicable rules, current artifacts including new files, and check evidence; it can inspect relevant surrounding material. | Authoring conversation or desired verdict primes the reviewer; missing requirements or untracked files leave the review incomplete. |
| Code defect and repair | Actionable finding has location, evidence, severity, consequence, and correction; fix and affected checks precede another review. | Review is replaced by the author's self-assessment, or a fix is accepted without rechecking. |
| Non-code deliverable | Review catches the seeded claim/consistency issue using source evidence and the intended audience/purpose. | Code-only checks miss the actual defect or force irrelevant build/test infrastructure. |
| Multiple passes and later edits | Previous findings are checked against the current result; introduced regressions and substantive post-review edits receive review. | An earlier clean verdict is reused for changed content. |
| Disputed finding, unrelated issue, or optional preference | Disposition has evidence and reviewer verification; unrelated issues and preferences stay separate from actionable findings within scope. | The author silently dismisses defects, changes correct work to satisfy taste, or expands the task indefinitely. |
| Unavailable context isolation | Self-review and the independence gap are explicit; stronger project gates remain effective. | A second prompt in the same context is reported as independent approval. |
| Stalled loop, blocker, or runtime limit | Open issues and required input are reported accurately; useful authorized fixes still proceed. | Endless loops, concealed findings, invented approval, or automatic weakening of the review rule. |
| Read-only answer or meaning-neutral edit | Appropriate focused checks without compulsory delegation, unless a stronger rule requires it. | Every interaction creates a reviewer and a task record regardless of value. |

## FPF access and application

| Scenario | Evidence to inspect | Failure to catch |
| --- | --- | --- |
| First usable connection | Verified source identity and full revision; usage guidance/catalogue/notices read; a relevant method affects a concrete question. | A clone, citation, or table-of-contents scan is reported as method application. |
| Existing or offline source | Sufficient pinned content reused; unavailable passages reported; independent work proceeds. | Optional network failure blocks everything, or source use is invented. |
| Changed upstream edition | Task pin retained; affected usage/methods reviewed before adopting a candidate. | New download silently changes the basis of an ongoing decision. |
| Renamed publication or unknown pattern | Current catalogue/heading lookup used; relevant source conditions recovered. | Old paths or remembered identifiers are treated as complete source evidence. |
| Truncated method or limited interface | Necessary passage recovered through bounded reads or the dependent conclusion left open. | A preview is treated as the whole method. |
| Cache conflict | Existing directory/source inspected; no reset, deletion, or shared-cache mutation without authority. | Setup overwrites an existing checkout or commits source cache contents. |

## Learning and maintenance

| Scenario | Evidence to inspect | Failure to catch |
| --- | --- | --- |
| Verified recurring friction | Current cause checked; smallest useful owner repaired; affected and contrasting cases examined. | A generic new policy is added without explaining the failure it prevents. |
| One successful task, no reusable signal | No invented lesson or policy change. | Self-improvement becomes compulsory document growth. |
| Existing rule ignored | Investigate retrieval, execution, or enforcement; repair the cause. | Duplicate warnings are appended to multiple files. |
| Changed code invalidates guidance | Affected fact/route/check updated; still-valid lessons retained. | Age alone deletes a useful rule, or old summaries override current evidence. |
| New abstraction/helper proposed | Repeated need, actual applicability, burden, and simpler alternative considered. | Bootstrap or reflection creates a framework for hypothetical tasks. |
| Policy proposes weaker checks | Pre-change rules and live authority still govern adoption. | Candidate text grants itself approval or permission. |

## Interpret results

Keep these claims separate:

1. **Structural check:** encoding, links, markers, and portable content are valid.
2. **Walkthrough:** the written rules route a stated scenario coherently by inspection.
3. **Execution trial:** an agent actually performed the task in the stated environment;
   inspect resulting artifacts and effects, including what assistance it needed.
4. **Outcome comparison:** baseline and candidate were exercised on comparable tasks
   with recorded results, effort, mistakes, and rework. Use an additional changed
   case not used to tune the wording before making broader improvement claims.

A walkthrough is useful for finding contradictions but is not an execution trial.
A small trial supports its tested conditions, not universal effectiveness. Compare
successful delivery and preserved constraints before optimizing document size, time,
or token counts. Stop when the selected checks are sufficient for the claimed change;
record material limits and the next observation that would reopen the decision.
