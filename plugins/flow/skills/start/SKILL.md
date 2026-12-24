---
name: start
description: Start a new task by creating a work branch named <type>/<short-description> from the up-to-date default branch in its own git worktree under .claude/worktrees/, and moving the session into it. The main folder stays on the default branch. Use when the user wants to begin a task, feature, fix or any new piece of work.
argument-hint: "[type] <task description>"
allowed-tools: Bash(git *), Edit(**/.claude/worktrees/.gitignore), EnterWorktree
---

# Start a task

Create the branch the task will be developed on, always cut from an up-to-date default branch, in a worktree of its own. The main folder of the repository stays on the default branch and is never changed, so several sessions can work on different tasks at the same time.

Task description from the user: $ARGUMENTS

## 1. Check the repository

- Run `git rev-parse --is-inside-work-tree`. If it is not a git repository, stop and tell the user.
- Find the main folder: the path on the first line of `git worktree list --porcelain` (strip the `worktree ` prefix). Call it `<main>`. The skill may be called from `<main>` or from inside another worktree; everything below works the same from both.
- Check for an `origin` remote with `git remote get-url origin`. If there is none, work only with local branches and skip every fetch below.
- Find the default branch: `git symbolic-ref --short refs/remotes/origin/HEAD` (strip the `origin/` prefix). If that fails, use `main` if it exists, otherwise `master`.
- Note the current branch with `git branch --show-current`. If it is not the default branch, tell the user the new branch will be cut from the default branch, not from the current one.

## 2. Build the branch name

The name is `<type>/<slug>`.

- **type**: if the arguments start with a Conventional Commits type (`feat`, `fix`, `chore`, `docs`, `refactor`, `test`, `perf`, `ci`, `build`, `style`), use it. Otherwise infer it from the description: new behaviour is `feat`, a bug is `fix`, maintenance is `chore`, and so on. When unsure, use `feat`.
- **slug**: a short summary of the description in the language the user wrote it, lowercase, accents removed, only `a-z`, `0-9` and `-`, at most 5 words and 40 characters. Example: "Adicionar login com o Google" → `feat/login-google`.
- If there is no description, ask the user what the task is before continuing.

The worktree path is `<main>/.claude/worktrees/<name>`, where `<name>` is the branch name with every `/` replaced by `-` (`feat/login-google` → `feat-login-google`). Call it `<path>`.

## 3. Handle uncommitted changes

Run `git status --porcelain` in the folder the skill was called from. If there are changes, ask the user which option they want before doing anything:

1. **Bring them to the new branch** (common when work was started on the default branch by mistake)
2. **Stash them** and leave them out of the new branch
3. **Cancel**

For options 1 and 2, run `git stash push --include-untracked -m "flow:start <branch>"` in that folder. The stash is shared by all worktrees of the repository, so option 1 applies it inside the new worktree in step 6.

## 4. Check whether the branch exists

- If `git worktree list --porcelain` has a `branch refs/heads/<branch>` line, the branch already has a worktree (the `worktree` line above it). Ask whether to enter that worktree or choose another name. To enter it, use its path as `<path>` and go to step 6.
- Otherwise, if `<branch>` exists locally (`git show-ref --verify refs/heads/<branch>`) or, when there is an `origin` remote, on the remote (`git ls-remote --heads origin <branch>`), ask whether to create the worktree from the existing branch or choose another name. To use it, in step 5 run `git worktree add <path> <branch>` instead of the `-b` command.
- For another name, build it again as in step 2 and repeat this step.

## 5. Create the worktree

- `git fetch origin --prune`
- If `<main>/.claude/worktrees/.gitignore` doesn't exist, create it with a single line `*`, so the worktrees never show up in `git status` of the main folder.
- `git worktree add --no-track -b <branch> <path> origin/<default>`. The `--no-track` keeps the new branch without an upstream, so `/flow:commit` publishes it with `git push -u origin <branch>`. Without an `origin` remote, use the local default branch: `git worktree add -b <branch> <path> <default>`.
- If the command fails, stop and show the error; never reset, force or delete anything. If a stash was made in step 3, tell the user their changes are in the stash `flow:start <branch>` and that `git stash pop` in the folder they came from brings them back.

Don't run `git switch` or `git pull` in the main folder, and don't push the branch here; `/flow:commit` publishes it on the first commit.

## 6. Enter the worktree

- If the user chose option 1 in step 3, run `git stash pop` inside the worktree (`git -C <path> stash pop`). If it fails (a conflict, or an untracked file that already exists on the new branch), git keeps the stash entry: stop, show the files it reported, and tell the user the worktree path and that their changes are still in the stash `flow:start <branch>`.
- Move the session into the worktree with the `EnterWorktree` tool, passing `path: <path>`.
- If the tool isn't available or fails, tell the user the worktree path and the command to open a session in it: `cd <path> && claude`.

## 7. Report

Tell the user in a few lines the branch that was created (or reused), which branch it was cut from and its commit, the worktree path, whether the session is already in it, and whether the stashed changes were brought along or are still stashed.

Don't start working on the task: don't read or change code, plan, or suggest an implementation. Stop after the report and wait for the user.
