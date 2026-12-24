---
name: dev
description: Implement the specs written by /flow:spec in .raquinos-flow/specs/, in parallel when they don't depend on or collide with each other and one after the other otherwise, each one by the writer agent, with its unit tests by the tester agent, and committed, then have the advisor agent review the whole branch against the plan, the specs and the ADRs before any spec is concluded. Records what was done in each spec. Use when the user wants to implement, develop, build or run the specs of the current task.
argument-hint: "[spec numbers, e.g. 002 or 000-003]"
model: opus
allowed-tools: Agent, Skill, Read, Grep, Glob, Edit(.raquinos-flow/specs/**), Bash(git *)
---

# Implement the specs

Implement the specs of the current task, in parallel when they don't depend on or collide with each other, each in its own worktree, and one after the other otherwise; then review the whole branch once, in `<root>`. This session is **the orchestrator**: it reads the specs, launches the agents, keeps the spec files up to date and commits. It never writes or changes project code, not even for a small fix, and edits only the spec files in the `.raquinos-flow/specs/` directory at the root of the worktree (`<root>`, found in step 1). It never edits anything inside `.raquinos-flow/worktrees/`: the writers and the testers work there, and the orchestrator only runs git in them (4.5).

- **All implementation and every fix** is done by the `flow:writer` agent.
- **The unit tests** are written by the `flow:tester` agent.
- **The review** is done by the `flow:advisor` agent.

Launch them with the Agent tool, using `subagent_type: "flow:writer"`, `subagent_type: "flow:tester"` or `subagent_type: "flow:advisor"`. Their model, effort and fixed rules are in the agents themselves: don't pass `model` or `effort`, and keep each brief to what is specific to the task. If the Agent tool or any of these agents isn't available, stop and tell the user; don't implement here instead.

This doesn't open a PR/MR.

Arguments from the user: $ARGUMENTS

## 1. Load the specs

- Find the root of the current worktree with `git rev-parse --show-toplevel` and call it `<root>`: the task's worktree when the task was started with `/flow:start`, or the main folder otherwise. List `<root>/.raquinos-flow/specs/` and read every spec. If the directory doesn't exist or is empty, stop and suggest `/flow:spec <task>` first.

Then check the repository, because each spec ends in a commit:

- Find the current branch with `git branch --show-current` and the default branch with `git symbolic-ref --short refs/remotes/origin/HEAD` (strip `origin/`; fall back to `main`, then `master`). On the default branch or with a detached HEAD, stop and suggest `/flow:start <description>`: specs are implemented on a work branch.
- The review base, `<base>`, is `origin/<default>`; in a repository without `origin`, it is the local `<default>`.
- The task slug, `<task-slug>`, is the current branch name with every `/` replaced by `-` (`feat/login-google` → `feat-login-google`). It names the branches of the spec worktrees (4.5) and finds the leftovers below.
- If `git status --porcelain` is not empty, stop and suggest `/flow:commit` first. The tree must be clean so that each spec's commit holds only that spec's work.
- If a merge, rebase or other multi-step git operation is in progress (`git status` says so), stop and tell the user to finish it first.

Then choose what to run:

- **Select the specs to implement**: the ones whose status is `pendente` or `em andamento`. If the arguments name spec numbers (`002`, `000 003`, `000-003`), restrict the selection to those. If nothing is left to implement, say that every spec is `concluida`, suggest `/flow:finish`, and stop.
- A selected spec that depends on a spec that is neither `concluida` nor selected can't run. Tell the user which one and why, and leave it out.
- A spec whose `## Implementação` has `**Pendências:**`, and that has no leftover (below), was kept partial: it is not implemented. Selecting it means trying it again in step 4, with those `Pendências` in the brief. Its dependants run only after that attempt comes back without a blocker; otherwise leave them out and say why.
- Any other spec already `em andamento`, and that has no leftover (below), was started by an earlier run:
  - **Already implemented**: its `**Commits:**` line lists hashes and every one is in `git log <base>..HEAD`. Don't implement it again; it goes straight to the review (step 5).
  - **Otherwise** (no `## Implementação`, no `Commits`, or hashes no longer on the branch, e.g. after a rebase or a commit made by hand): implement it in step 4, telling the `flow:writer` that the work may already be partly or fully done. Don't rely on the hashes beyond this point: if the writer reports the spec complete, it goes to the review whether or not new commits were made.

Then look for the leftovers of an earlier run of this task, before anything is implemented:

- **Find them** in two places only: the worktrees in `git worktree list` whose path is inside `<root>/.raquinos-flow/worktrees/`, and the branches in `git branch --list 'flow-dev/<task-slug>/*'`. A worktree and a branch of the same spec, `spec-<NNN>`, are one leftover. The main folder and the task worktrees in `.claude/worktrees/` (this one and the other tasks') are never leftovers: never list them as such nor offer to remove them.
- **Ask about each one**, in numeric order. Show its spec (number, title and status), whether it has uncommitted changes (`git -C <worktree> status --porcelain`; a branch without a worktree has none) and whether it has commits that aren't on the task branch (`git log --oneline HEAD..flow-dev/<task-slug>/spec-<NNN>`). Warn that integrating a leftover of a conflict repeats the conflict, so the practical way out is to discard it; and that integrating the leftover of an interrupted writer may bring half-done work, and that of a tester interrupted or stopped with a blocker may bring a failing test, which the final review (step 5) will point out. Then ask:
  1. **Integrate**: commit and cherry-pick it as in 4.5, 7, except for its "No changes" test, which doesn't apply to a leftover: remove it without integrating only when `git -C <worktree> status --porcelain` and `git log HEAD..flow-dev/<task-slug>/spec-<NNN>` are both empty. A clean worktree with commits ahead skips the commit and goes to the cherry-pick; a branch without a worktree is only cherry-picked. Use `git merge-base HEAD flow-dev/<task-slug>/spec-<NNN>` as the start of the range instead of `<batch start>`: `git cherry-pick <merge-base>..flow-dev/<task-slug>/spec-<NNN>`. A failing hook or a conflict is handled as there: the worktree and the branch stay, and the spec and the ones that depend on it don't run in this run. When it is integrated, record its hashes in `Commits`, remove the worktree and the branch, and the spec goes straight to the review (step 5), like an already implemented one; with nothing to commit nor cherry-pick, just remove them and the spec follows the rules above as if it had no leftover.
  2. **Discard**: `git worktree remove --force <root>/.raquinos-flow/worktrees/spec-<NNN>` (when there is a worktree) and `git branch -D flow-dev/<task-slug>/spec-<NNN>`. The spec, when selected, is implemented again in step 4 from the current `HEAD`, like an `em andamento` spec without commits (above).
  3. **Leave it**: keep the worktree and the branch. The spec doesn't run in this run, and neither do the ones that depend on it, directly or through other specs; tell the user which ones.
- **Never remove a leftover without the user's answer**: it may hold work that wasn't integrated. And never implement a spec that has a leftover again in `<root>`, on top of it: the rules above on `Pendências` and on `em andamento` without commits apply only to a spec without a leftover.

## 2. Gather the shared context

Collect once what every brief needs, so each one is self-contained:

- The plan: the absolute path of `<root>/.raquinos-flow/plan.md`, when it exists.
- The ADRs of the project (look in `docs/adr/`, `docs/adrs/`, `docs/decisions/`, `docs/architecture/decisions/`, `doc/adr/`, `adr/`): their **absolute** paths, and a few lines on the architecture they define. With no ADRs, describe in a few lines the architecture the code already follows.
- The stack, the folder layout and the conventions that matter for this task.
- The test framework and the convention for test files: find them with `Read`, `Grep` and `Glob`, from the manifest (`package.json`, `pyproject.toml`, `*.csproj`, `go.mod`, `Cargo.toml`, `pom.xml` and the like) and one or two existing tests: the framework, where test files live and how they are named. When there is none, note it: step 3 asks what to do.
- For each selected spec, the files and modules it is expected to create or change: paths, not "the auth module". Read the spec's `**Arquivos previstos:**` first; when the field is missing or says `a definir`, work them out from the spec's `Notas` and a look at the code. When it doesn't list the spec's test files, derive them from the test convention above (e.g. `src/auth/login.ts` → `src/auth/login.test.ts`), so step 3 sees their collisions too.

## 3. Plan the batches

Group the selected specs into **batches** of specs that can run at the same time. The specs that go straight to the review (step 1) are already implemented: they go in no batch.

Two specs can be in the same batch only when both are true:

- **No dependency** between them, direct or through other specs (`Depende de`).
- **No collision**: they don't create or change the same file, neither needs something the other one creates (a type, a function, a table, a route, a configuration key), and they don't touch the same shared registration file (routes, exports, dependency injection, migrations, lockfiles).

Judge collisions from the files gathered in step 2, so a spec without `Arquivos previstos` is batched like any other. When in doubt, treat it as a collision.

Put each spec in the earliest batch its dependencies and collisions allow, with at most 4 specs per batch; split larger ones. A batch only starts after the previous ones are done.

Show the batches to the user: for each batch, the number and title of each spec, and for each spec left alone in its batch, the reason in a few words (e.g. "depends on 001", "changes `src/routes.ts`, like 003"). Then go on without asking anything: what can run in parallel runs in parallel, and the rest runs one after the other. The one exception is a project without a test framework (step 2): ask once, now, before anything is implemented:

1. **Set up a framework**: before the first batch, launch the `flow:writer` in `<root>` to set up the default test framework of the stack (the dependency, the configuration and, in .NET, the test project), and only that, and to report the framework, the test file convention and the command that runs the tests; take the framework and the convention from that report from now on. Then commit it on its own by invoking the `flow:commit` skill with the Skill tool, with "configura o framework de testes" as the hint; if `flow:commit` stops, stop as in 4.3 and skip to the report (step 7). Then derive each spec's test files again from the new convention (step 2) and review the batches: a spec with a new collision moves to a later batch, and the user is told which one and why. If this `flow:writer` reports a blocker, ask only:
   1. **Try again**: launch the `flow:writer` once more, with the same brief plus the blocker and the user's guidance.
   2. **Stop**: commit nothing, say that the uncommitted work is in `<root>`, and skip to the report (step 7).
2. **Go on without tests in this run**: no `flow:tester` runs.
3. **Stop**: implement nothing, and skip to the report (step 7).

The choice holds until the end of the run: don't ask again.

Step 4 runs the batches in the order above, which keeps every dependency before its dependants: a batch of one spec in `<root>`, a batch of more than one in parallel, each spec in its own worktree.

## 4. Implement, batch by batch

Run the batches of step 3 in order; a batch only starts after the previous one is done. Each batch starts from a clean tree.

- **A batch of one spec** runs in `<root>`, as described in 4.1 to 4.4, with the `flow:tester` of 4.7.
- **A batch of more than one spec** runs in parallel, one `flow:writer` and one `flow:tester` per spec, each pair in the spec's own worktree, as described in 4.5.

### 4.1 Launch the writer

Set the spec's `**Status:**` to `em andamento`, note the current commit with `git rev-parse HEAD` as the spec's `<start>`, and launch the `flow:writer`. It knows nothing about this conversation; its brief must contain:

- The full text of the spec.
- The absolute path of the `plan.md`, when it exists, and of the ADRs, plus the architecture summary, the stack and conventions from step 2, and the files this spec is expected to touch.
- What the specs it depends on, and the earlier ones, already delivered (from their `## Implementação` sections), so it builds on that work.
- For a spec that was `em andamento`: that part or all of it may already be done, to check the code first, and to report it complete without changing anything when nothing is missing. For a spec with `Pendências`: those `Pendências`.
- **Where to work**: `<root>`, as an absolute path.
- For clarifications about the spec, the agent to consult is `flow:advisor`.

### 4.2 Record

When the `flow:writer` comes back, add (or replace) a section at the end of the spec, in Portuguese. Leave `**Status:**` as `em andamento` and every criterion `[ ]`: only the review in step 5 concludes a spec.

```markdown
## Implementação

- O que foi feito, em poucos itens.

**Arquivos:** `caminho/um`, `caminho/dois` (sem os arquivos de teste)

**Testes:** `caminho/um.test`: o que cada teste protege. Ou por que nenhum teste, ou por que o `tester` não rodou.

**Commits:** `abc1234`, `def5678`

**Revisão:** aprovada, com N rodadas de ajustes. Observações não bloqueantes, se houver.

**Desvios e decisões:** o que saiu diferente da spec e por quê, e cada consulta do `writer` ao `advisor`: a pergunta, a resposta e o que foi decidido. Omitir se não houver.

**Pendências:** o que falta para concluir. Omitir se não houver.
```

Leave `Revisão` out until step 6 fills it in. `/flow:finish` copies this section into the PR/MR.

When the writer comes back without a blocker, run the `flow:tester` as in 4.7, even when the writer changed nothing. When it reports a blocker, 4.4 comes first: the tester doesn't run before the user's answer there, and runs only after a "Try again" that comes back without a blocker. Write the `Testes` line from its report (or, when it doesn't run, with the reason). Only then commit (4.3).

### 4.3 Commit

- If `git status --porcelain` is empty, neither the writer nor the tester changed anything: skip the commit. The spec still goes to the review.
- Otherwise, commit the spec by invoking the `flow:commit` skill with the Skill tool, passing the spec's number and title as the hint. It splits the work into commits by domain and pushes them.
- Either way, and also when `flow:commit` stops, take the hashes from git, not from memory: list `git log --format=%h <start>..HEAD` and add them to the spec's `Commits` line, dropping any hash already there that is no longer in `git log <base>..HEAD` (a rebase by `flow:commit` rewrites them).
- If `flow:commit` stopped, stop here too, after recording the hashes, and report why: a failing hook leaves the work uncommitted; a push error leaves the commits local. Otherwise go to the next spec.

### 4.4 When the writer reports a blocker

Don't commit yet, and don't start any spec that depends on this one; the others go on afterwards. Show the user what is missing and ask:

1. **Try again**: launch the `flow:writer` once more, with the same brief plus the blocker and any guidance the user gives.
2. **Keep it as it is**: commit the partial work (4.3), without the `flow:tester` (4.7), leave the spec `em andamento` with its `Pendências`, and go on with what doesn't depend on it. In this run it stays out of the fix rounds (5.1); in a later run it is tried again (step 1).
3. **Stop**: commit nothing more and leave everything where it is. Say that the uncommitted work is in `<root>`, and skip to the report (step 7).

A blocker of the `flow:tester`, or a violation of its snapshot check, has its own options: see 4.7.

### 4.5 A batch of more than one spec

Each spec of the batch gets its own worktree, `<root>/.raquinos-flow/worktrees/spec-<NNN>`, on its own branch, `flow-dev/<task-slug>/spec-<NNN>` (`<task-slug>` from step 1). `.raquinos-flow/` is ignored by git, so the worktrees don't show up in `<root>`. Inside them, the orchestrator only runs git, with `git -C <worktree>`; it never edits a file there.

1. **Check that worktrees work**, before the first batch of more than one spec only: create the worktree of its first spec (as in 2) and check it with `git -C <worktree> rev-parse --show-toplevel`, which must print the worktree's path, and `git -C <worktree> status --porcelain`, which must succeed and be empty. If either fails, remove what was created (`git worktree remove --force <worktree>`, `git branch -D flow-dev/<task-slug>/spec-<NNN>`), tell the user that worktrees don't work here and that every spec will run one after the other, and run the remaining batches one spec at a time in `<root>` (4.1 to 4.4), batch by batch and in numeric order within each batch.
2. **Create the worktrees.** Note the commit the batch starts from with `git rev-parse HEAD`, as `<batch start>`. For each spec of the batch that doesn't have its worktree yet (the first one may already have it, from 1), set its `**Status:**` to `em andamento` and run:
   ```bash
   git worktree add -b flow-dev/<task-slug>/spec-<NNN> <root>/.raquinos-flow/worktrees/spec-<NNN> HEAD
   ```
3. **Launch the writers** of the whole batch in a single message, one `flow:writer` per spec, and wait for all of them to come back. Each brief is the one of 4.1, except for where to work:
   - **Where to work**: the absolute path of the spec's worktree, the only place it writes in.
   - **What it may read outside it**: the absolute paths of the `plan.md`, when it exists, and of the ADRs.
   Record each spec as in 4.2; its tester runs in 4, not there.
4. **Launch the testers** in a single message, one `flow:tester` per spec whose writer reported no blocker, each in the spec's worktree, as in 4.7, and wait for all of them to come back. Run the snapshot check of each one with `git -C <worktree>`. Write each spec's `Testes` line as in 4.2.
5. **Handle the blockers**, of the writers and of the testers, as in 4.6. After a "Try again" of a writer that comes back without a blocker, run that spec's `flow:tester` as in 4, before integrating.
6. **Check `<root>`** before integrating: `git status --porcelain` in `<root>` must be empty. If it isn't, an agent wrote outside its worktree: stop, integrate nothing, show the files and tell the user not to commit them (`/flow:commit` would take them to the task branch). The worktrees stay where they are.
7. **Integrate**, one spec at a time, in numeric order:
   - **Stopped** (4.6): don't integrate it, not even when it changed nothing. Keep its worktree and branch, and go on with the next spec of the batch.
   - **No changes**: if `git -C <worktree> status --porcelain` is empty, neither the writer nor the tester changed anything. Make no commit and no cherry-pick; remove the worktree and its branch (`git worktree remove --force <worktree>`, `git branch -D flow-dev/<task-slug>/spec-<NNN>`). The spec still goes to the review.
   - **Commit** the work inside the worktree, with `git -C <worktree> add -A -- <paths>` and `git -C <worktree> commit`, following the rules of `/flow:commit`: one commit per domain; message `type(domain): mensagem` in Portuguese, imperative, lowercase first letter, no trailing period, header at most 72 characters; no `Co-Authored-By`, "Generated with" or any mention of Claude, Anthropic or AI; never `--no-verify`; leave out secrets and local artifacts (`.env*`, keys, installed dependencies, build output). If a hook only reformatted files, stage them again and retry once.
   - **A failing hook**: the spec isn't integrated. Keep its worktree and branch, leave it `em andamento` with the hook's output in `Pendências`, and don't run the specs that depend on it. Go on with the next spec of the batch.
   - **Cherry-pick** the spec's commits onto the task branch, in `<root>`: note `git rev-parse HEAD` as the spec's `<start>`, then run `git cherry-pick <batch start>..flow-dev/<task-slug>/spec-<NNN>`.
   - **A conflict**: never resolve it. Note the conflicting files (`git diff --name-only --diff-filter=U`), run `git cherry-pick --abort`, keep the worktree and its branch, leave the spec `em andamento` with those files in `Pendências`, and don't run the specs that depend on it. Go on with the next spec of the batch.
   - **Integrated**: take the hashes from the task branch, `git log --format=%h <start>..HEAD`, and write them in the spec's `Commits` line. Then remove the worktree and its branch: `git worktree remove --force <root>/.raquinos-flow/worktrees/spec-<NNN>` and `git branch -D flow-dev/<task-slug>/spec-<NNN>`.
8. **Push** the task branch once every spec of the batch went through 7, by invoking the `flow:push` skill with the Skill tool, passing the numbers of the batch's specs as the hint. In a repository without `origin`, `flow:push` stops because there is nowhere to push: that isn't a failure, go on.
9. **Read the hashes again**: a rejected push makes `flow:push` run `git pull --rebase`, which rewrites them. List `git log --format='%h %s' <batch start>..HEAD`, find each integrated spec's commits by their headers, and replace the hashes in its `Commits` line. If `flow:push` stopped for any other reason, stop here too, after reading the hashes, and report why: the commits stay local.
10. **After a stop** (4.6): don't run the next batches nor the review (step 5); skip to the report (step 7).

The next batch creates its worktrees from the new `HEAD`, so it sees everything the previous batches delivered.

A spec that isn't integrated (a failing hook, a conflict, a stop) never releases the specs that depend on it, directly or through other specs: leave them out of the next batches and tell the user why.

### 4.6 When a writer or a tester of a batch reports a blocker

Ask only after every writer and every tester of the batch has come back (4.5, 3 and 4), not while the others are still running. Ask about the blockers of both together, one spec at a time, in numeric order.

A blocker of a `flow:tester`, or a violation of its snapshot check, has the meanings and options of 4.7, in the spec's worktree with `git -C <worktree>`; its **Stop** is the one below, and its **Keep it as it is** integrates like the other specs of the batch (4.5, 7).

For each spec whose writer reported a blocker, show the user what is missing and ask the same three options as in 4.4:

1. **Try again**: launch the `flow:writer` once more in the same worktree of the spec, with the same brief plus the blocker and any guidance the user gives. When it comes back, record it as in 4.2; if it reports a blocker again, ask again; otherwise run its `flow:tester` (4.5, 5).
2. **Keep it as it is**: integrate the partial work like the other specs of the batch (4.5, 7), and leave the spec `em andamento` with its `Pendências`. The specs that depend on it don't run in this run; in this run it stays out of the fix rounds (5.1); in a later run it is tried again (step 1).
3. **Stop**: stop the whole run. Ask nothing more about the other blocked specs of the batch: the ones not answered yet are treated like this one. Integrate (4.5, 6 to 9) only the specs of the batch that came back without a blocker and those the user already chose "Keep it as it is" for. This one and the blocked ones not answered yet are not integrated: their worktrees and branches stay where they are, and they stay `em andamento` with the blocker in `Pendências`. Don't run the next batches nor the review (step 5); in the report (step 7), list them and give the path of the worktree where each one's work was left.

### 4.7 The tester

The `flow:tester` works where the spec's `flow:writer` worked, after it.

- **Brief**: write the tests of the spec. Give it the full text of the spec; the writer's report and the files it changed; the stack, the test framework, the test convention and the spec's test files from step 2; the absolute paths of the ADRs; and **where to work**, as an absolute path. For a spec that was `em andamento` or had `Pendências`: that its tests may already exist.
- **Snapshot check**, around each agent the rules below name. Before launching it, run `git add -A`, `git write-tree` (note the hash as T1) and `git reset -q`, as three separate calls; if any of them fails, stop without launching the agent. After it comes back, run the same three, which give T2. `git diff --no-renames --name-status T1 T2` is what the agent created, changed or deleted.
- **Rules of the diff**, not counting the installed dependencies and artifacts the agent declared:
  - a `flow:tester` that writes or fixes tests: only test files, by the convention of step 2;
  - a `flow:tester` that only runs tests: an empty diff;
  - a `flow:writer` that fixes review findings or a failing test: no test file.
- When in doubt about a file, ask the user.
- **A violation, or a blocker the `flow:tester` reports**, is a blocker of the spec: commit nothing yet, and don't start any spec that depends on this one. Handle it as below. A failing test is never committed.
- **A violation** is undone before any option. Launch the same agent again, to restore each file outside the rules from `git show T1:<path>` (or delete it when T1 doesn't have it) and change nothing else; then check again, T1 against the new snapshot. Never restore project files yourself. If the violation persists, show it and ask only:
  1. **Try again**: launch the same agent once more to restore them, with any guidance the user gives, and check again.
  2. **Stop**: as in 4.4.
- **Bug found**: one automatic attempt before asking.
  - Launch the `flow:writer` with the brief of 4.1 plus the failure as a finding: fix only it, or answer "the test is wrong, per this passage of the spec" and change nothing.
  - When the writer fixes it, launch the `flow:tester` again to write or fix: it runs the tests and may adapt them to what the fix changed in the interface, without changing what they verify.
  - When the writer contests it, launch the `flow:tester` once with the counter-argument, to write or fix.
  - If a test still fails, or the disagreement remains, show both sides and ask:
    1. **Try again**: launch the agent the decision lies with, per the user's guidance (the `flow:writer` for the code, the `flow:tester` for the test), with that guidance; then go on as above.
    2. **Keep it as it is**: launch the `flow:tester` to remove only the failing tests; record each one in `Pendências` with its name and output, and commit the rest (4.3).
    3. **Stop**: as in 4.4.
- **No framework, or can't test without changing the code**:
  1. **Try again**: launch the `flow:tester` again, with the user's guidance.
  2. **Keep it as it is**: commit what exists (4.3), with the reason in `Pendências` and in the `Testes` line.
  3. **Stop**: as in 4.4.
- After either **Keep it as it is**, leave the spec `em andamento` with its `Pendências`, and go on with what doesn't depend on it. As in 4.4, in this run it stays out of the fix rounds (5.1) and isn't concluded; in a later run it is tried again (step 1).
- **The tester doesn't run** on a spec kept partial after a blocker of its `flow:writer` (4.4, 4.6), nor when the user chose to go on without tests (step 3). Either way, still write the `Testes` line, with the reason.

### 4.8 Before the review

After the last batch and before step 5, on the specs under review (step 5), in `<root>`. Skip it when step 5 doesn't run.

1. **Test what has no tests**: each spec under review without a `Testes` line (implemented by an earlier run, or a leftover integrated in step 1) goes through the `flow:tester` in `<root>`, as in 4.7, with its snapshot check and with the spec's `## Implementação` in the brief in place of the writer's report. The testers run one at a time, never together: each spec is committed as in 4.3, with a new `<start>` and the spec's number and "testes" as the hint, and its hashes added to `Commits`, before the next one starts. When the user chose to go on without tests (step 3), only write its `Testes` line with the reason; launch no tester.
2. **Run the task's tests on the integrated branch**: launch one `flow:tester` that only runs tests, in `<root>`, with the test files of every spec under review, and check that its diff is empty (4.7). Run it whenever a spec under review has test files in its `Testes` line, or a leftover was integrated (step 1). Its result, passed or failed with the output, goes to the brief of step 5, which assigns each failure to a spec; 5.1 fixes it.

## 5. Review the whole branch

Mandatory, and done once, after the last spec is committed and 4.8. The specs under review are every selected spec that went through step 4 in this run, or that an earlier run had already implemented (step 1), except the ones that weren't integrated (4.5: a failing hook, a conflict, a stop). Those stay out of the review and of the fix rounds, like the ones kept partial (4.4, 4.6, 4.7), and go to the user in the report (step 7). If there are none (every selected spec was left out), there is nothing to review: go to the report (step 7) and stop.

The review and its fixes run in `<root>`, one after the other: the `flow:advisor` reviews the task branch there, and each fix `flow:writer` and `flow:tester` works there, never in a spec worktree. Launch the `flow:advisor` with a brief that contains:

- **Where to review**: `<root>`, as an absolute path. The work is already committed: it is the whole branch, `git diff <base>...HEAD` and `git log <base>..HEAD`, not the uncommitted changes.
- The absolute paths of the `plan.md`, when it exists, of the spec files under review (`<root>/.raquinos-flow/specs/...`) and of the ADRs, plus the architecture summary.
- The absolute paths of the other specs of the task, as context: they are not under review, and the work of a spec that wasn't integrated isn't on the branch.
- The deviations, decisions and blockers each `flow:writer` reported, as claims to judge.
- **The tests**, as claims to judge:
  - the choice made without a test framework (step 3): set up by the `flow:writer`, or no tests;
  - the command and output each `flow:tester` of this run reported; for a spec implemented by an earlier run, its `Testes` line;
  - the old tests each `flow:tester` changed or removed, with its justification;
  - the result of the most recent run of the task's tests (4.8, 2, or the one after the last round of 5.1): passed or failed, with the output.
- That it may run the project's checks that don't write (a validator, a type check, a linter).
- **The report to send back**: a verdict; for each spec under review, each acceptance criterion as met or not met, with the evidence; the findings, each one naming the spec it belongs to, marked **code** or **test**, and **blocking** or **observation**; and each failure of that run assigned to a spec, as a finding.

### 5.1 Fix the blocking findings

If the review has blocking findings, for each spec under review that has them, in numeric order, with a new `<start>`:

- **Code findings** go to the `flow:writer`, with the brief of 4.1 plus those findings and the instruction to fix only them; then to the spec's `flow:tester` (4.7), to adapt the tests to what changed.
- **Test findings** go to the `flow:tester`, with the brief of 4.7 plus those findings; after the writer, when the spec has both.
- Each of them goes through the snapshot check of 4.7.

Then commit as in 4.3, with the spec's number and "ajustes da revisão" as the hint to `flow:commit`. From the reports, also update the spec's `Arquivos`, `Testes` and `Desvios e decisões`, including any consultation with the `flow:advisor`. Then run the task's tests again, under the same conditions as 4.8, 2, with the same check that the diff is empty, and launch the `flow:advisor` again on the whole branch (step 5), with the result of that run.

Do at most two rounds of fixes. A writer that reports a blocker during a fix follows 4.4; a tester that reports a blocker, or a violation of the snapshot check, follows 4.7. Findings on a spec that is not under review (including one that wasn't integrated, 4.5), or on one kept partial in this run (4.4, 4.6, 4.7), don't go to the writer nor to the tester: report them to the user.

### 5.2 When specs remain unconcluded

A spec isn't concluded when blocking findings on it remain after two rounds, or when one of its criteria isn't met. Show the user what is missing and ask the same three options as in 4.4: **try again** (one more round of 5.1, with any guidance the user gives), **keep it as it is** (leave it `em andamento` with its `Pendências`), or **stop** (no more fixes). Either of the last two still goes on to step 6, for what the last review confirmed, so approved specs become `concluida` and aren't reviewed again, and then to the report.

## 6. Record the review

Only now, update each spec under review from the last review:

- Mark each acceptance criterion `[x]` only when the review confirms it is met; leave the others `[ ]`.
- Set `**Status:**` to `concluida` when every criterion is met and no blocking finding on it remains. Otherwise leave it `em andamento`, with what is missing in `Pendências`.
- Fill in the `**Revisão:**` line: the verdict, the number of rounds of fixes and the observations on that spec.

## 7. Report

In a few lines: each spec with its final status, commits and tests (its `Testes` line); the `flow:advisor` verdict and the non-blocking observations worth a look; deviations and decisions the user should review; specs left `pendente` or `em andamento`, and why; uncommitted work left in `<root>`, if any; and every spec worktree left in `<root>/.raquinos-flow/worktrees/`, each with its absolute path, its spec and why it was left (a failing hook, a conflict, a stop, or an agent that wrote outside its worktree). Suggest `/flow:finish` when every spec is `concluida`.
