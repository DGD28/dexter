# CLAUDE.md

Dexter is a CLI-based autonomous financial research agent built with TypeScript, Ink (React for CLI), and LangChain. It decomposes complex financial questions into structured research plans, executes them using live market data, validates its own work, and produces data-backed answers.

## Quick Reference

```bash
bun install                      # Install dependencies
bun run start                    # Run CLI interactively
bun run dev                      # Watch mode for development
bun run typecheck                # TypeScript type checking (tsc --noEmit)
bun test                         # Run test suite
bun test --watch                 # Watch mode tests
bun run src/evals/run.ts         # Run evaluation suite
bun run gateway                  # Run WhatsApp gateway
bun run gateway:login            # Link WhatsApp account
```

CI runs `bun run typecheck` and `bun test` in parallel on every push to main and on PRs.

## Project Structure

```
src/
├── index.tsx                  # Entry point (CLI shebang)
├── cli.ts                     # Main CLI using pi-tui (Ink/React TUI)
├── providers.ts               # LLM provider registry (canonical source)
├── types.ts                   # Shared type definitions
├── theme.ts                   # TUI theme
│
├── agent/                     # Core agent logic
│   ├── agent.ts               # Main agent loop & orchestration
│   ├── prompts.ts             # System prompt construction
│   ├── scratchpad.ts          # Tool result tracking & context management
│   ├── tool-executor.ts       # Tool invocation & error handling
│   ├── channels.ts            # Channel-specific formatting
│   ├── token-counter.ts       # Token estimation
│   └── types.ts               # Agent event types
│
├── model/
│   └── llm.ts                 # Multi-provider LLM abstraction
│                              # (OpenAI, Anthropic, Google, xAI, OpenRouter, Ollama)
│
├── tools/                     # Tool implementations
│   ├── registry.ts            # Tool discovery & registration
│   ├── finance/               # Financial data (prices, filings, metrics, screener)
│   ├── search/                # Web search (Exa preferred, Tavily fallback)
│   ├── browser/               # Playwright-based web scraping
│   ├── fetch/                 # Generic web fetch
│   ├── filesystem/            # File read/write/edit
│   ├── memory/                # Persistent memory tools
│   ├── cron/                  # Cron scheduling
│   └── heartbeat/             # Heartbeat/polling
│
├── skills/                    # SKILL.md-based extensible workflows
│   ├── registry.ts            # Skill discovery (scans for SKILL.md files)
│   ├── loader.ts              # Parse SKILL.md (YAML frontmatter + markdown)
│   ├── dcf/SKILL.md           # DCF valuation skill
│   └── x-research/SKILL.md   # X/Twitter research skill
│
├── memory/                    # Persistent memory system (SQLite + embeddings)
│   ├── database.ts            # Vector store
│   ├── search.ts              # Similarity search with MMR
│   └── temporal-decay.ts      # Recency weighting
│
├── gateway/                   # Multi-channel gateway
│   ├── gateway.ts             # Core gateway logic
│   ├── access-control.ts      # Authorization & allowlists
│   ├── channels/whatsapp/     # WhatsApp integration (Baileys)
│   ├── group/                 # Group chat handling
│   ├── routing/               # Message routing
│   └── sessions/              # Session management
│
├── components/                # Ink/React UI components
├── controllers/               # CLI controller logic
├── evals/                     # Evaluation suite (LangSmith)
└── utils/                     # Env, config, caching, tokens, errors, logging
```

## Architecture

### Agent Loop (`src/agent/agent.ts`)
- Iterative tool-calling loop with configurable max iterations (default 10).
- Agent yields typed events (`tool_start`, `tool_end`, `thinking`, `answer_start`, `done`) for real-time UI streaming.
- Final answer generated in a separate LLM call with full scratchpad context (no tools bound).

### Scratchpad (`src/agent/scratchpad.ts`)
- Single source of truth for all tool results within a query.
- Full tool results kept in context; oldest results cleared when token threshold exceeded.
- Logged as JSONL files in `.dexter/scratchpad/` for debugging.

### LLM Providers (`src/model/llm.ts`)
- Provider detection is prefix-based: `claude-` -> Anthropic, `gemini-` -> Google, `grok-` -> xAI, etc.
- Default model: `gpt-5.4`. Users switch via `/model` command in CLI.
- Anthropic uses explicit `cache_control` on system prompt for prompt caching.
- Fast models for lightweight tasks: see `FAST_MODELS` map.

### Tools (`src/tools/registry.ts`)
- Tools conditionally included based on available env vars (API keys).
- `financial_search`: primary tool delegating to sub-tools for prices, metrics, filings.
- `web_search`: Exa if `EXASEARCH_API_KEY` set, else Tavily fallback.
- `browser`: Playwright-based scraping (Chromium installed via postinstall).
- `skill`: invokes SKILL.md workflows; each skill runs at most once per query.

### Skills (`src/skills/`)
- Defined as `SKILL.md` files with YAML frontmatter (`name`, `description`) and markdown body.
- Discovered at startup by `src/skills/registry.ts`.
- Exposed to the LLM as metadata in the system prompt.

### Gateway (`src/gateway/`)
- WhatsApp integration via Baileys. Self-chat mode for personal AI assistant usage.
- Access control, session management, group mention detection.
- Runs via `tsx` (Node.js) rather than Bun for WhatsApp compatibility.

## Coding Conventions

- **Language**: TypeScript (ESM, strict mode). JSX via React (Ink for CLI).
- **Path aliases**: `@/*` maps to `./src/*`.
- **Strict typing**: avoid `any`. Use Zod for runtime validation at boundaries.
- **File size**: keep files concise; extract helpers rather than duplicating.
- **Comments**: brief comments only for non-obvious logic. No docstrings on obvious code.
- **Logging**: do not add logging unless explicitly asked.
- **Documentation**: do not create README or docs files unless explicitly asked.
- **No ESLint/Prettier**: no explicit linter config — follow existing code style.

## Testing

- **Framework**: Bun's built-in test runner.
- **Pattern**: tests colocated as `*.test.ts` (e.g., `access-control.test.ts` next to `access-control.ts`).
- **Coverage**: focused on `src/agent/**/*.ts`.
- **Run before pushing** when touching logic: `bun test`.

## Environment Variables

See `env.example` for the full list. Key groups:

| Group | Variables |
|-------|-----------|
| LLM | `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `GOOGLE_API_KEY`, `XAI_API_KEY`, `OPENROUTER_API_KEY` |
| Local LLM | `OLLAMA_BASE_URL` (default `http://127.0.0.1:11434`) |
| Finance | `FINANCIAL_DATASETS_API_KEY` |
| Search | `EXASEARCH_API_KEY` (preferred), `TAVILY_API_KEY` (fallback) |
| Tracing | `LANGSMITH_API_KEY`, `LANGSMITH_ENDPOINT`, `LANGSMITH_PROJECT`, `LANGSMITH_TRACING` |

Never commit `.env` files or real API keys.

## Versioning & Release

- **Format**: CalVer `YYYY.M.D` (no zero-padding). Current: `2026.3.25`.
- **Tag prefix**: `v` (e.g., `v2026.3.25`).
- **Release**: `bash scripts/release.sh [version]` (defaults to today's date).
- Do not push or publish without user confirmation.

## Persistent Storage (`.dexter/`, gitignored)

- `settings.json` — persisted model/provider selection.
- `scratchpad/` — JSONL tool call logs per query.
- `credentials/whatsapp/` — WhatsApp auth credentials.
- `gateway.json` — gateway configuration.
