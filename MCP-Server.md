# MCP server

```bash
uv run python -m fastskillretrieval serve
```

Transport is `stdio`, no HTTP port, official MCP Python SDK. The source root is fixed at startup and is never accepted from a tool call. A configuration template is in [`examples/mcp-config.template.json`](https://github.com/manuel-albanesee/FastSkillRetrieval/blob/main/examples/mcp-config.template.json).

Tools: `inventory_skills`, `inspect_source`, `submit_candidate`, `publish_catalog`, `search_skills`, `load_skill`, `read_skill_resource`, `catalog_diagnostics`.

Candidate metadata is generated in the agent's session, not by the server. Start Claude Code with `claude --strict-mcp-config --mcp-config <file>` to use only this server.