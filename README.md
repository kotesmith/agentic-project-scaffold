<div align="center">

### agentic-project-scaffold

*context that survives longer than the chat window*

</div>

<div align="center">

![License](https://img.shields.io/badge/license-MIT-000000?style=flat)
![Markdown](https://img.shields.io/badge/format-Markdown-000000?style=flat&logo=markdown&logoColor=white)
![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=flat&logo=anthropic&logoColor=white)
![Model_Agnostic](https://img.shields.io/badge/model-agnostic-1a1a1a?style=flat)

</div>

---

## The problem this solves

AI coding agents are stateless between sessions. Every new chat, every model swap, every context reset, the agent shows up with no memory of the conventions you already established: how errors get handled, what's out of scope, why a decision was made the way it was. You end up re-explaining the same project rules over and over, or worse, an agent quietly reinvents a convention that already exists three files over.

This gets worse, not better, the more agents you use. A task planned in one model, executed by a fast cheap model, and reviewed by a careful expensive one, each one showing up cold, is a recipe for silent drift.

The fix isn't a longer system prompt. It's putting the project's actual memory on disk, where every agent reads it before doing anything, regardless of which model it is or which session it's in.

## The pattern

Three files, same convention every time:

**`CLAUDE.md`** (or your primary agent's equivalent) — the canonical constraints. Architecture decisions, hard rules, things that are true regardless of which task is running. Updated rarely, read constantly.

**`AGENTS.md`** — a mirror of the above for any non-Claude agent (Cline running a different model, a different assistant entirely). Keeps every agent working from the same rules instead of each interpreting the primary doc differently, or worse, not reading it at all because it wasn't addressed to them.

**`PLAN.md`** — ephemeral, one per task, rewritten fresh every time. Not a running log, not a roadmap. A short-lived scratch document that says: here's what this specific task is, here's the approach, here's what's affected, here's done-when. Thrown away and rebuilt the next task, on purpose. A stale plan lying around is worse than no plan.

## The one line that makes it work

Every prompt you write, regardless of task, regardless of which agent or model is executing it, opens with the same instruction:

```
Read CLAUDE.md, AGENTS.md, and PLAN.md at the repo root first,
then write a fresh PLAN.md for this task before starting,
same convention as always.
```

That's the whole trick. Not clever, just consistent. The agent orients itself against real project state before touching anything, and leaves a record of its own reasoning behind for whoever, or whatever, picks up next. Including you, a year later, with no memory of why you did that thing that way.

## Why this actually matters for multi-model workflows

The expensive part of switching between models mid-project isn't the model, it's the context loss. If your conventions live in chat history, a model swap means starting over. If your conventions live in these three files, a model swap costs nothing, the next agent reads the same files the last one did and picks up exactly where it left off.

This is what makes it reasonable to route cheap, fast models at mechanical tasks and expensive, careful ones at ambiguous or security-sensitive tasks, without every handoff between them being a fresh briefing.

## Quickstart

1. Copy `templates/CLAUDE.md`, `templates/AGENTS.md`, and `templates/PLAN.md` into your repo root.
2. Fill in `CLAUDE.md` with your project's actual hard constraints, stack, and non-negotiables. Keep `AGENTS.md` as a mirror unless a specific agent genuinely needs different framing.
3. Start every prompt with the line above.
4. Let `PLAN.md` get rewritten every task. Don't fight this, it's supposed to be disposable.

```
templates/
  CLAUDE.md   - project constraints, filled in once, updated rarely
  AGENTS.md   - mirror of CLAUDE.md for non-primary agents
  PLAN.md     - ephemeral per-task scratch doc, rewritten every time
```

## What this isn't

Not a project management tool. Not a replacement for real documentation aimed at humans. Not a guarantee an agent won't still make mistakes, it will, this just means the mistakes happen with real context instead of guessed context.

## License

MIT. Take it, change it, ship it.

<div align="center">
<sub>extracted from actual production use, not written as a theoretical template</sub>
</div>
