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
| [flow](plugins/flow) | Task workflow for git: start a branch, commit with Conventional Commits, and finish with a PR/MR on GitHub or GitLab |

### flow

| Skill | What it does |
| :- | :- |
| `/flow:start [type] <description>` | Creates `<type>/<short-description>` from the up-to-date default branch in its own git worktree at `.claude/worktrees/<slug>` (the branch name with `/` → `-`) and moves the session into it. The main folder stays on the default branch, so several tasks can run at the same time |
| `/flow:spec <task \| file.md>` | Breaks a task (described inline or in a `.md` file) into small, ordered specs in `.raquinos-flow/specs/`, named `<NNN>_spec_<title>.md`. Reads the project's ADRs first so the specs follow its architecture; when no ADR covers it, asks which architecture to use and can record it as an ADR. Shows the breakdown for approval before writing; implements nothing. The directory lives at the root of the current worktree, so each task has its own, and is never committed |
| `/flow:dev [spec numbers]` | Implements the specs in the task's `.raquinos-flow/specs/`, one subagent (Opus 5.5, medium effort) per spec. Works out which specs can run in parallel and asks whether to run them one after the other or in parallel batches, each spec in its own git worktree inside the task's worktree. Every spec is reviewed by another, read-only subagent (Fable 5.2, high effort) against the spec, the ADRs and the architecture before it is concluded, then committed and pushed. Writes no tests |
| `/flow:commit [hint]` | Splits the changes into one commit per domain as `type(domain): mensagem` (in Portuguese) and pushes after each commit. On the default branch, only `chore`/`docs`/`ci`/`build`/`style` go straight in |
| `/flow:push [hint]` | Pushes the current branch as work in progress, without opening a PR/MR. Runs `/flow:commit` first when there are uncommitted changes |
| `/flow:finish [keep]` | Bumps the version (semver) if it wasn't bumped, opens the PR/MR to the default branch, with each spec of the task (title, status, what was done, acceptance criteria) recorded in its description, waits for the pipeline and merges it. Then removes the task's worktree with its `.raquinos-flow/`, updates the default branch in the main folder and deletes the branch. Asks before going on when a spec isn't complete or `/flow:dev` left unintegrated worktrees. `keep` keeps the branch. Conflicts are reported, never resolved; when it stops before the merge, the worktree stays |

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
