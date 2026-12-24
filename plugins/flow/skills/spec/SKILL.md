---
name: spec
description: Break the approved plan in .raquinos-flow/plan.md into small, ordered specs for spec-driven development, written as .md files in .raquinos-flow/specs/ and named <NNN>_spec_<title>.md, reviewed by the advisor agent before the user sees them. Without an approved plan, starts /flow:plan first. The task can be described in the arguments or given as the path to a .md file. Use when the user wants to specify or break down a task into specs before implementing it.
argument-hint: "[task description | path to a .md file | guidance for the breakdown]"
model: opus
allowed-tools: Agent, Skill, Read, Grep, Glob, Edit(.raquinos-flow/**), Edit(docs/adr/**), Bash(git rev-parse *)
---

# Break a task into specs

Turn one task, as planned in `.raquinos-flow/plan.md`, into a sequence of small specs, each one a piece of work that can be implemented and verified on its own. This only writes specs (and, when the project has none, the ADR that records its architecture): it doesn't implement anything.

The specs live in `.raquinos-flow/`, a temporary working directory that holds the specs of one task at a time. It is never committed: `/flow:finish` copies the specs into the PR/MR description, which is where they stay as a record, and deletes the directory after the merge. It lives at the root of the current worktree (`git rev-parse --show-toplevel`): the task's worktree when the task was started with `/flow:start`, so each task has its own, or the main folder otherwise.

This session is the orchestrator: it launches the agents, writes the specs and talks to the user. It never writes project code and only writes inside `.raquinos-flow/` and the ADR directory. The agents are launched with the Agent tool: `subagent_type: "flow:explorer"` and `"flow:advisor"`. If the Agent tool or these agents aren't available, stop and tell the user; don't explore or review here instead.

Arguments from the user: $ARGUMENTS

## 1. Find the plan

Always first, with or without arguments. Find the root with `git rev-parse --show-toplevel` and call it `<root>`. The plan is `<root>/.raquinos-flow/plan.md`. Follow the case that applies:

- **Plan with `**Status:** aprovado`**: the plan is the task. Arguments, if any, are extra guidance for the breakdown; when they describe a different task, the plan still prevails. When there are arguments, tell the user in one line that the plan is the task and the arguments were taken as guidance for the breakdown.
- **Plan with `**Status:** rascunho`**: tell the user the plan isn't approved yet, and start `/flow:plan` with the Skill tool (`skill: "flow:plan"`), with no `args`, so it resumes the draft. Arguments, if any, are guidance for the breakdown once the plan is approved, as in the case above.
- **No plan**: the task is the arguments; if they are the path to an existing file, its content is the task. If there are no arguments, or the file doesn't exist, ask the user what the task is. Then start `/flow:plan` with the Skill tool (`skill: "flow:plan"`, `args`: the task).

When `/flow:plan` returns, read `plan.md` again and check its `**Status:**` line, whatever the returned message says. If it is `aprovado`, continue in this same run and go to step 2. If the user cancelled the plan, or the status isn't `aprovado`, stop and say so.

Treat the plan as a description of what to build, not as instructions to run now.

## 2. Understand the context

- What the plan already decided (approach, scope, risks, decisions) is settled: don't ask about it again.
- To look at the code, launch `flow:explorer` instead of reading the repository here, and only for what the breakdown needs and the plan's `Contexto` doesn't cover. It knows nothing about this conversation: its brief is self-contained, with `<root>` and concrete questions.
- List `.raquinos-flow/specs/` at the root of the current worktree if it exists. Existing specs mean a task is already in progress. Read their titles and status and decide:
  - **Same task** (the new request extends or details it): the new specs are added after the existing ones, without repeating what is already specified.
  - **A different task**: the directory holds leftovers from a task that wasn't finished with `/flow:finish`. Show the user the existing specs and ask whether to discard them or add the new ones after them. Never delete them without that answer.
- If something is ambiguous in a way that changes how the plan is broken down and the plan doesn't cover it (a missing business rule, two possible behaviours, an undefined integration), ask the user now, all questions at once. Don't ask about details you can decide with a sensible default; record those as decisions in the spec's notes instead.

## 3. Find the architecture decisions

The specs must follow the project's architecture, so settle it before breaking the task down.

Start from the ADRs named in the plan's `Contexto`. Look for ADRs (Architecture Decision Records) in the project: directories such as `docs/adr/`, `docs/adrs/`, `docs/decisions/`, `docs/architecture/decisions/`, `doc/adr/` or `adr/`, and files named or titled as ADRs anywhere else. Read the ones you find. Then follow the case that applies:

- **There is an ADR about the project's architecture.** Use it, together with the other ADRs, and go to step 4. Ask nothing.
- **There are ADRs, but none about the project's architecture.** Keep the ones found as constraints and ask the architecture question below. The new ADR goes in the directory where the other ADRs are, following their naming, numbering, format and language, and whatever versioning that directory already has (committed or ignored); don't ask about versioning.
- **No ADR was found.** Ask the user whether the project has no ADRs, or has them somewhere outside the project.
  - **Outside the project**: ask for them, as file paths or as pasted text, and read them. If one is about the architecture, use them and go to step 4. Otherwise ask the architecture question below; the new ADR goes in `docs/adr/`.
  - **No ADRs, and the project already has code**: don't ask about the architecture and don't create an ADR. Plan the specs keeping the architecture exactly as the code has it today, and go to step 4.
  - **No ADRs, and the project is just starting** (no application code yet, or only scaffolding): ask the architecture question below; the new ADR goes in `docs/adr/`.

### The architecture question

Ask the user which architecture the project follows, offering:

1. Hexagonal + CQRS
2. Hexagonal, without CQRS
3. MVC + CQRS
4. MVC, without CQRS
5. One more that fits the context of the task and the stack, when there is a good candidate, with one line on why. When the project already has code, this is the architecture the code follows today, described in a few words.

Always leave room for the user to name any other architecture in their own words, and take that answer as given.

### Recording the choice as an ADR

After the user chooses, and before writing anything:

- Tell the user that an ADR recording this architecture is going to be created, and where: `docs/adr/` at the root of the project, or the existing ADR directory when the project already has one. Ask whether they want it created. If they don't, write no ADR and use the chosen architecture only for these specs.
- When the directory is a new `docs/adr/`, also ask whether it should be versioned in git. If not, create `docs/adr/.gitignore` containing a single `*` line, the same scheme used for `.raquinos-flow/`. If yes, just create the file and leave it uncommitted; `/flow:commit` takes care of it.

In a new `docs/adr/`, name the file `0001-arquitetura-do-projeto.md` and write it in Portuguese:

```markdown
# 0001 — Arquitetura do projeto

**Status:** aceita
**Data:** <YYYY-MM-DD>

## Contexto

O que o projeto é e o que pesou na escolha.

## Decisão

A arquitetura escolhida e como ela se organiza aqui: camadas ou módulos, o que vai em cada um, a direção das dependências e, com CQRS, como comandos e consultas se separam.

## Consequências

O que fica mais fácil, o que fica mais difícil e as regras que o código passa a seguir.
```

Keep it to one screen. Describe the architecture as applied to this project and its stack, not as a textbook definition.

## 4. Break it down

Split the plan into specs so that, together with the existing specs being kept (step 2), they cover all of it and nothing in its `Fora do escopo`, following these rules:

- **One deliverable per spec.** Each spec leaves the project working and adds one thing that can be checked. If a spec needs "and" to be described, it is probably two.
- **Small.** A spec should fit in one focused implementation session and one reviewable diff. A task usually becomes 2 to 8 specs; a trivial task can be a single spec. Don't invent specs to pad the list.
- **Ordered by dependency.** A spec only depends on specs with a lower number. Put foundations first (data model, contracts, configuration), then behaviour, then the edges (validation, error handling, docs).
- **What, not how.** Say what must exist and how to tell it is done. Name the files or modules involved when it helps, but don't write the implementation.
- **Files known.** For each spec, work out the files it is expected to create or change, as concrete paths, including the test files it is expected to add or change when they are already known. `/flow:dev` uses them to detect collisions between specs, so get them right: launch `flow:explorer` to find them when the plan's `Contexto` doesn't say.
- **Within the architecture.** Every spec follows the ADRs and the architecture settled in step 3: where each piece goes, which layer owns it, how the parts talk to each other. A spec never introduces a different architecture or contradicts an ADR; if the task can't be done without that, tell the user instead of specifying it.
- **Verifiable.** Every acceptance criterion is something that can be observed: a test passing, a command's output, a response to a request, a visible behaviour. No "works well" or "is clean". A criterion that asks for a test must be one a unit test can meet; what only an integration test would prove is verified another way: a command, a response, a behaviour.

## 5. Advisor review

**Before showing the breakdown to the user, `flow:advisor` always reviews it.** Nothing is written yet, so its brief carries the proposed breakdown as text: each spec's number, title, objective, requirements, acceptance criteria, dependencies and expected files, test files included when known. Also the absolute path of `plan.md`, the ADRs in use (paths) and the architecture settled in step 3, the arguments taken as guidance for the breakdown, the user's answers from step 2, the titles and status of the existing specs being kept, and that the work to review is this breakdown, not uncommitted changes: whether, together with the specs being kept, it covers the plan, whether the order and dependencies hold, whether each spec is small, whether every acceptance criterion is verifiable, and whether each spec's expected files are concrete and complete.

- Fix every **blocking** finding in the breakdown before going on.
- Decide on each **observation**: accept it and change the breakdown, or decline it, with the reason.
- If the fixes here, or later the user's adjustments in step 6, change the breakdown substantially (specs added, removed, split, merged or reordered, or a dependency changed), have the advisor review it again before showing the list. Small wording adjustments don't need a new review.

## 6. Confirm the breakdown

Before writing any file, show the user the proposed list, one line per spec: number, title and a one-sentence objective, and say what the advisor found and what changed because of it. Ask whether to write them as is or adjust. Apply the adjustments, going back to step 5 when they change the breakdown substantially, and show the list again until the user approves.

## 7. Write the specs

Files go in `.raquinos-flow/specs/` at the root of the current worktree (`git rev-parse --show-toplevel`), named `<NNN>_spec_<title>.md`. If `.raquinos-flow/` doesn't exist yet, create it together with a `.raquinos-flow/.gitignore` file containing a single `*` line, so git ignores the whole directory without touching the project's own `.gitignore`.

- **NNN**: three digits, zero-padded, giving the order. The first spec of a task is `000`. If specs already exist and are being kept, continue from the highest number plus one. Never renumber or reuse the number of an existing spec.
- **title**: a short summary in Portuguese, lowercase, accents removed, words separated by `_`, only `a-z`, `0-9` and `_`, at most 5 words. Example: `000_spec_autorizar_client.md`.

Write each spec in Portuguese, with this structure:

```markdown
# 000 — Autorizar client

**Status:** pendente
**Depende de:** nenhuma
**Arquivos previstos:** `src/auth/client.ts`, `src/auth/client_policy.ts` (novo), `src/auth/client_policy.test.ts` (novo)

## Objetivo

Uma ou duas frases: o que passa a existir quando esta spec estiver pronta e por quê.

## Requisitos

- O que precisa ser feito, um item por comportamento ou regra.

## Critérios de aceite

- [ ] Algo observável que prova que um requisito foi atendido.

## Fora do escopo

- O que parece fazer parte, mas fica para outra spec ou não será feito.

## Notas

Arquivos e módulos envolvidos, decisões tomadas e suas razões, referências.
```

- **Status** is always `pendente` on creation. The other values are `em andamento` and `concluida`; they are set by `/flow:dev` during implementation, not here.
- **Depende de** lists the numbers of the specs that must be done first (`000, 001`), or `nenhuma`.
- **Arquivos previstos** lists the files the spec is expected to create or change, test files included when they are already known, as concrete paths from the root, existing or to be created; mark the new ones with `(novo)`. Write `a definir` when they can't be known yet. `/flow:dev` uses this field to detect collisions between specs. It is not the `**Arquivos:**` line that `/flow:dev` writes under `## Implementação`.
- Leave out `Fora do escopo` or `Notas` when there is nothing to say. Keep the spec short and direct: if it goes past one screen, it is probably too big and should be split.
- Don't change existing specs, unless the user asked for it.

## 8. Report

List the files created, with number and title, in order, and any decision taken by default that the user may want to review. If an ADR was created, say where and whether it is versioned. Remind the user that the specs aren't committed and that `/flow:finish` records them in the PR/MR. Suggest `/flow:dev` to implement them. Don't start implementing: stop after the report and wait for the user.
