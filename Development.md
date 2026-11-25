# Development

```bash
uv sync --frozen --extra dev
uv run python -m pytest -q
uv run ruff check src tests
```

Current status: 384 passed, 1 skipped (the skipped test is platform-specific).

## Project layout

| Path | Contents |
|---|---|
| `src/fastskillretrieval/` | registry, catalog, ingestion, planner, CLI, MCP server, agent install and hide tools, agent description quality (`agent_quality.py`) |
| `src/fastskillretrieval/assets/` | prompt hook (`fsr-hook.cjs`) and the `fsr-agent-listing` mod |
| `tests/` | acceptance and regression tests |
| `schemas/` | JSON schemas for contracts |
| `examples/` | sample skills, candidate metadata, MCP config template |
| `scripts/` | benchmarks, verification scripts, `hook_eval.cjs`, `agent_eval.cjs` |
| `doc/` | design notes, evaluations and the Italian guide |
| `plans/` | implementation plans |

## Evaluating the hook

- `scripts/hook_eval.cjs` replays the labelled prompts in `scripts/hook_eval_cases.json` against your index and reports named hits, injected bodies, wasted injections and negative prompts.
- `scripts/agent_eval.cjs` measures agent retrieval with `scripts/agent_eval_cases.json` (45 positive and 7 negative prompts): recall@3, top-1 and false positives. The expected names are agents from one specific installation, so adapt the cases to your own agents before comparing numbers.

On the reference installation, query expansion, agent slots and agent aliases together raised agent recall@3 from 21/45 to 40/45, with top-1 at 33/45 and 0/7 false positives. The `hook_eval` results did not change.

## Scope and limits

This is version 0.3. Byte counts used for budgets are a conservative estimate, not a tokenizer count. The host verification matrix does not certify generalized preloading or permission enforcement, and automatic planner dispatch is deliberately absent. See [`doc/Capability_Host_Verification.md`](https://github.com/manuel-albanesee/FastSkillRetrieval/blob/main/doc/Capability_Host_Verification.md).