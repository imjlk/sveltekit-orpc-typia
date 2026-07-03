# TypeScript Graph Tooling

This starter includes `@ttsc/graph` as an optional developer and agent tool.
It is not part of the Cloudflare runtime path.

`@ttsc/graph` exposes a TypeScript compiler-resolved code graph over MCP. It is useful for broad architecture questions, symbol lookup, entrypoint discovery, and call/data-flow tracing without asking an agent to crawl source files first.

## Requirements

- `typescript@7.0.1-rc`
- `ttsc@0.16.9`
- `@ttsc/graph@0.16.9`

The repo pins those versions together because `@ttsc/graph` currently targets the TypeScript-Go TypeScript 7 release candidate line.

## Local Commands

Build the default source-first graph as JSON:

```bash
bun run graph:ttsc dump
```

By default, the repo wrapper uses `tsconfig.graph.json`, which maps workspace packages to source files instead of generated `dist` package exports. Override it with `TTSC_GRAPH_TSCONFIG` or pass `--tsconfig` explicitly.

`tsconfig.graph.json` is a graph entrypoint, not a replacement for `bun run check`. It intentionally spans non-SvelteKit TypeScript apps, packages, and scripts, while SvelteKit source uses `apps/web/tsconfig.json` so generated route types and app aliases stay in scope.

Build a focused graph when you already know the layer you are inspecting:

```bash
bun run graph:ttsc dump --tsconfig packages/shared/tsconfig.json
bun run graph:ttsc dump --tsconfig packages/api/tsconfig.graph.json
bun run graph:ttsc dump --tsconfig packages/db/tsconfig.json
bun run graph:ttsc dump --tsconfig apps/web/tsconfig.json
```

Open the 3D viewer:

```bash
bun run graph:ttsc:view
bun run graph:ttsc:view --tsconfig apps/web/tsconfig.json
```

The graph tsconfig intentionally excludes generated output such as `dist`, `.svelte-kit`, `.wrangler`, test reports, and Playwright reports. That keeps graph answers anchored to source instead of stale build artifacts.

## MCP Config

Use this as a local MCP server entry for MCP-capable agents:

```json
{
  "mcpServers": {
    "ttsc-graph": {
      "command": "bun",
      "args": ["run", "graph:ttsc"]
    }
  }
}
```

Start the agent from the repository root. The wrapper defaults to `tsconfig.graph.json`.

For Codex or another global MCP client, register the server with absolute paths:

```toml
[mcp_servers.ttsc-graph-your-project]
command = "/absolute/path/to/bun"
args = ["run", "--cwd", "/absolute/path/to/your/repo", "graph:ttsc"]
startup_timeout_sec = 120
```

For a narrower server, pass a package tsconfig after the script name:

```toml
[mcp_servers.ttsc-graph-shared]
command = "/absolute/path/to/bun"
args = ["run", "--cwd", "/absolute/path/to/your/repo", "graph:ttsc", "--tsconfig", "packages/shared/tsconfig.json"]
startup_timeout_sec = 120
```

Restart the Codex session after changing MCP config. The server is repo-scoped:
it uses this workspace's `ttsc`, platform binary, and source-first graph tsconfig.

## Choosing A Graph

Use the smallest graph that answers the question:

- `tsconfig.graph.json`: broad source-first repository orientation across non-SvelteKit TypeScript apps, packages, and scripts.
- `packages/shared/tsconfig.json`: contracts, typia schemas, transport helpers, and OpenAPI-facing shared code.
- `packages/api/tsconfig.graph.json`: oRPC router implementations and reusable `/rpc` or `/api` fetch handlers, resolved against source packages.
- `packages/db/tsconfig.json`: Drizzle schema, migrations helpers, and runtime adapters.
- `apps/web/tsconfig.json`: SvelteKit server hooks, auth helpers, route handlers, gateway calls, and app-side TypeScript.

The graph is TypeScript-only. It does not replace normal search/read tools for Svelte markup, SQL migrations, JSONC Wrangler config, generated artifacts, documentation, screenshots, or exact source text.

## Maintenance Notes

- Add a package-local `tsconfig.json` for each new workspace package so it can be graphed and typechecked independently.
- Keep generated output excluded from the root graph.
- Rebuild or restart the MCP server after editing TypeScript source; graph facts describe the source snapshot loaded at server start.
- Keep `ttsc`, `@ttsc/unplugin`, `@ttsc/graph`, `typescript`, and `typia@next` version bumps together.
