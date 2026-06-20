# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repository Is

This repo archives the **leaked source code of Anthropic's Claude Code CLI** (leaked 2026-03-31), preserved under `src/`, alongside **restored tooling** that makes that source actually buildable and runnable: an esbuild-based build system, runtime shims, an MCP exploration server, and a Next.js web frontend.

The two parts have very different rules:

- **`src/`** — The original leaked source (~1,900 files, 512K+ lines). **Do not modify it.** It is preserved as-is; the unmodified original lives on the `backup` branch. Treat it as a read-only study/reference target.
- **Everything else** (`scripts/`, `mcp-server/`, `web/`, `docs/`, `prompts/`, root config) — Restoration tooling, documentation, and exploration aids. This is where contributions and changes belong.

> Note: `.github/copilot-instructions.md` still claims "no build system, no tests." That is outdated — a build system was restored via the `prompts/` build-out effort. The commands below are authoritative.

## Commands

All root commands run under **Bun** (not Node.js); the CLI targets Bun's runtime. `bun install` first.

```bash
bun install                 # install deps (CI uses --frozen-lockfile)

# Quality gates (this is what CI enforces — see .github/workflows/ci.yml)
bun run typecheck           # tsc --noEmit
bun run lint                # biome check src/
bun run check               # lint + typecheck together
bun run lint:fix            # biome check --write src/
bun run format              # biome format --write src/

# Run the CLI from source (dev)
bun scripts/dev.ts [args]   # launches src/entrypoints/cli.tsx via Bun's TS runtime

# Build
bun run build               # dev bundle  -> dist/cli.mjs (esbuild)
bun run build:prod          # minified production bundle
bun run build:watch         # watch mode
bun run build:web           # build the web/ frontend

# Smoke tests (plain scripts, NOT a test framework — no vitest/jest)
bun scripts/test-commands.ts   # verify all slash commands load
bun scripts/test-services.ts   # verify services layer loads
bun scripts/test-mcp.ts        # verify MCP integration loads
bun scripts/test-auth.ts       # verify auth/OAuth wiring

# Shell wrappers
./scripts/build.sh [install|check|all]   # install + typecheck + lint
./scripts/ci-build.sh                    # full CI pipeline incl. prod bundle verify
```

There is **no real test suite** — the `scripts/test-*.ts` files are load/smoke checks that confirm subsystems import and initialize without throwing. To verify a "single test", run the relevant `test-*.ts` script directly.

`mcp-server/` and `web/` are **separate npm packages** with their own `package.json`, lockfiles, and tsconfig:

```bash
cd mcp-server && npm install && npm run build   # tsc -> dist/; npm run dev uses tsx
cd web && npm install && npm run build          # Next.js app
```

## How the Build Works (the critical mechanism)

The leaked source depends on two Bun-only build-time features that don't exist at runtime. The restoration provides **shims** in `src/shims/` so the code runs:

- **`bun:bundle` feature flags** — `import { feature } from 'bun:bundle'` does dead-code elimination at build time (flags like `PROACTIVE`, `BRIDGE_MODE`, `VOICE_MODE`, `DAEMON`, `KAIROS`, `AGENT_TRIGGERS`, `COORDINATOR_MODE`). At dev runtime, `scripts/bun-plugin-shims.ts` (preloaded via `bunfig.toml`) intercepts `bun:bundle` imports and maps them to `src/shims/bun-bundle.ts`.
- **`MACRO` globals** — version/package metadata injected at build time. Dev scripts `import '../src/shims/macro.js'` before any app code to populate it.

The build (`scripts/build-bundle.ts`) uses esbuild with a custom `src-resolver` plugin because the codebase uses bare `src/...` imports relying on tsconfig `baseUrl: "."`. When touching build config, preserve both the `bun:bundle` interception and the `src/` import resolution.

## Architecture of the Leaked CLI (`src/`)

The core request pipeline spans several large root-level files — read these together to understand the big picture:

1. **Entrypoint** — `src/entrypoints/cli.tsx` (the `bin`), bootstrapping via `src/main.tsx`: Commander.js CLI parsing, service init, lazy feature loading. Startup parallelizes MDM reads, keychain prefetch, and GrowthBook.
2. **Query Engine** — `src/QueryEngine.ts` (~46K lines): the core LLM call loop — streaming, the tool-use loop, thinking mode, retries, token counting. Trace API calls from here into `src/services/api/`.
3. **Tool System** — `src/Tool.ts` (~29K lines, base types/schemas/permissions) + `src/tools/`: ~40 self-contained tools, each a directory co-locating implementation, UI, and permission logic (BashTool, FileEditTool, AgentTool, etc.).
4. **Command System** — `src/commands.ts` (~25K lines) + `src/commands/`: ~50–85 slash commands (`/commit`, `/review`, `/config`, …), registered with conditional per-environment imports.
5. **Context** — `src/context.ts`: collects OS, shell, git, and user context for prompt construction.

### Key subsystems

| Directory | Purpose |
|-----------|---------|
| `src/services/` | External integrations — Anthropic API, MCP (`mcp/`), OAuth, LSP, analytics/GrowthBook, plugins, context compaction, memory extraction |
| `src/hooks/toolPermission/` | Per-tool permission checks; resolves against the active permission mode (`default`, `plan`, `bypassPermissions`, `auto`, …) |
| `src/bridge/` | IDE integration (VS Code, JetBrains) — bidirectional messaging, JWT auth, session running; starts at `bridgeMain.ts` |
| `src/coordinator/` | Multi-agent / team orchestration (sub-agents spawned via AgentTool) |
| `src/components/` | ~140 Ink (React-for-terminal) UI components |
| `src/skills/`, `src/plugins/`, `src/tasks/`, `src/memdir/` | Skill system, plugin loader, task management, persistent memory |
| `src/schemas/`, `src/migrations/` | Zod config schemas and config migrations |
| `src/types/` | Centralized type definitions (tool-specific types live in `Tool.ts`) |

For deeper dives, the `docs/` directory has authored guides: `architecture.md`, `tools.md`, `commands.md`, `subsystems.md`, `bridge.md`, `exploration-guide.md`.

## Conventions

These are observed in the leaked `src/` and enforced by Biome — match them for any code under `src/`:

- **Formatting (Biome, not ESLint/Prettier):** tabs (width 2), line width 100, single quotes, semicolons as-needed. Look for `biome-ignore` directives before "fixing" a lint warning.
- **Imports:** ESM with explicit `.js` extensions on relative imports (e.g. `from './commands.js'`); bare `src/...` imports resolve via tsconfig `baseUrl`. `useImportType` is on — prefer `import type`.
- **Naming:** kebab-case files/dirs (`commit-push-pr.ts`); PascalCase classes/components (`BashTool`); camelCase functions (`getCommands()`); UPPER_SNAKE_CASE constants.
- **Ant-only gating:** Some code is gated behind `process.env.USER_TYPE === 'ant'` (Anthropic internal) — present but inert externally.
- **Index pattern:** features export through `index.ts`.

For new tooling outside `src/` (mcp-server, web, scripts): TypeScript strict, ES modules, descriptive names, minimal comments. The web and mcp-server packages use 2-space indentation per their own configs.

## MCP Explorer

This repo ships an MCP server (`mcp-server/`, published as `claude-code-explorer-mcp`) for interactively exploring `src/`. It is pre-wired in `.mcp.json` (`claude-code-explorer`) pointing at `mcp-server/dist/index.js` with `CLAUDE_CODE_SRC_ROOT=./src`. Build it (`cd mcp-server && npm install && npm run build`) before the configured MCP server will load. It exposes tools like `list_tools`, `get_tool_source`, `search_source`, and `read_source_file`.
