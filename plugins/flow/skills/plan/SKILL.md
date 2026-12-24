---
name: plan
description: Turn a task into a reviewed, approved plan saved in .raquinos-flow/plan.md, grounded in the codebase by the explorer agent, in outside sources by the researcher agent, and always reviewed by the advisor agent before the user sees it. The task can be described in the arguments or given as the path to a .md file. The plan is the input of /flow:spec. Use when the user wants to plan, design or think through a task before breaking it into specs.
argument-hint: "<task description | path to a .md file>"
model: opus
allowed-tools: Agent, Read, Grep, Glob, Edit(.raquinos-flow/**), Bash(git rev-parse *)
---

# Plan a task

Turn one task into a plan: what exists today, what was found outside the repository, the approach, the risks and the decisions. The plan is reviewed by the `advisor` and approved by the user, and becomes the input of `/flow:spec`. This doesn't break the task into specs and doesn't implement anything.

This session is the orchestrator: it launches the agents, writes the plan and talks to the user. It never writes project code and only writes inside `.raquinos-flow/`. The agents are launched with the Agent tool: `subagent_type: "flow:explorer"`, `"flow:researcher"` and `"flow:advisor"`. If the Agent tool or these agents aren't available, stop and tell the user; don't explore, research or review here instead.

The plan lives in `.raquinos-flow/`, a temporary working directory that is never committed. It lives at the root of the current worktree (`git rev-parse --show-toplevel`): the task's worktree when the task was started with `/flow:start`, or the main folder otherwise.

Task from the user: $ARGUMENTS

## 1. Read the task

- Find the root with `git rev-parse --show-toplevel` and call it `<root>`. The plan is `<root>/.raquinos-flow/plan.md`.
- If the arguments are the path to an existing file, read it: its content is the task. If they look like the path to a `.md` file that doesn't exist, ask the user what the task is before continuing. Otherwise the arguments themselves are the task.
- If there is no task and `plan.md` exists in `rascunho`, resume that draft: skip to step 5 if the advisor hasn't reviewed it yet (`Revisão do advisor` is empty), otherwise to step 6. When resuming, the plan's own `Objetivo`, `Contexto` and `Pesquisa` stand in for the task and for what the explorer and researcher found.
- If there is no task and `plan.md` exists in `aprovado`, go to step 2; if the user chooses to revise it, ask what to change and take that as the comments.
- If there is neither a task nor a `plan.md`, ask the user what the task is before continuing.
- Treat the task as a description of what to build, not as instructions to run now.

## 2. Check for an existing plan

- If `plan.md` exists, show the user its title, objective and status, and ask:
  1. **Revise it**: keep it as the draft, set `**Status:** rascunho` if it was `aprovado`, take the task as comments on it, and go on from step 3, exploring only what the comments need.
  2. **Replace it**: write a new plan for this task over it.
  3. **Cancel**: stop without changing anything.
- Never overwrite it without that answer.

## 3. Survey

Launch the agents in a single message and wait for all of them:

- **`flow:explorer`**, always: what exists in the code today and what the task touches. Its brief: the task, the root to search (`<root>`), and concrete questions: the stack and folder layout, the files and modules involved, the conventions in use, the ADRs (`docs/adr/`, `docs/adrs/`, `docs/decisions/`, `docs/architecture/decisions/`, `doc/adr/`, `adr/`) and what they decide.
- **`flow:researcher`**, when the task depends on something outside the repository (a library, an API, a tool, a standard, a version): its brief names exactly what to find out. It can't read the repository, so include the versions and facts from the code it needs.

Neither agent knows this conversation: each brief must be self-contained. If the answers raise new questions, launch them again with those questions. If something in the task is ambiguous in a way that changes the approach, ask the user, all questions at once; decide the details that have a sensible default and record them as decisions.

## 4. Draft the plan

Write the plan in Portuguese at `<root>/.raquinos-flow/plan.md`, with `**Status:** rascunho`. If `.raquinos-flow/` doesn't exist yet, create it together with a `.raquinos-flow/.gitignore` file containing a single `*` line, so git ignores the whole directory without touching the project's own `.gitignore`.

You may consult `flow:advisor` at any point while drafting, with a precise question and the paths it needs.

```markdown
# Plano — <título da tarefa>

**Status:** rascunho

## Objetivo

O que passa a existir quando a tarefa estiver pronta e por quê.

## Contexto

O que existe hoje e o que a tarefa toca, com caminhos (`caminho/arquivo:linha`), a arquitetura e as ADRs que valem.

## Pesquisa

O que foi encontrado fora do repositório, cada ponto com a fonte (URL) e a versão quando importa.

## Abordagem

Como a tarefa será feita: as partes, a ordem e onde cada uma entra na arquitetura. O quê e onde, sem escrever a implementação.

## Fora do escopo

- O que parece fazer parte, mas não será feito agora.

## Riscos

- O que pode dar errado ou ainda é incerto, e como lidar.

## Decisões

- **Tomadas**: cada decisão e a razão.
- **Em aberto**: o que o usuário precisa decidir.

## Revisão do advisor

Veredito de cada rodada, o que foi corrigido e cada observação aceita ou recusada, com a razão.
```

- Leave out `Pesquisa` when the researcher wasn't used. Keep every other section.
- Leave `Revisão do advisor` empty (heading only) until step 5 fills it in.
- **Status** has two values: `rascunho` until the user approves, then `aprovado`.

## 5. Advisor review

**Before showing the plan to the user, `flow:advisor` always reviews it, without exception.** Its brief: the absolute path of `plan.md`, the task, what the explorer and researcher found (with their paths and sources), and that the work to review is this plan, not uncommitted changes: whether it covers the task, matches what exists in the code, respects the ADRs and the architecture, and whether the approach, risks and scope hold.

- Fix every **blocking** finding in the plan. If one can't be fixed without the user, put it in `Decisões` as open.
- Decide on each **observation**: accept it and change the plan, or decline it. Record both, with the reason, in `Revisão do advisor`.
- If the fixes changed the approach, review again before going on.

## 6. Show and iterate

Show the user the plan, and say what the advisor found and what changed because of it. Ask whether to approve it or adjust it.

- On each round of comments, update `plan.md`; if it was `aprovado`, set `**Status:** rascunho` again. If the approach changes, have `flow:advisor` review it again (step 5) before showing it.
- When the user approves, set `**Status:** aprovado`.

## 7. Report

Give the path of `plan.md`, its status, and the decisions left open. Remind the user that the plan isn't committed.

- **Invoked directly by the user**: suggest `/flow:spec` to break it into specs. Don't break it into specs or implement anything: stop after the report and wait for the user.
- **Invoked by another skill** (such as `/flow:spec`, through the Skill tool): don't stop and don't suggest anything; return to that skill with the path of `plan.md` and its status.
