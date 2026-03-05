# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

UIGen is an AI-powered React component generator with live preview. Users describe components in natural language; Claude generates code that runs immediately in a sandboxed iframe.

## Commands

```bash
npm run setup      # First-time setup: install deps + prisma generate + migrate
npm run dev        # Dev server with Turbopack
npm run build      # Production build
npm run lint       # ESLint
npm run test       # Vitest (all tests)
npm run db:reset   # Force-reset SQLite database
```

Running a single test file:
```bash
npx vitest run src/components/chat/__tests__/ChatInterface.test.tsx
```

Environment: requires `ANTHROPIC_API_KEY` in `.env`. A mock provider is used as fallback when absent.

## Architecture

### Core Data Flow

1. User types in `ChatInterface` → `ChatContext` (Vercel AI SDK `useChat`) sends to `/api/chat`
2. `api/chat/route.ts` calls Claude with two tools: `str_replace_editor` (create/read/update files) and `file_manager` (rename/delete)
3. Tool calls mutate the `FileSystemContext` (in-memory `VirtualFileSystem`)
4. `PreviewFrame` transforms files via Babel standalone and renders them in an iframe

### Virtual File System (`src/lib/file-system.ts`)

Custom in-memory VFS — no disk I/O. Map-based hierarchy, serializes to JSON for database persistence. The AI always writes `/App.jsx` as the entry point.

### JSX Transformation (`src/lib/transform/jsx-transformer.ts`)

Babel standalone transforms JSX → JS at runtime in the browser. Import maps resolve `@/` aliases to VFS files and fall back to `esm.sh` CDN for npm packages. Syntax errors surface in the iframe.

### AI Tools (`src/lib/tools/`)

- `str-replace.ts`: String-replace editor (create, read, update file contents)
- `file-manager.ts`: File structure operations (rename, delete, list)

System prompt is in `src/lib/prompts/generation.tsx`.

### State Management

- `FileSystemContext` (`src/lib/contexts/file-system-context.tsx`): VFS state + operations
- `ChatContext` (`src/lib/contexts/chat-context.tsx`): Chat messages and submission via Vercel AI SDK

### Database

Prisma + SQLite. Schema in `prisma/schema.prisma`:
- `User`: email/password auth (bcrypt, JWT via `jose`)
- `Project`: stores `messages` (JSON string array) and `data` (JSON VFS snapshot)

Auth is JWT-based with 7-day sessions. Anonymous use is supported. Middleware protects `/api/projects` and `/api/filesystem`.

### Path Alias

`@/*` → `src/*` (TypeScript + runtime import maps both honor this).

### UI Layout

Three-panel layout in `src/app/main-content.tsx`:
- Left (35%): Chat (`src/components/chat/`)
- Right (65%): Resizable split between live preview iframe and Monaco code editor + file tree
