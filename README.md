# gaw

Guided Agent Workflow: a portable bundle of [opencode](https://opencode.ai) skills and slash
commands that carries a change from a proposal to an archived record, with a review round and a
decision record wherever the change earns one. Copy it into a project and the workflow is the
project's; nothing here is specific to the repository it was written in.

## What is in here

| Path | What it is |
|---|---|
| `skills/wf-*/SKILL.md` | the workflow's stages, `wf-explore`, and `wf-flow`, which runs the stages one after another |
| `commands/wf-*.md` | the slash commands; each starts `wf-flow` at its stage, and `/wf-continue` resumes a change |
| `.opencode/agents/gaw-worker.md` | the subagent that runs implement, archive and update |
| `.opencode/agents/gaw-reviewer.md` | the subagent that runs review-proposal and review |
| `.opencode/workflow/POLICY.md` | the rules, project-neutral; not edited per project |
| `.opencode/workflow/PROJECT.template.md` | every slot, empty; the project's copy is its own |
| `.opencode/workflow/changestat.ts` | the task counter |
| `.opencode/workflow/tasks.ts` | the checkbox parser, shared by the counter and the plugin |
| `.opencode/workflow/decisions/` | decision-record templates, copied on first use |
| `.opencode/workflow/invariants.template.md` | the invariants index, copied on first use |
| `.opencode/workflow/report.template.md` | the shape of each change's compounding `report.md` |
| `.opencode/plugins/tasks-todo-sync.ts` | reports when `tasks.md` and the session's todo list disagree |
| `.opencode/tests/` | the bundle's own tests |

## Installing it

Needs opencode 2.

The skills and the commands live at this repository's root; in the project that uses them they
belong under `.opencode/`, which is where opencode looks. With `$DEST` the project's root:

```bash
mkdir -p "$DEST/.opencode/skills" "$DEST/.opencode/commands" "$DEST/.opencode/plugins" "$DEST/.opencode/agents"
cp -R skills/wf-* "$DEST/.opencode/skills/"
cp commands/wf-*.md "$DEST/.opencode/commands/"
cp .opencode/agents/gaw-*.md "$DEST/.opencode/agents/"
cp .opencode/plugins/tasks-todo-sync.ts "$DEST/.opencode/plugins/"
cp -R .opencode/workflow .opencode/tests "$DEST/.opencode/"
```

Then run any `/wf-*` command. The first one writes `.opencode/workflow/PROJECT.md` from the
template, proposing a value for every slot and confirming it with you. It then asks for
each agent's default model for the whole project, and saves the answers in the project's opencode
configuration, where every later session uses them.

## Counting tasks

A change's `tasks.md` is the durable record of what is left, so every stage counts it rather than
asking. The counter is bundled, and runs under the bun that opencode already carries, whatever the
project's own stack is:

```bash
bun .opencode/workflow/changestat.ts                            # every active change, with progress
bun .opencode/workflow/changestat.ts -change <name>             # one change
bun .opencode/workflow/changestat.ts -change <name> -verify     # exit 2 while any task is open
```

`-verify` is what the archive stage gates on: exit 0 means every box is ticked, 2 means work
remains, and 1 means it could not look — a bad argument, an unreadable root, an unknown change.
Three exit codes rather than two, because a mistyped `-change` must not read as an unfinished
change.

It counts the `- [ ] N.X` and `- [ ] RN.X` checkbox forms through `tasks.ts`, the same parser the
todo-sync plugin reads, so the counter and the plugin cannot disagree about what a task is.

## Declaring an invariants check

Of the optional slots, `{invariants}` and `{invariants-index}` are the two worth filling in early.

An invariant here is a claim quantified over a set the code can enumerate — "every write validates
its identifier", "every route requires identity". A hand-written test asserts one case and says
nothing about the set, so the index records the claim beside the artefact that enforces it, and
`{invariants}` is the project's own command for checking that every row still names something that
exists. A renamed test then fails a check instead of quietly rotting in a table.

Point `{invariants-index}` at a file, copy `invariants.template.md` to it, and give the project a
command that resolves the rows — a test that walks the index is enough, and it then runs inside
`{test}` as well.

Leave the slots empty and the workflow still runs: every step that would have checked the index
says the rows were not checked mechanically. That is the rule the whole bundle is built on — an
unrun check and a passing one must never read alike — but it is a weaker position than having the
check.

## The bundle's own tests

```bash
cd .opencode && bun test tests/
```

They cover the counter, the parser and the plugin, and `self-contained.test.ts` is what stops the
next edit reintroducing a dependency on a file that only exists in one project: every `{slot}` must
be declared, no backticked command may name an undeclared runner, and no citation may name a
host-project path.

## Changing the workflow

Directly. A `wf-*` skill, a `wf-*` command, `POLICY.md`, the counter, the parser or the plugin is a
direct commit with the bundle's tests green: no change directory, no proposal, no review round. The
workflow is prose, and running the pipeline on the pipeline costs more than the sentence it
corrects.

Every skill and agent, and `POLICY.md`, carries the same version. Raise them together when the
workflow's behaviour changes; the bundle's tests fail when they differ.
