# Configuration

Environment variables read by the prompt hook.

| Variable | Default | Meaning |
|---|---|---|
| `FSR_HOME` | `~/.fsr` | Moves the whole state folder. |
| `FSR_MODE` | `inject` | `inject`, `suggest` (log only to `~/.fsr/suggestions.jsonl`) or `off`. `off` also suppresses the one-time install notice. |
| `FSR_INJECT_BODY` | `on` | `off` stops injecting `SKILL.md` text. |
| `FSR_BODY_HITS` | 2 | Max skill bodies injected per prompt. |
| `FSR_BODY_LIMIT` | 8000 | Bytes per injected body. |
| `FSR_INJECT_LIMIT` | 12000 | Total bytes of injected context (minimum 1000). |
| `FSR_STRONG_COVERAGE` | 0.3 | Share of request terms a hit must match for its text to be injected. |
| `FSR_STRONG_CAP` | 12 | Max request terms counted for that share, so long requests are not penalised. |
| `FSR_AGENT_DESC` | on | `off` stops injecting agent descriptions. |
| `FSR_UI` | `on` | `off` hides the session banner and per-prompt notices. |
| `FSR_GATE_WAIT` / `FSR_GATE_LEASE` | 2000 / 60000 ms | Wait and lease times used by the hook. |

Query expansion and the agent slots have no variables: they are fixed in the hook. See [[Agent-Hook]] for what each setting changes.