# Getting started

## Requirements

- Python 3.13 and [uv](https://docs.astral.sh/uv/) for the framework.
- Node.js 22.5 or newer for the agent hook, which reads the index with `node:sqlite`.
- No API keys, no network, no LLM calls.

## Install from source

```bash
uv sync --frozen --extra dev
uv run python -m fastskillretrieval --help
```

Try it on the bundled example skills:

```bash
uv run python -m fastskillretrieval --source-root examples/skills --state .fsr \
  --session demo inventory --refresh
```

## Use it with Claude Code or Codex

```bash
fastskillretrieval install --agent claude      # or: --agent codex
```

`install` registers the prompt hook, adds the `/fsr-init-index` command and builds the index (`init-index --if-stale`), so the first prompt after installing is already covered. Codex requires you to trust the new hook once from its `/hooks` screen.

`install` also leaves a marker file, `~/.fsr/installed-<agent>`. On the first session (Claude Code) or the first prompt (Codex) afterwards, the hook shows a one-time message inviting you to run `/fsr-init-index`, then deletes the marker. It is a `systemMessage`: only you see it, and it adds nothing to the model's context. Re-run `/fsr-init-index` after installing new plugins.

Details: [[Agent-Hook]], [[CLI-Reference]], [[Configuration]].

## How the registry works

```
 source root            registry (state dir)                 client
 skills/<name>/  -->  discover -> submit -> publish  -->  search / load / resource
 SKILL.md             validated metadata, snapshots,       CLI  or  MCP over stdio
                      FTS5 index, session budgets
```

1. `discover` scans an authorized source root (one skill per subfolder, each with `SKILL.md`).
2. `submit` attaches reviewed metadata: description, aliases, capabilities, use-when conditions, exclusions, technologies.
3. `publish` builds complete snapshots, then activates the catalog in one SQLite transaction.
4. `search` returns at most five capability cards ranked by BM25; `load` and `resource` emit the full instructions only for what was selected.

Guarantees: results are deterministic, every published capability is an immutable hashed snapshot (a tampered package returns `stale_reference`), cards and per-session output have hard byte limits, and source folders are never modified or executed.