# flow

A task workflow for git that works with both GitHub and GitLab.

| Skill | What it does |
| :- | :- |
| `/flow:start [type] <description>` | Creates `<type>/<short-description>` from the up-to-date default branch in its own git worktree at `.claude/worktrees/<slug>` (the branch name with `/` → `-`) and moves the session into it. The main folder stays on the default branch, so several tasks can run at the same time |
| `/flow:plan <task \| file.md>` | Turns a task (described inline or in a `.md` file) into a plan in `.raquinos-flow/plan.md`: what exists today, what was found outside the repository, the approach, the risks and the decisions. The `explorer` agent surveys the code and, when the task depends on a library, API or standard, the `researcher` looks it up; the `advisor` always reviews the plan before you see it. Iterates with you until you approve it; writes no specs and implements nothing. The plan is the input of `/flow:spec` and is never committed |
| `/flow:spec [task \| file.md \| guidance]` | Breaks the approved plan in `.raquinos-flow/plan.md` into small, ordered specs in `.raquinos-flow/specs/`, named `<NNN>_spec_<title>.md`, each listing the files it is expected to create or change, test files included when known, which `/flow:dev` uses to tell which specs can run in parallel. Without an approved plan, starts `/flow:plan` first, with the task from the arguments or resuming the draft; with one, takes the arguments as guidance for the breakdown. Reads the project's ADRs first so the specs follow its architecture; when no ADR covers it, asks which architecture to use and can record it as an ADR. The `advisor` reviews the breakdown before it is shown for approval; implements nothing. The directory lives at the root of the current worktree, so each task has its own, and is never committed |
| `/flow:dev [spec numbers]` | Implements the specs in the task's `.raquinos-flow/specs/` in batches: specs with no dependency between them and no file in common run in parallel, up to 4 per batch, one `writer` agent and then one `tester` agent per spec, each pair in its own spec worktree; the rest run one after the other, in numeric order. The orchestrator commits each parallel spec in its worktree, cherry-picks it into the task branch in numeric order and pushes after each batch; a spec that runs alone is committed and pushed with `/flow:commit`. Spec worktrees left by an interrupted run can be integrated, discarded or left. After the last batch, the `advisor` reviews the whole branch against the plan, the specs, the ADRs and the architecture, and the `writer` and the `tester` fix the blocking findings, in up to two rounds. A spec becomes `concluida` only after that review. After each `writer`, the `tester` writes the spec's unit tests, only those that catch real bugs and only in test files, and the tests go into the spec's commit; a failing test is never committed. Without a test framework, asks once whether to set one up or go on without tests. Before the review, the task's tests run on the integrated branch, and the review and its fixes cover code and tests. Needs a clean tree on a work branch |
| `/flow:commit [hint]` | Splits the changes into one commit per domain as `type(domain): mensagem` (in Portuguese) and pushes after each commit. On the default branch, only `chore`/`docs`/`ci`/`build`/`style` go straight in |
| `/flow:push [hint]` | Pushes the current branch as work in progress, without opening a PR/MR. Runs `/flow:commit` first when there are uncommitted changes |
| `/flow:finish [keep]` | Bumps the version (semver) if it wasn't bumped, opens the PR/MR to the default branch, with the plan (status, objective and approach) and each spec of the task (title, status, what was done, acceptance criteria) recorded in its description, waits for the pipeline and merges it. Then removes the task's worktree with its `.raquinos-flow/` and the spec worktrees `/flow:dev` left, with their branches, updates the default branch in the main folder and deletes the branch. Asks before going on when a spec isn't complete or when `/flow:dev` left spec worktrees. `keep` keeps the branch. Conflicts are reported, never resolved; when it stops before the merge, the worktree stays |

## Agents

The session you type the commands in is the **orchestrator**. `/flow:plan`, `/flow:spec` and `/flow:dev` run it on the latest Opus for that turn. It reads the plan and the specs, launches the agents, writes inside `.raquinos-flow/`, commits, integrates the writers' and the testers' work into the task branch and talks to you; it never writes project code. The work goes to five agents, launched as `flow:<name>`:

| Agent | Model | Tools | Role |
| :- | :- | :- | :- |
| `advisor` | Fable 5.2, high effort | `Read`, `Grep`, `Glob`, `Bash` | Read-only reviewer: reviews every plan and every breakdown before you see them, and the whole branch after `/flow:dev` implements it, against the plan, the specs, the ADRs and the architecture. Returns a verdict and findings marked blocking or observation |
| `writer` | Opus, medium effort | `Read`, `Grep`, `Glob`, `Edit`, `Write`, `Bash`, `Agent` | Implements one spec, or fixes the review findings on it, in the work directory it is given, and leaves the changes uncommitted; it never commits. In `/flow:dev`, several writers can run at the same time, one per spec of a parallel batch, each in its own spec worktree; the orchestrator commits their work and integrates it into the task branch |
| `tester` | Opus, medium effort | `Read`, `Grep`, `Glob`, `Edit`, `Write`, `Bash` | Writes the unit tests of the spec the `writer` has just implemented, in the same work directory, after it: only tests that catch real bugs, and only in test files; zero tests is a valid result, with the reason. Can also just run the tests it is pointed at. Reports a bug it finds without touching the code, and leaves the changes uncommitted |
| `explorer` | Sonnet, medium effort | `Read`, `Grep`, `Glob` | Answers questions about the codebase with file paths and line numbers |
| `researcher` | Sonnet, medium effort | `WebSearch`, `WebFetch` | Looks up documentation, APIs, versions and standards outside the repository, with the source of every claim |

Who talks to whom:

- The orchestrator talks to every agent.
- The `writer` answers the orchestrator and may consult the `advisor` when its spec is unclear.
- The `advisor` answers whoever called it: the orchestrator or the `writer`.
- The `tester`, the `explorer` and the `researcher` only answer the orchestrator.

What the tools enforce: the `advisor`, `tester`, `explorer` and `researcher` have no `Agent` tool, so they can't call anyone, and of them only the `tester` has `Edit` and `Write`. What is a rule in the prompts: the `writer` consulting only the `advisor` (Claude Code can't limit a subagent to one agent type), the `tester` writing only in test files, which the orchestrator checks on the diff after each run, the `advisor` using `Bash` only to read the diff and the history, and the orchestrator not writing code, which the skills state.

## One worktree per task

`/flow:start` creates each task in its own git worktree at `.claude/worktrees/<slug>`, inside the main folder of the repository, where `<slug>` is the branch name with `/` replaced by `-` (`feat/login-google` → `.claude/worktrees/feat-login-google`). The folder is ignored by git. The main folder stays on the default branch and is never changed.

Each worktree has its own `.raquinos-flow/`, so `/flow:plan`, `/flow:spec`, `/flow:dev` and `/flow:finish` only see the plan and the specs of their task. `/flow:finish` removes the worktree after the merge.

When `/flow:dev` runs a batch of specs in parallel, each spec gets a **spec worktree** at `.raquinos-flow/worktrees/spec-<NNN>` inside the task's worktree, on its own branch `flow-dev/<task-slug>/spec-<NNN>`, where `<task-slug>` is the task branch name with `/` replaced by `-`. They are temporary: the orchestrator commits the spec there, cherry-picks it into the task branch and removes the worktree and its branch. They are never pushed to the remote. A spec worktree is left behind only when its spec couldn't be integrated (a failing hook, a conflict or a stopped run); the next `/flow:dev` offers to integrate, discard or leave it, and `/flow:finish` removes it after the merge.

To work on another task at the same time, open a second Claude Code session in the main folder and run `/flow:start` there. To get back to a task that already has a worktree, open a session in it:

```bash
cd .claude/worktrees/<slug> && claude
```

## Installation

```bash
claude plugin marketplace add renato-aq/raquinos-dev-kit
claude plugin install flow@raquinos-dev-kit
```
