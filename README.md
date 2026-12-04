# Portable Documentation Orchestrator

**Your codebase has habits. Write them down.**

Every repository has its own way of doing things: where errors go, how tests are named, which module owns the state, and why one directory still uses tabs. This system gives a coding agent a repeatable process for reading those details and turning them into documentation people can actually use.

The whole workflow lives in [one Markdown file](final-portable-documentation-orchestrator.md). Give it to an agent with access to your repository, choose the scope, and let it inspect the source.

## What it helps with

- **Get your bearings.** Find behavior by task, symbol, or source path, with citations back to the implementation.
- **Keep the local style intact.** Capture naming, formatting, error handling, tests, async patterns, and other conventions for each file and across the codebase.
- **See what a change touches.** Follow documented callers, consumers, shared state, and verification points.
- **Hand over useful context.** Give a teammate or the next agent session a starting point and a focused reading path.
- **Keep the docs maintainable.** Store observations once, generate linked views, and revisit the affected records when code changes.

Mixed conventions stay visible. Configured rules, written instructions, and patterns actually present in the code are recorded separately. Every claim needs evidence and a clear scope; unsupported claims get left out instead of becoming guesses or “unknown” filler. Inspection coverage is recorded explicitly.

## Try it

Download [the orchestrator](final-portable-documentation-orchestrator.md), make it available to your coding agent, and use a prompt like this:

```text
Read final-portable-documentation-orchestrator.md and follow it to document
this repository in docs/codebase/. Inspect every included readable file
for coding style and implementation patterns. Keep application files
unchanged and use static inspection only.
```

The agent needs permission to read your source and write the documentation directory. You can also request an audit, a refresh, or context for a specific task.

## What comes out

| Output | What you use it for |
| --- | --- |
| `README.md` | Orientation and a starting prompt for future sessions |
| `STYLE.md` | Shared conventions, exact file scopes, and local variations |
| `cri/by-task.md` | Finding a task, name, or symbol |
| `cri/by-source.md` | File style profiles and links to every citing card |
| `cri/areas/` | Behavior cards, relationships, and supporting evidence |
| `cri/records.jsonl` | The canonical records behind the generated views |
| `MAINTENANCE.md` | Inspection coverage, checks, and update history |

Python is optional. The embedded Python renderer makes output repeatable and checks record structure. An agent can use equivalent tooling or the same templates without Python; it must report which checks it actually performed.

The workflow supports one agent or authorized delegation. It requires static source inspection and documentation review, so its results depend on the agent's access and the evidence it reads.

Start with the code. Leave the next person a map.
