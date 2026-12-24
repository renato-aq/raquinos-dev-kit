# raquinos-dev-kit

A Claude Code plugin marketplace with Renato Aquino's development skills.

## Installation

Add the marketplace once:

```bash
claude plugin marketplace add renato-aq/raquinos-dev-kit
```

Then install the plugin you want:

```bash
claude plugin install <plugin>@raquinos-dev-kit
```

Or, from inside a Claude Code session:

```
/plugin marketplace add renato-aq/raquinos-dev-kit
/plugin install <plugin>@raquinos-dev-kit
```

## Plugins

| Plugin | Description |
| :- | :- |
| [flow](plugins/flow) | Task workflow for git: start a branch, plan the task and break it into specs, implement and test them with agents, commit with Conventional Commits, and finish with a PR/MR on GitHub or GitLab |

### flow

| Skill | What it does |
| :- | :- |
| `/flow:start [type] <description>` | Creates `<type>/<short-description>` from the up-to-date default branch in its own git worktree at `.claude/worktrees/<slug>` (the branch name with `/` → `-`) and moves the session into it. The main folder stays on the default branch, so several tasks can run at the same time |
| `/flow:plan <task \| file.md>` | Turns a task (described inline or in a `.md` file) into a plan in `.raquinos-flow/plan.md`: what exists today, what was found outside the repository, the approach, the risks and the decisions. The `explorer` agent surveys the code and, when the task depends on a library, API or standard, the `researcher` looks it up; the `advisor` always reviews the plan before you see it. Iterates with you until you approve it; writes no specs and implements nothing. The plan is the input of `/flow:spec` and is never committed |
| `/flow:spec [task \| file.md \| guidance]` | Breaks the approved plan in `.raquinos-flow/plan.md` into small, ordered specs in `.raquinos-flow/specs/`, named `<NNN>_spec_<title>.md`, each listing the files it is expected to create or change, test files included when known, which `/flow:dev` uses to tell which specs can run in parallel. Without an approved plan, starts `/flow:plan` first, with the task from the arguments or resuming the draft; with one, takes the arguments as guidance for the breakdown. Reads the project's ADRs first so the specs follow its architecture; when no ADR covers it, asks which architecture to use and can record it as an ADR. The `advisor` reviews the breakdown before it is shown for approval; implements nothing. The directory lives at the root of the current worktree, so each task has its own, and is never committed |
| `/flow:dev [spec numbers]` | Implements the specs in the task's `.raquinos-flow/specs/` in batches: specs with no dependency between them and no file in common run in parallel, up to 4 per batch, one `writer` agent and then one `tester` agent per spec, each pair in its own spec worktree; the rest run one after the other, in numeric order. The orchestrator commits each parallel spec in its worktree, cherry-picks it into the task branch in numeric order and pushes after each batch; a spec that runs alone is committed and pushed with `/flow:commit`. Spec worktrees left by an interrupted run can be integrated, discarded or left. After the last batch, the `advisor` reviews the whole branch against the plan, the specs, the ADRs and the architecture, and the `writer` and the `tester` fix the blocking findings, in up to two rounds. A spec becomes `concluida` only after that review. After each `writer`, the `tester` writes the spec's unit tests, only those that catch real bugs and only in test files, and the tests go into the spec's commit; a failing test is never committed. Without a test framework, asks once whether to set one up or go on without tests. Before the review, the task's tests run on the integrated branch, and the review and its fixes cover code and tests. Needs a clean tree on a work branch |
| `/flow:commit [hint]` | Splits the changes into one commit per domain as `type(domain): mensagem` (in Portuguese) and pushes after each commit. On the default branch, only `chore`/`docs`/`ci`/`build`/`style` go straight in |
| `/flow:push [hint]` | Pushes the current branch as work in progress, without opening a PR/MR. Runs `/flow:commit` first when there are uncommitted changes |
| `/flow:finish [keep]` | Bumps the version (semver) if it wasn't bumped, opens the PR/MR to the default branch, with the plan (status, objective and approach) and each spec of the task (title, status, what was done, acceptance criteria) recorded in its description, waits for the pipeline and merges it. Then removes the task's worktree with its `.raquinos-flow/` and the spec worktrees `/flow:dev` left, with their branches, updates the default branch in the main folder and deletes the branch. Asks before going on when a spec isn't complete or when `/flow:dev` left spec worktrees. `keep` keeps the branch. Conflicts are reported, never resolved; when it stops before the merge, the worktree stays |

## Layout

```text
.
├── .claude-plugin/
│   └── marketplace.json      # catalog: lists the plugins and where to fetch them
└── plugins/
    └── <plugin>/
        ├── .claude-plugin/
        │   └── plugin.json   # plugin manifest
        ├── README.md
        └── skills/
            └── <skill>/
                └── SKILL.md
```

## Development

Validate the marketplace and each plugin before pushing:

```bash
claude plugin validate .
claude plugin validate --strict ./plugins/<plugin>
```

To test locally the way a user would:

```bash
claude plugin marketplace add ./
claude plugin install <plugin>@raquinos-dev-kit
```

Edits to local plugins take effect in the next session or after `/reload-plugins`.

## License

[MIT](LICENSE)
