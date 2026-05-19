# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is a **pnpm monorepo** containing two main products:

1. **UI-TARS Desktop** (`apps/ui-tars`) — An Electron desktop app for local/remote GUI automation powered by Vision-Language Models (VLMs). It uses the `@ui-tars/sdk` to run a computer-control loop via screenshot → VLM → action.

2. **Agent TARS** (`multimodal/`) — A general-purpose multimodal AI agent stack built on the **Tarko** framework. Ships as an npm CLI (`@agent-tars/cli`) and a web UI, supporting browser control, MCP tool integration, and multiple LLM providers.

The monorepo also contains shared infrastructure packages in `packages/`.

---

## Commands

### Root (runs across all workspaces via Turbo)

```bash
pnpm install              # Install all dependencies
pnpm run dev:ui-tars      # Start UI-TARS Desktop (Electron dev mode with HMR)
pnpm run test             # Run all unit tests (Vitest)
pnpm run lint             # ESLint with auto-fix
pnpm run format           # Prettier format
pnpm run coverage         # Coverage report
```

### UI-TARS Desktop (`apps/ui-tars/`)

```bash
cd apps/ui-tars
pnpm run dev              # Dev mode (renderer HMR only)
pnpm run dev:w            # Dev mode with main process reload on change
pnpm run typecheck        # Type check both node and web tsconfigs
pnpm run build            # Production build → out/
pnpm run test             # Unit tests
pnpm run test:e2e         # E2E tests via Playwright (requires build:e2e first)
pnpm run build:e2e        # Build for E2E testing
```

### Agent TARS / Tarko (`multimodal/`)

```bash
cd multimodal
pnpm run bootstrap        # Build all packages in dependency order (tarko → gui-agent → agent-tars → omni-tars)
pnpm run dev              # Dev mode via pdk
pnpm run build            # Build all packages
pnpm run test             # Run tests (vitest run)
pnpm run test:watch       # Watch mode
```

### Run a single test file

```bash
# From repo root
pnpm vitest run path/to/file.test.ts

# From a package directory
pnpm vitest run src/foo.test.ts
```

### Individual package builds

```bash
# From multimodal/
pnpm run build:tarko       # Build only tarko packages
pnpm run build:agent-tars  # Build only agent-tars packages
pnpm run build:gui-agent   # Build only gui-agent packages

# From a specific package
cd multimodal/tarko/agent && pnpm run build   # Uses rslib
```

---

## Architecture

### Workspace Structure

```
apps/ui-tars/          → Electron desktop app (UI-TARS Desktop)
packages/
  ui-tars/             → @ui-tars/* packages (SDK, operators, IPC, shared)
  agent-infra/         → @agent-infra/* packages (browser, MCP clients/servers, search, logger)
  common/              → @common/* packages (eslint/tsconfig configs, electron build config)
multimodal/
  tarko/               → @tarko/* framework packages (core agent runtime)
  agent-tars/          → @agent-tars/* packages (Agent TARS product)
  gui-agent/           → GUI agent packages used by multimodal stack
  omni-tars/           → @omni-tars/* (experimental multi-agent)
  websites/            → Documentation and marketing sites
```

---

### UI-TARS Desktop: Electron Architecture

The app follows the standard Electron pattern with three processes:

- **Main process** (`apps/ui-tars/src/main/`) — Node.js. Owns the agent loop, operators, settings store, window management, and IPC handlers.
- **Renderer process** (`apps/ui-tars/src/renderer/`) — React + Vite + Tailwind. Displays UI, communicates with main via `@ui-tars/electron-ipc`.
- **Preload** (`apps/ui-tars/src/preload/`) — Bridges renderer to main safely.

> Note: `src/` lives under `apps/ui-tars/` rather than inside `apps/ui-tars/src/{main,preload,renderer}` at the top level due to a historical Electron Forge + pnpm hoisting constraint.

**IPC pattern** — `@ui-tars/electron-ipc` provides type-safe RPC between processes. The renderer calls `api.<route>()` (from `src/renderer/src/api.ts`) which maps to handlers registered in `src/main/ipcRoutes/`. Routes are split by domain: `agent`, `screen`, `window`, `permission`, `browser`, `setting`, `remoteResource`.

**Agent execution** — `src/main/agent/operator.ts` defines `NutJSElectronOperator`, which extends `@ui-tars/operator-nut-js` and overrides `screenshot()` to use Electron's `desktopCapturer`. The `@ui-tars/sdk` `GUIAgent` class runs the VLM loop: screenshot → call VLM → parse action → execute via operator → repeat.

**State management** — Zustand vanilla store (`src/main/store/create.ts`) on the main process side; the renderer has its own Zustand store that syncs via IPC events.

**Settings** — Persisted via `electron-store` to `ui_tars.setting` (managed by `SettingStore`). Settings changes broadcast to all windows via `setting-updated` IPC event.

---

### Tarko Framework: Agent TARS Architecture

**Tarko** (`multimodal/tarko/`) is the internal agent framework powering Agent TARS. Layer hierarchy (bottom to top):

| Package | Description |
|---|---|
| `@tarko/model-provider` | Resolves LLM providers (OpenAI-compatible); wraps `openai` SDK |
| `@tarko/llm-client` | Low-level multi-provider LLM client (forked/adapted from token.js) |
| `@tarko/agent-interface` | Shared interfaces, types, and the `AgentEventStream` namespace |
| `@tarko/agent` | Core `Agent` class — multi-turn reasoning loop, tool registration, event stream |
| `@tarko/mcp-agent` | Extends `Agent` with MCP server connectivity |
| `@agent-tars/core` | Extends `MCPAgent` as `AgentTARS` — adds browser, filesystem, search |
| `@agent-tars/cli` | CLI entry point |
| `@tarko/agent-server` | Express-based HTTP/WebSocket server wrapping any `IAgent` |
| `@tarko/agent-server-next` | Next-generation server using Hono |
| `@tarko/agent-ui` | React web UI for the agent |

**Event Stream** — The central communication bus within an agent session. All agent activity (user messages, assistant messages, tool calls/results, lifecycle events) is emitted as typed `AgentEventStream.Event` objects through `AgentEventStreamProcessor`. The UI subscribes via SSE; `AgentSession` bridges events to connected clients.

**AgentSession** — Owns a single `IAgent` instance, subscribes to its event stream, fans out events to WebSocket/SSE clients, and persists events to storage (filtering out streaming-only events like `assistant_streaming_message`).

**Tool registration** — Tools are registered on an `Agent` instance. `MCPAgent` dynamically registers tools from connected MCP servers at `initialize()` time.

---

### `@ui-tars/sdk` (packages/ui-tars/sdk/)

Cross-platform GUI agent SDK used by the desktop app and multimodal stack:

- `GUIAgent<T extends Operator>` — Main class. Runs the VLM screenshot→action loop. Takes a `UITarsModel` (VLM client) and an `Operator` (platform abstraction).
- `Operator` — Interface implemented per platform: `NutJSOperator` (desktop), `BrowserOperator` (browser), `AdbOperator` (Android).
- `UITarsModel` — Wraps VLM API calls (OpenAI-compatible endpoint).

---

### Key Shared Packages

| Package | Description |
|---|---|
| `@ui-tars/shared` | Types (`GUIAgentData`, `StatusEnum`, `Message`) and utils shared across the UI-TARS stack |
| `@ui-tars/action-parser` | Parses VLM action strings into structured action objects |
| `@ui-tars/electron-ipc` | Type-safe Electron IPC with `initIpc.create()`, `t.router()`, `createServer()`, `createClient()` |
| `@agent-infra/browser` | Browser automation abstraction (Puppeteer/Playwright) |
| `@agent-infra/mcp-client` | MCP client for connecting to MCP servers |
| `@agent-infra/logger` | Shared logger |
| `@tarko/context-engineer` | Context compression/engineering utilities |
| `@tarko/agent-snapshot` | Snapshot-based testing framework for Tarko agents |
| `@tarko/agio` | Agent monitoring/observability protocol |

---

## Development Conventions

### TypeScript & Build

- All packages use TypeScript. Most libraries in `multimodal/` build with **rslib** (`rslib build`); Electron app uses **electron-vite**.
- `multimodal/` requires Node.js ≥ 22; the root workspace and `apps/` require Node.js ≥ 20.
- Path aliases: `@main/*` resolves to `apps/ui-tars/src/main/*` in the desktop app.

### Pre-commit Hooks

Husky runs on commit:
- `prettier --write` (format)
- `npm run typecheck` (strict type checking — must pass before commit)

### Commit Messages

Follow **Conventional Commits**: `feat:`, `fix:`, `chore:`, `refactor:`, `docs:`, etc.

### Testing

- Unit tests use **Vitest**. Test files are `*.test.ts`.
- Agent TARS snapshot tests (`multimodal/tarko/agent/snapshot/`) use `@tarko/agent-snapshot` to record/replay agent runs deterministically. Generate: `pnpm agent:snapshot:generate`; test: `pnpm agent:snapshot:test`.
- E2E tests for the desktop app use **Playwright** with `electron-playwright-helpers`.

### Release

- **Desktop app**: Manual CI trigger on `release/${version}` branch after merging a release PR.
- **npm packages (root workspace)**: `pnpm changeset` → PR to `release-pkgs/${version}` → `pnpm run publish:packages`.
- **npm packages (multimodal workspace)**: `pdk release` from `multimodal/`.
