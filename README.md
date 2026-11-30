# Skysize MCP server

A remote, read-only [Model Context Protocol](https://modelcontextprotocol.io) server for [Skysize](https://www.skysize.io), the Odoo hosting platform. It lets your AI agent read what happened when your Odoo code was deployed: build logs, Odoo logs, slow queries, and CPU and memory metrics for your projects and branches.

> **Scope: hosting data, not Odoo business data.**
> This server reads data about your Skysize *hosting*: deployments, logs, queries, metrics. It does **not** read or write records inside your Odoo database (partners, sales orders, invoices, products, and so on). If you are looking for an MCP server that queries Odoo models, this is not it.

- Endpoint: `https://app.skysize.io/mcp` (streamable HTTP)
- Docs: [docs.skysize.io/how-to/connect-ai-agent](https://docs.skysize.io/how-to/connect-ai-agent/)
- Overview: [skysize.io/features/ai-agents](https://www.skysize.io/features/ai-agents)
- Included on every Skysize plan, including the free Sandbox

## Tools

All tools are read-only. Nothing can rebuild, restart, change settings, or delete.

- `list_projects`: projects you can access, with Odoo version and edition
- `list_branches`: a project's branches, deployment state, latest build result
- `list_builds`: recent builds of a branch
- `get_build_log`: build output (install, update, tests, requirements phases), as a bounded excerpt
- `get_runtime_log`: tail of the running instance's `odoo.log`, with an optional text filter
- `get_slow_queries`: top slow SQL statements from `pg_stat_statements`
- `get_branch_metrics`: CPU, memory, and HTTP latency for a branch's container, with its resource limits
- `get_health_signals`: health signals of production branches (failing scheduled actions, killed workers, OOM kills, mail failures, ...)
- `get_job_log`: full log of a platform job (Bring Your Own Server deployments only)

The agent sees exactly what your Skysize account sees, following your project roles. Environment variables, domains, and billing data are never returned.

## Connect

You need a Skysize account at [app.skysize.io](https://app.skysize.io).

### claude.ai and the Claude apps (no token)

1. **Settings** > **Connectors** > **Add custom connector**
2. URL: `https://app.skysize.io/mcp`
3. Click **Connect**, sign in to Skysize, and approve

### Claude Code

Create a token under **Account** > **API Tokens** in the dashboard, then:

```bash
claude mcp add --transport http skysize https://app.skysize.io/mcp --header "Authorization: Bearer <your-token>"
```

### Cursor

Add to `~/.cursor/mcp.json`:

```json
{ "mcpServers": { "skysize": { "url": "https://app.skysize.io/mcp", "headers": { "Authorization": "Bearer <your-token>" } } } }
```

### Windsurf

Add to `~/.codeium/windsurf/mcp_config.json`:

```json
{ "mcpServers": { "skysize": { "serverUrl": "https://app.skysize.io/mcp", "headers": { "Authorization": "Bearer <your-token>" } } } }
```

Any other client that speaks streamable HTTP works the same way: the URL above plus an `Authorization: Bearer <token>` header, or OAuth if the client supports it.

## Try it

- "My staging deployment failed. Read the build log and tell me what broke."
- "Check the runtime log of my production branch for tracebacks."
- "Which SQL queries are slowest on my production database?"
- "Did my production container hit its memory limit in the last hour?"

## About this repository

The server is hosted by Skysize; there is nothing to install or run. This repository holds the public listing (`server.json` for the [MCP Registry](https://registry.modelcontextprotocol.io)) and this documentation.

## License

[MIT](LICENSE)
