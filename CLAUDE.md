# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run setup        # Install dependencies + initialize database (first-time)
npm run dev          # Start dev server with Turbopack on port 3000
npm run dev:daemon   # Run dev server in background, output to logs.txt
npm run build        # Production build
npm test             # Run tests with Vitest
npm run lint         # ESLint

npx prisma generate          # Regenerate Prisma client after schema changes
npx prisma migrate dev       # Apply new migrations
npx prisma migrate reset --force  # Reset database (destructive)
```

> **Do not run `npm audit fix`** — dependencies are pinned to specific compatible versions.

## Architecture

UIGen is an AI-powered React component generator with live preview. Users describe components in natural language; the Claude API generates code via tool calls that write to an in-memory virtual file system; the result renders in a sandboxed iframe.

### Data Flow

```
User prompt → ChatContext (useAIChat) → POST /api/chat
  → Claude (streamText + tools) → VirtualFileSystem mutations
  → Serialized back to client → PreviewFrame (iframe + Babel)
  → (if authenticated) → Prisma project save
```

### Key Modules

**Virtual File System** (`src/lib/file-system.ts`)  
Core in-memory Map-based tree. Never writes to disk. Serialized to JSON for API transport and database storage. All AI-generated code lives here.

**AI Provider** (`src/lib/provider.ts`)  
Conditionally loads real Claude Haiku 4.5 (when `ANTHROPIC_API_KEY` is set) or a `MockLanguageModel` that returns canned responses in 4 steps. Mock mode is always available for development without credentials.

**Chat API Route** (`src/app/api/chat/route.ts`)  
Accepts `messages`, serialized `files`, and `projectId`. Reconstructs the VirtualFileSystem, calls `streamText()` with two tools (`str_replace_editor`, `file_manager`), and saves to Prisma on completion if the user is authenticated. Max 10,000 tokens, 40 steps.

**AI Tools** (`src/lib/tools/`)  
- `str-replace.ts` — `view`, `create`, `str_replace`, `insert`, `undo_edit` commands operating on VirtualFileSystem  
- `file-manager.ts` — list, create, delete directories/files

**Preview System** (`src/components/preview/PreviewFrame.tsx` + `src/lib/transform/jsx-transformer.ts`)  
Generates an HTML page with Babel standalone, React/ReactDOM/Tailwind via CDN import maps, and injects the generated code into a sandboxed iframe. Entry point resolution order: `/App.jsx` → `/App.tsx` → `/index.jsx` → `/index.tsx`.

**Prompt** (`src/lib/prompts/generation.tsx`)  
System prompt that guides Claude. Uses ephemeral cache control for prompt caching.

**Authentication** (`src/lib/auth.ts`)  
JWT via JOSE. 7-day expiry, HTTP-only cookies. Server actions use `"use server"` directive.

**Database** (`prisma/schema.prisma`)  
SQLite + Prisma. The database schema is defined in the `prisma/schema.prisma` file; reference it anytime you need to understand the structure of data stored in the database. `Project` stores `messages` and `data` (serialized VirtualFileSystem) as JSON strings. Projects can exist without a `User` (anonymous; lost on reload).
### UI Structure

Three resizable panels (via `react-resizable-panels`):
1. **Left 35%** — Chat interface
2. **Right 65%** — Preview / Code tabs; Code tab splits into FileTree (30%) + Monaco editor (70%)

All UI state (file system, chat) managed via React Context (`src/lib/contexts/`).

### Path Aliases

All imports use the `@/` alias mapped to `src/`.

## Environment Variables

| Variable | Required | Notes |
|---|---|---|
| `ANTHROPIC_API_KEY` | No | Omit to use mock provider |
| `JWT_SECRET` | No | Defaults to `"development-secret-key"` |

## Testing

Tests use Vitest with jsdom + React Testing Library. Test files live alongside source in `__tests__` directories.

```bash
npx vitest run src/components/file-tree.test.tsx   # Run a single test file
npx vitest --watch                                  # Watch mode
```
