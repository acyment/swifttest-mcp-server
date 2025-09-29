# Swift Test MCP Server

Minimal [Model Context Protocol (MCP)](https://docs.anthropic.com/claude/page/model-context-protocol) server implemented with Bun, TypeScript, Vite, and SWC. It exposes a single `swift-test` tool that runs `swift test` inside a Swift package directory, making it handy in environments where direct shell access is restricted but MCP tool calls remain available.

## Prerequisites

- Bun v1.0+
- Swift toolchain (`swift test` must be on `PATH`)

## Installation

```bash
rm -rf node_modules pnpm-lock.yaml
bun install
```

> In sandboxed setups (like Codex CLI), set `TMPDIR`/`XDG_CACHE_HOME` if temporary directories are restricted.

## Scripts

- `bun run dev` – Run the server directly from TypeScript with live reload.
- `bun run typecheck` – Verify TypeScript types.
- `bun run build` – Bundle to `dist/server.mjs` via Vite + SWC.
- `bun run start` – Execute the bundled server.
- `bun test` – Run automated tests with Bun’s built-in test runner.

## MCP Usage

The server connects over stdio. After starting it (either `bun run dev` or `bun run start`), register it with your MCP-aware client using a stdio transport pointing at the Bun command you chose.

### Tool: `swift-test`

| Field        | Type                | Description |
|--------------|---------------------|-------------|
| `packagePath` | `string?`          | Absolute or relative path to the Swift package root. Defaults to the server's current working directory. |
| `swiftArgs`   | `string[]?`        | Extra arguments appended after `swift test`. |

The tool validates that the directory exists and contains `Package.swift`. It streams back combined stdout/stderr plus metadata (exit code, duration, command). Non-zero exits are reported as MCP tool errors so clients can react appropriately while still receiving the captured output.

## Development Notes

- The build pipeline uses Vite with `vite-plugin-swc` to transform TypeScript.
- The bundled output keeps runtime dependencies external (`@modelcontextprotocol/sdk`, `zod`) so they load at runtime instead of being inlined.
- For reproducible temp/cache handling in restricted environments, exporting `TMPDIR` and `XDG_CACHE_HOME` is recommended before installing packages or running builds.

## Testing

The repository uses Bun’s built‑in test runner. Tests spin up the MCP server over stdio and exercise the `swift-test` tool. One test injects a fake `swift` executable via `PATH` to avoid requiring a real Swift toolchain.

Run all tests:

```bash
bun test
```

Troubleshooting:
- If you see an error like `keyValidator._parse is not a function` during tests, this repo now bypasses the SDK’s schema validation for tools and validates arguments internally with Zod to avoid that path.

## License
MIT License. See `LICENSE` for details.
