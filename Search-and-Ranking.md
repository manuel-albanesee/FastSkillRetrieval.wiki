# Search and ranking

- BM25 field weights: description 5, capabilities 4, use-when 4, aliases 3, technologies 2.
- Queries become quoted literal terms, never FTS syntax. `C`, `C++` and `C#` stay distinct.
- Exclusions are not indexed as positive signals. Negations in natural language are not understood: use explicit filters (`--technology`, `--exclude-id`, `--explicit-id`).
- Popularity and validation scores never influence ranking.
- Descriptions are matched literally, so queries should use the language of the indexed descriptions. Translate or enrich queries upstream when your catalog is in another language.
- `search` returns at most five capability cards.

The prompt hook adds its own rules on top: name-prefixed descriptions, ignored numeric tokens and the strong-match test. See [[Agent-Hook]].