# npgot

**OpenAPI / Swagger → curated MCP server, entirely in your browser.**

npgot is a free local-first developer tool. Paste or upload an OpenAPI 3.x / Swagger 2.0 spec and it will:

- extract operations and schemas
- generate stable MCP-friendly tool names
- rank useful actions deterministically, without an LLM
- classify tools as read, write, sensitive, or destructive
- mark actions that should require confirmation
- resolve local `$ref` schemas with circular-reference protection
- generate Zod input contracts
- export a runnable TypeScript MCP server
- support both Streamable HTTP and stdio in the generated project
- block destructive actions by default

The input specification never leaves the browser. URL imports are fetched directly by the browser and therefore depend on the source allowing CORS.

![npgot workbench analyzing the sample API](docs/preview.png)

[Live demo](https://abdihersii.github.io/npgot/)

## Workflow

```mermaid
flowchart LR
  A[OpenAPI or Swagger] --> B[Parse and resolve schemas]
  B --> C[Rank and classify operations]
  C --> D[Review and select tools]
  D --> E[Generate Zod contracts]
  E --> F[Export TypeScript MCP server]
```

Start with the included sample specification, inspect a tool's input fields and risk annotation, select the operations you want, and export the generated project. The tool does not require an LLM or an account.

## Why

API specs are designed for developers, not agents. Exposing every endpoint blindly creates noisy toolsets and risky actions. npgot turns the same spec into a smaller, annotated agent surface you can actually inspect before giving it to ChatGPT, Codex, or another MCP client.

## Development

```bash
npm ci
npm run dev
```

Verify:

```bash
npm test
npm run build
```

## Generated MCP servers

Generated projects use the official `@modelcontextprotocol/sdk`, default to Streamable HTTP for remote MCP, and can switch to stdio with `MCP_TRANSPORT=stdio`.

Destructive tools require `ALLOW_DESTRUCTIVE_ACTIONS=true` in the generated server environment. Review generated code and authentication before enabling them.

## Design boundaries

- Risk classification and confirmation annotations are heuristics, not an authorization system.
- Review generated endpoints, authentication, deployment exposure and tool permissions before using a server with real data.
- A browser-local generator does not mean an exported server is local-only: generated tools call the configured API at runtime.
- The current tests cover naming and analysis; they are not a complete security audit of the generator or generated servers.

## License

MIT
