# Agent hook

FastSkillRetrieval indexes the skills, subagents and slash commands you have installed (user, project and enabled plugins) and suggests the relevant ones before your request reaches the model. It uses a read-only `UserPromptSubmit` hook (`fsr-hook.cjs`), which needs Node.js 22.5 or newer.

## What gets injected

- The hook opens the registry read-only (about 1 to 4 ms) and **names** the best matches, at most three. Bare numeric tokens in the query are ignored, because they matched version strings in unrelated skills.
- Ranking favors the definition's own name: indexed descriptions are prefixed with the name words, so `typescript-reviewer` outranks a skill that merely mentions TypeScript.
- **Agent slots.** Up to two extra agents (`AGENT_SLOTS = 2`) can be named beyond the shared top three. A second FTS query runs over agents only, with the same absolute score threshold (-12) and the relative cut applied among agents; it adds agents not already in the top three. Without these slots, a skill or command scoring far higher on the same words would push every agent out.
- A hit is **strong** only when it matches enough of the request terms (`FSR_STRONG_COVERAGE`, default 0.3, counted against at most `FSR_STRONG_CAP` = 12 terms). Only strong skill and command hits get their full `SKILL.md` injected; weaker hits are just named, so a false positive costs a few tokens instead of a whole manual.
- Agent descriptions are injected once per session (disable with `FSR_AGENT_DESC=off`).
- Output is deterministic. Any problem results in no output: the hook never blocks a prompt.
- The only state it writes is `<FSR_HOME>/sessions/<session_id>.json`. It also deletes the one-time install marker (see below).

## Query expansion (Italian to English)

Most indexed descriptions are in English, and FTS5 has neither stemming nor translation. The hook therefore maps Italian request words to English index terms through a fixed table (`EXPAND`, applied by `expandTerms`). A key ending in `*` matches as a prefix; any other key must match the whole word. At most 24 terms are added, never one already present in the request.

The added terms only widen the FTS `MATCH` query. Strong-match coverage is still computed on the request's own terms, so expansion can surface a hit but cannot by itself cause a `SKILL.md` to be injected. It is deterministic and uses no model.

## Install notice

`install` writes `<FSR_HOME>/installed-<agent>`. On the next session start (Claude Code) or prompt (Codex), the hook shows a single `systemMessage` asking you to run `/fsr-init-index`, then deletes the marker. A `systemMessage` is shown only to the user, so it costs no model tokens. `uninstall` removes the marker, and `FSR_MODE=off` suppresses the notice (`FSR_UI=off` does not).

## Shrinking the resident lists

- `hide-skills` marks plugin skills `disable-model-invocation: true` so the resident skill list shrinks and FSR is how they reach the model. The original bytes are saved and `--restore` is exact. Plugin updates install fresh files: run it again afterwards.
- `hide-agents` writes `Agent(plugin:agent)` deny rules into a settings file, with a byte-exact backup.
- The `fsr-agent-listing` mod rewrites Claude Code's agent listing to the built-in agents only (mode `builtin`, default) or to bare names grouped by plugin (mode `names`). Agents left out of the text stay dispatchable by name. It is configured by `config.json` in the mod folder, for example `{ "mode": "names", "keep": ["ecc:code-reviewer"] }`. `install` copies it to `~/.fsr/mods` and adds it to `env.CLAUDE_CODE_PLUGIN_DIRS` in `~/.claude/settings.json`; `uninstall` reverts it, and `--no-agent-listing` opts out.

Measured with `claude -p` on Haiku, input per session dropped from 46.2k to 37.4k tokens with the agent listing mod.

## Tuning

`scripts/hook_eval.cjs` replays labelled prompts from `scripts/hook_eval_cases.json` against your index, to tune the strong-match thresholds. `scripts/agent_eval.cjs` measures agent retrieval (recall@3, top-1, false positives) with `scripts/agent_eval_cases.json`. See [[Development]] and [[Configuration]].

## Querying from other runtimes

The registry is a plain SQLite file. A read-only consumer can open `registry.sqlite3` and run an FTS5 query without starting Python. `node:sqlite` answers a query in about 1 to 4 ms on a catalog of roughly 480 entries.