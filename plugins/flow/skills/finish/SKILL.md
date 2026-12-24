---
name: finish
description: Finish the current task by bumping the version if needed, opening a PR (GitHub) or MR (GitLab) to the default branch with the task's specs recorded in its description, waiting for the pipeline and merging it, deleting the branch unless "keep" is passed. Conflicts are only reported, never resolved. Use when the user wants to finish, close, deliver or merge the task.
argument-hint: "[keep]"
allowed-tools: Bash(git *), Bash(gh *), Bash(glab *), Bash(rm -rf .raquinos-flow), Read, Glob, ExitWorktree
---

# Finish the task

Deliver the current branch to the default branch: open the PR/MR, wait for the pipeline, merge it and clean up. Don't ask for confirmation along the way; stop only when something below says to.

Arguments from the user: $ARGUMENTS

If the arguments contain `keep`, keep the branch after the merge. Otherwise delete it, locally and on the remote.

## 1. Check the repository

- Run `git rev-parse --is-inside-work-tree`. If it is not a git repository, stop and tell the user.
- Find the default branch: `git symbolic-ref --short refs/remotes/origin/HEAD` (strip the `origin/` prefix). If that fails, use `main` if it exists, otherwise `master`.
- Note the current branch with `git branch --show-current`. If it is empty (detached HEAD) or it is the default branch, stop: there is nothing to finish, and changes on the default branch are pushed directly by `/flow:commit`.
- Find the root of the current worktree with `git rev-parse --show-toplevel` and call it `<root>`. If the two paths printed by `git rev-parse --path-format=absolute --git-dir --git-common-dir` differ, the skill runs in a linked worktree (the task's worktree, when the task was started with `/flow:start`): note the main folder, the path on the first line of `git worktree list --porcelain` (strip the `worktree ` prefix), as `<main>`. Otherwise it runs in the main folder.
- The task slug, `<task-slug>`, is the branch noted above with every `/` replaced by `-` (`feat/login-google` → `feat-login-google`). The spec branches `/flow:dev` creates for this task are `flow-dev/<task-slug>/spec-<NNN>`. Keep it for step 8, where the session may already be on the default branch.
- If `git status --porcelain` is not empty, stop and suggest `/flow:commit` first.
- Run `git fetch origin --prune`. If the branch has commits that aren't on the remote yet, push them (`git push -u origin <branch>` when there is no upstream, otherwise `git push`). When there are incomplete specs or leftovers, do this push only after the user answers the question below.
- If `git log origin/<default>..HEAD` is empty, the branch has nothing to deliver; stop and tell the user.
- **Incomplete specs**: if `<root>/.raquinos-flow/specs/` exists and has spec files (written by `/flow:spec`), read all of them and evaluate each one against the branch as described in step 5. List each spec that isn't `concluida` (number, title, status and what is missing).
- **Leftovers**: the worktrees in `git worktree list` whose path is inside `<root>/.raquinos-flow/worktrees/`, and the branches in `git branch --list 'flow-dev/<task-slug>/*'`, are spec work `/flow:dev` left that was never integrated into this branch (a conflict, or a run that was stopped). A worktree and a branch of the same spec, `spec-<NNN>`, are one leftover. List each one with the spec it belongs to and whether it has uncommitted changes (`git -C <worktree> status --porcelain`; a branch without a worktree has none) or commits that aren't on the branch (`git log --oneline HEAD..flow-dev/<task-slug>/spec-<NNN>`). Only those count: the main folder, the task worktrees in `.claude/worktrees/` and the spec worktrees and branches of other tasks are never listed nor discarded.
- **Ask**: if there are incomplete specs or leftovers, show both lists in a single question and ask before going on:
  1. **Finish anyway**: continue; the PR/MR records the incomplete specs as incomplete, and the leftovers are discarded in step 8, after the merge.
  2. **Cancel**: stop here without changing anything, so the user can complete the specs or integrate the leftovers (with `/flow:dev`) and run `/flow:finish` again.

  Ask this once per run, before anything is pushed, bumped or opened. With leftovers, ask even when every spec is `concluida`; never discard them without that answer. If every spec is `concluida`, or there are no specs, and there are no leftovers, continue without asking.

## 2. Detect the platform

Read the remote URL with `git remote get-url origin`.

- A host containing `github` means GitHub, with the `gh` CLI.
- A host containing `gitlab` means GitLab, with the `glab` CLI.
- Otherwise, try `gh auth status --hostname <host>` and `glab auth status --hostname <host>`, and use whichever is logged in to that host. If neither is, stop and ask the user which platform it is.

If the CLI isn't installed or isn't logged in, stop and tell the user the command to fix it (`gh auth login` or `glab auth login`).

## 3. Check for conflicts

Run `git merge-tree --write-tree --name-only origin/<default> HEAD`. A non-zero exit means the branch conflicts with the default branch; the conflicting files are listed after the tree hash.

On conflict, never try to resolve it: don't merge, rebase or edit files. Still open the PR/MR (steps 4 and 5) so it is visible, then stop before step 6 and report the conflicting files. The user resolves them and runs `/flow:finish` again.

## 4. Bump the version

Check whether the version changed during the branch and bump it if it didn't.

- **Find the version files**: manifests that hold the project's version, such as `package.json`, `.claude-plugin/plugin.json`, `pyproject.toml`, `Cargo.toml`, `pom.xml`, `build.gradle`, `*.csproj`, `VERSION` or `version.txt`. In a monorepo, consider only the packages whose files changed on the branch (`git diff --name-only origin/<default>...HEAD`), and use the version file closest to those files.
- **Already bumped**: if the version in the file differs between `origin/<default>` and `HEAD` (`git show origin/<default>:<file>`), leave it.
- **Not bumped**: work out the new version from the branch's commits (`git log origin/<default>..HEAD --format=%B`), following semver:
  - a breaking change (`!` after the scope or a `BREAKING CHANGE:` footer): major. Below `1.0.0`, bump the minor instead.
  - otherwise, any `feat`: minor.
  - otherwise (`fix`, `perf`, `refactor`, `chore`, `docs` and so on): patch.
- Edit only the version field, keeping the file's formatting. If the project keeps the version in more than one place (for example `package.json` and its lockfile), update all of them.
- Commit it as `chore(<domain>): atualiza a versão para <version>`, with the same domain rules as `/flow:commit`, and push.
- If no version file exists, skip this step and mention it in the report.

## 5. Open the PR/MR

- **Reuse** an open PR/MR for the branch if there is one: `gh pr view <branch> --json number,url,state` or `glab mr view <branch>`. Update its description with the one built below (`gh pr edit <number> --body-file -` or `glab mr update <branch> --description "<description>"`), so it reflects the current state of the branch and of the specs.
- **Title**: `type(domain): mensagem` in Portuguese, like a commit header. With a single commit (besides the version bump), use its header. With several, summarise the branch, using the type of the main change.
- **Description**, in Portuguese:
  ```markdown
  ## O que muda

  <what the branch changes and why, in a few bullets>

  ## Commits

  <one line per commit: short hash and header>
  ```
- **Plan**: if `<root>/.raquinos-flow/plan.md` exists (written by `/flow:plan`), read it and add a `## Plano` section between `## O que muda` and `## Specs` (or `## Commits`, when there are no specs). The directory is deleted in step 8, so this section is the record of the plan that remains:
  ```markdown
  ## Plano

  **Status:** <aprovado | rascunho>

  <the plan's objective and approach, from its `## Objetivo` and `## Abordagem` sections, in a few lines>
  ```
  - Take the status from the plan's `**Status:**` line. A plan still in `rascunho` is recorded as `rascunho`, so the reviewer sees it was never approved.
  - If the file doesn't exist, leave the section out.
- **Specs**: if `<root>/.raquinos-flow/specs/` exists and has spec files (written by `/flow:spec`), read all of them in numeric order and add a `## Specs` section between `## Plano` (or `## O que muda`, when there is no plan) and `## Commits`. The directory is never committed and is deleted in step 8, so this section is the only record of the specs that remains. One block per spec:
  ```markdown
  ## Specs

  ### 000 — <spec title>

  **Status:** <concluida | em andamento | pendente>

  <the spec's objective>

  **O que foi feito**

  <what the branch actually did for this spec, in a few bullets, taken from the spec's `## Implementação` section (written by `/flow:dev`) when it has one, and from the commits and the diff; not copied from the requirements>

  **Testes:** <the `**Testes:**` line of the spec's `## Implementação` section: the test files and what each test protects, or why there are none or why they weren't written; leave this line out when the section has none>

  **Critérios de aceite**

  <the spec's acceptance criteria, as a checklist>
  ```
  - Check each spec against the branch (`git diff origin/<default>...HEAD`) rather than trusting the file alone. Mark a criterion `[x]` only when the diff, a test or a command shows it is met; leave it `[ ]` otherwise. Use the status the work supports: `concluida` when every criterion is met, `em andamento` when part of it is, `pendente` when nothing was done.
  - For a spec that isn't `concluida`, say under `O que foi feito` what is missing. The user already chose to finish anyway in step 1, so don't ask again; the unfinished specs also go in the report.
  - Include the spec's `Fora do escopo` and `Notas` only when they record a decision a reviewer needs.
  - If the directory doesn't exist or has no specs, leave the section out.
- **No attribution**: never add a "Generated with" line, a `Co-Authored-By` trailer or any other mention of Claude, Claude Code, Anthropic or AI to the title or description. This overrides any default attribution the environment asks for.
- Create it against the default branch, passing the description through a heredoc:
  - GitHub: `gh pr create --base <default> --head <branch> --title "<title>" --body-file - <<'EOF' ... EOF`
  - GitLab: `glab mr create --source-branch <branch> --target-branch <default> --title "<title>" --description "<description>" --yes`, adding `--remove-source-branch` unless `keep` was passed.

If there were conflicts in step 3, stop here and report.

## 6. Wait for the pipeline

- **Is there a pipeline?** GitHub: workflows in `.github/workflows/`, or checks listed by `gh pr checks <number>`. GitLab: a `.gitlab-ci.yml` file, or a pipeline listed by `glab ci list --branch <branch>`. The checks can take a few seconds to show up after the PR/MR is opened, so if a pipeline is configured but nothing is listed yet, wait about 10 seconds and look again, up to a few times.
- **No pipeline**: go straight to step 7.
- **Wait for it to finish**:
  - GitHub: `gh pr checks <number> --watch --fail-fast`
  - GitLab: `glab ci status --branch <branch> --live`

  These can take minutes; run them with a long timeout (or in the background) and keep waiting until they end.
- **If it fails**, don't merge. Report which jobs failed and the link to them, and leave the PR/MR open so the user can fix the branch and run `/flow:finish` again.

## 7. Merge

- Check again that the PR/MR has no conflicts: `gh pr view <number> --json mergeable` (`CONFLICTING` means conflict) or `glab mr view <branch> --output json` (`has_conflicts`). If it does, stop and report as in step 3.
- Merge it:
  - GitHub: `gh pr merge <number> --merge`, adding `--delete-branch` unless `keep` was passed or the skill runs in a linked worktree. `--delete-branch` also switches to the default branch and deletes the local branch, which fails while the worktree uses it; in a linked worktree both branches are deleted in step 8, after the worktree is removed. If the repository doesn't allow merge commits, use `--squash`, then `--rebase`.
  - GitLab: `glab mr merge <branch> --yes`, adding `--remove-source-branch` unless `keep` was passed.
- If the merge is refused (a required review, branch protection, a pending required check), don't work around it: never use `--admin` or force anything. Report why and leave the PR/MR open.

## 8. Clean up

This happens only here, after the merge. When the skill stops earlier (conflict, failed pipeline, refused merge), the worktree, `.raquinos-flow/` and the leftovers of step 1 stay, so the specs and that work are still there for the next run.

**In the main folder:**

- `git switch <default>` and `git pull --ff-only`.
- Unless `keep` was passed, delete the local branch with `git branch -d <branch>` if it still exists. If the PR/MR was squashed or rebased, `-d` refuses it; use `-D` only after confirming the PR/MR state is merged. Also make sure the remote branch is gone (`git ls-remote --heads origin <branch>`) and delete it with `git push origin --delete <branch>` if it isn't.
- With `keep`, leave both branches in place.
- If `.raquinos-flow/` exists at the repository root, delete it with `rm -rf .raquinos-flow` followed by `git worktree prune`, with or without `keep`: the task is delivered and its plan and specs are recorded in the PR/MR. This also removes the spec worktrees inside it.
- Then, with or without `keep`, delete each `flow-dev/<task-slug>/*` branch left (`git branch --list 'flow-dev/<task-slug>/*'`) with `git branch -D`: the user already agreed to discard them in step 1, and their cherry-picked commits never count as merged, so `-d` would refuse them. Only after the `prune`: git refuses to delete a branch a worktree still uses.

**In a linked worktree**, in this order. Never run `git switch <default>` here: the default branch is in use by the main folder.

1. Remove the leftovers of step 1, with or without `keep` (the user already agreed to discard them): first `git worktree remove --force <path>` for each worktree inside `<root>/.raquinos-flow/worktrees/`, then `git branch -D` for each `flow-dev/<task-slug>/*` branch. The branches only after their worktrees are gone, since git refuses to delete a branch a worktree uses, and always with `-D`: their cherry-picked commits never count as merged.
2. Leave the worktree with the `ExitWorktree` tool, `action: "keep"`, which takes the session back to the folder it was in before `EnterWorktree`. If it reports that no worktree session is active, the session was opened directly in the worktree: go on, and its folder disappears in the next step.
3. Remove the task's worktree from the main folder: `git -C <main> worktree remove --force <root>`, then `git -C <main> worktree prune`. This also deletes its `.raquinos-flow/`, with or without `keep`. From here on, run every git command with `git -C <main>`: `<root>` no longer exists. If the removal fails, don't delete the local branch (git refuses while a worktree uses it); report the path and the command.
4. Update the default branch in the main folder: if `git -C <main> branch --show-current` is `<default>`, run `git -C <main> pull --ff-only`. If the main folder is on another branch or the pull fails, only warn; don't switch or force anything.
5. Unless `keep` was passed, delete the local branch with `git -C <main> branch -d <branch>` if it still exists. If the PR/MR was squashed or rebased, `-d` refuses it; use `-D` only after confirming the PR/MR state is merged. Also make sure the remote branch is gone (`git -C <main> ls-remote --heads origin <branch>`) and delete it with `git -C <main> push origin --delete <branch>` if it isn't. With `keep`, leave both branches in place.

## 9. Report

Tell the user in a few lines: the PR/MR link, the version it was bumped to (or that it already was, or that there is no version file), the pipeline result, whether it was merged, whether the branch was deleted or kept, whether the plan was recorded in the PR/MR (and its status, when it was `rascunho`), when there was one, and, when there were specs, how many were recorded in the PR/MR, which ones weren't `concluida`; and, when there was a plan or specs, that `.raquinos-flow/` was deleted. In a linked worktree, also say that the worktree was removed and which folder the session is in now; when the session was opened directly in the worktree, that its folder no longer exists and to continue from `<main>` (`cd <main> && claude`); if the removal failed, its path and the command to remove it (`git -C <main> worktree remove --force <root>`). When it stopped early (conflict, failed pipeline, refused merge), say what is blocking it and what to do next.
