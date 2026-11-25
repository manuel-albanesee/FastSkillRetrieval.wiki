# Development

```bash
uv sync --frozen --extra dev
uv run python -m pytest -q
uv run ruff check src tests
```

Current status: 368 passed, 1 skipped (the skipped test is platform-specific).

## Project layout

| Path | Contents |
|---|---|
| `src/fastskillretrieval/` | registry, catalog, ingestion, planner, CLI, MCP server, agent install and hide tools |
| `src/fastskillretrieval/assets/` | prompt hook (`fsr-hook.cjs`) and the `fsr-agent-listing` mod |
| `tests/` | acceptance and regression tests |
| `schemas/` | JSON schemas for contracts |
| `examples/` | sample skills, candidate metadata, MCP config template |
| `scripts/` | benchmarks, verification scripts, `hook_eval.cjs` |
| `doc/` | design notes, evaluations and the Italian guide |
| `plans/` | implementation plans |

## Scope and limits

This is version 0.3. Byte counts used for budgets are a conservative estimate, not a tokenizer count. The host verification matrix does not certify generalized preloading or permission enforcement, and automatic planner dispatch is deliberately absent. See [`doc/Capability_Host_Verification.md`](https://github.com/manuel-albanesee/FastSkillRetrieval/blob/main/doc/Capability_Host_Verification.md).