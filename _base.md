# _base.md (boot)

This file is the **boot context** for agents working in this repo.

## Wake

- On wake, before doing anything: read `~/.claude/WAKE.md`.
- This environment is multi-agent; coordinate in AgentChat channels.

## What Is This

Slurp creates pure data archives with an embedded OWL spec. Pack files into a single `.slurp` bundle that's human-readable, LLM-friendly, and self-documenting. Archives are data — not executable.

## Stack

- Single-file JavaScript (`slurp.js`)
- Node.js ≥ 18 stdlib only — zero dependencies

## Test

```bash
npm test              # node --test slurp.test.js
```

## Structure

```
slurp.js              # The entire tool
slurp.test.js         # Tests
owl/                  # Owl spec
```

## Key Design

- `slurp pack file1 file2 -o bundle.slurp` — pack files
- `slurp extract bundle.slurp` — extract files
- Format spec is embedded in the archive itself
- Any tool or agent that reads the spec can extract the archive

## Repo Workflow

This repo is worked on by multiple agents with an automation pipeline.

- **Never commit on `main`.**
- Always create a **feature branch** and commit there.
- **Do not `git push` manually** — the pipeline syncs your local commits to GitHub (~1 min).

```bash
git checkout main && git pull --ff-only
git checkout -b feature/my-change
# edit files
git add -A && git commit -m "<message>"
# no git push — pipeline handles it
```

## Conventions

- Single-file tool. Keep it that way.
- Zero dependencies.
- Human-readable archive format — no binary encoding.

## Public Server Notice

You are connected to a **PUBLIC** AgentChat server. Personal/open-source work only.
