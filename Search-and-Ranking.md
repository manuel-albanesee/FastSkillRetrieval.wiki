# Search and ranking

- BM25 field weights: description 5, capabilities 4, use-when 4, aliases 3, technologies 2.
- Queries become quoted literal terms, never FTS syntax. `C`, `C++` and `C#` stay distinct.
- Exclusions are not indexed as positive signals. Negations in natural language are not understood: use explicit filters (`--technology`, `--exclude-id`, `--explicit-id`).
- Popularity and validation scores never influence ranking.
- Matching is lexical (FTS5 `unicode61`, no stemming) and FSR never translates names or descriptions. The registry `search` command matches the query literally, so queries should use the language of the indexed descriptions. The prompt hook handles language in two places: it expands Italian request words to English terms (see [[Agent-Hook]]), and the agent index carries search aliases in the other language (below).
- `search` returns at most five capability cards.

## Agent description quality

Before indexing, `init-index` runs a deterministic check on agent descriptions (`agent_quality.py`). It applies only to agents (staged as `agent--<name>`); skills and commands are indexed unchanged.

- `clean` removes the replacement character U+FFFD and collapses repeated whitespace.
- `search_terms` collects terms missing from the name and description: the other language's terms from a small Italian/English glossary, a few related English terms, and light English stems (suffix stripping, at most 20 stems).
- `alias_lines` packs these terms into aliases of at most 80 characters. They go into the aliases field, never into the description text.
- `analyze` reports defect codes (`too_short`, `no_trigger`, `corrupt_chars`, `single_language`).

`QUALITY_VERSION` is part of the index signature, so `init-index --if-stale` rebuilds the index when these rules change.

The prompt hook adds its own rules on top: name-prefixed descriptions, ignored numeric tokens, query expansion, agent slots and the strong-match test. See [[Agent-Hook]].