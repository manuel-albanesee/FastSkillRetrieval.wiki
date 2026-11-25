# CLI reference

Entry points: `fastskillretrieval` or `python -m fastskillretrieval`.

## Agent integration

| Command | What it does |
|---|---|
| `install [--agent claude\|codex] [--no-index] [--no-agent-listing]` | Merges the hook into `~/.claude/settings.json` (Codex: `~/.codex/hooks.json`) and adds `/fsr-init-index`. Idempotent, keeps a one-time `.fsr-backup`, never touches entries it did not create. Builds the index unless `--no-index`; an indexing failure is reported without failing the install. Writes `~/.fsr/installed-<agent>`, which makes the hook show a one-time `/fsr-init-index` notice (see [[Agent-Hook]]). |
| `uninstall [--agent]` | Removes only what `install` added, including the install marker. |
| `init-index [--agent] [--project DIR] [--if-stale]` | Discovers user, project and plugin skills, agents and commands (disabled plugins are skipped), stages copies under `~/.fsr/sources/<agent>/` and publishes the registry to `~/.fsr/index/<agent>/`. `--project` also indexes that project's `.claude`/`.codex`. Agent descriptions are cleaned and given search aliases before indexing (see [[Search-and-Ranking]]). `--if-stale` skips the rebuild when the installed set and the agent quality rules are unchanged. A full rebuild of about 570 items takes roughly three minutes, with a console progress display. |
| `hide-skills [--restore]` | Hides plugin skills from the resident list. |
| `hide-agents --plugin NAME [--keep plugin:agent] [--settings FILE] [--dry-run] [--restore]` | Adds `Agent(...)` deny rules. `--plugin` is required unless `--restore`. Default settings file: `<cwd>/.claude/settings.json`. |

## Registry commands

Global options: `--source-root` (required), `--state`, `--registry` (use the v2 registry), `--session`, `--limits` (JSON object overriding positive integer limits).

Commands: `inventory`, `inspect`, `submit`, `publish`, `search`, `load`, `resource`, `plan`, `discover`, `prepare`, `reconcile`, `export`, `rollback`, `set-status`, `migrate-state`, `set-enabled`, `diagnostics`, `graph`, `serve`.

The step-by-step walkthrough is in the Italian [guide](https://github.com/manuel-albanesee/FastSkillRetrieval/blob/main/doc/Guida_IT.md).